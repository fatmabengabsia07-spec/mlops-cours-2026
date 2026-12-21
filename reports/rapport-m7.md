# Rapport — Lab 7 : monitoring du modèle de scoring

## 1. Architecture déployée

```text
Clients ──> Kourier (:30080) ──> InferenceService scoring-model (Knative, révisions 0000N)
                                     │ /metrics (port 8000) + journal JSON des prédictions
        ┌────────────────────────────┴──────────────┐
        ▼                                           ▼
 PodMonitor scoring-api ──> Prometheus      Alloy (logs des pods) ──> Loki (72 h)
                               │                                        │
                               ├─> Alertmanager ──> webhook (webhook.site, format Slack)
                               ├─> Grafana (dashboard scoring-overview, source Loki)
                               └─< Pushgateway <── CronJob scoring-drift (Evidently, PSI)
                                                        │  lit : référence DVC (S3) + demandes (Loki)
                                                        └─> POST /drift ──> webhook CT (Lab 6) ──> KFP ct-pipeline
Argo CD applique les commits GitOps (staging et prod, canary) ; la CI GitHub construit l'image.
```

Le PodMonitor vise les pods (et non les Services) parce que, en mode Knative, les Services de
révision n'exposent que le queue-proxy. Le label `revision` recopié sur chaque série permet de
comparer une version stable et un canary.

## 2. Instrumentation et dashboard

| Métrique | Type | Labels | Question |
|---|---|---|---|
| http_requests_total | Counter | method, handler, code | Combien de requêtes, d'erreurs 5xx, de rejets 422 ? |
| ml_inference_latency_seconds | Histogram | aucun | Quelle latence P95/P99 pour /predict ? |
| ml_predictions_total | Counter | model, version, outcome | Combien de décisions, quelle part de refus ? |
| ml_prediction_score | Histogram | aucun | Comment se distribuent les scores ? |
| ml_predictions_by_group_total | Counter | attribute, group, outcome | Le taux de refus dérive-t-il pour un groupe sensible ? |
| ml_model_info | Info | model, model_version, api_version, threshold | Quelle version et quel seuil servent chaque pod ? |

Les labels ont peu de valeurs connues à l'avance (groupes de dataset.yaml, plafonnés à 20
par attribut) : pas d'identifiant ni de valeur libre, pour borner la cardinalité.

Mesures en trafic normal : environ 18,7 requêtes/s sur /predict, taux de refus de 58 à 59 %.

Captures du dashboard scoring-overview :



## 3. Alertes

| Alerte | Condition (PromQL) | Sévérité | Runbook |
|---|---|---|---|
| ScoringHighLatency | scoring:latency_p95:5m > 0.2 pendant 5 min | warning | monitoring/runbooks.md#scoringhighlatency |
| ScoringErrorBudgetBurn | taux de 5xx > 14,4 × 0,005 sur 1 h et 5 min, ou > 6 × 0,005 sur 6 h et 30 min | critical | monitoring/runbooks.md#scoringerrorbudgetburn |
| ScoringDataDrift | ml_drift_detected == 1 pendant 5 min (valeur : part de variables en dérive) | warning | monitoring/runbooks.md#scoringdatadrift |
| ScoringPositiveRateShift | écart de plus de 10 points entre le taux de refus sur 5 min et sur 6 h | warning | monitoring/runbooks.md#scoringpositiverateshift |
| ScoringNoReplicaAvailable | aucun pod scoring-model-predictor disponible pendant 2 min | critical | monitoring/runbooks.md#scoringnoreplicaavailable |
| ScoringDriftJobStale | aucune publication du job de drift depuis plus de 45 min | warning | monitoring/runbooks.md#scoringdriftjobstale |

**Pourquoi un burn rate plutôt qu'un seuil brut ?** Un seuil comme « plus de 1 % d'erreurs »
réveille l'astreinte pour un pic d'une minute. Le SLO (99,5 % de requêtes réussies sur
30 jours) donne un budget d'erreur de 0,5 %. Un burn rate de 14,4 consomme 2 % de ce budget
en une heure, ce qui justifie une alerte. La double fenêtre (longue et courte) évite de rester
en alerte longtemps après la fin d'un incident.

La chaîne d'envoi a été testée avec une alerte manuelle : Alertmanager a envoyé la notification
au webhook, après correction de la réponse configurée sur webhook.site (les premiers envois
avaient échoué avec une erreur client, comptée par alertmanager_notifications_failed_total).

## 4. Démo drift → alerte → ré-entraînement

| Horodatage (CET, 17/12/2026) | Événement |
|---|---|
| 22:16 | trafic normal, job de drift manual-run-1 : 0/20 variables en dérive (PSI maximal : credit_amount 0,121) |
| 22:45:48 | début du trafic dérivé (age × 0,6, credit_amount × 2,5) ; taux de refus 67 % contre 58 % |
| 22:48:45 | job de drift manual-run-2 : 2/20 variables en dérive, age PSI 2,261 et credit_amount PSI 0,853 (seuil 0,25) |
| (non observé) | alerte ScoringDataDrift : règle chargée, mais Firing non constaté (le trafic dérivé et le calcul de drift ont été trop courts pour la durée de 5 min) ; la chaîne d envoi a été validée par une alerte manuelle reçue sur webhook.site |
| entre 22:49 et 22:57 | webhook CT : HTTP 202, run KFP 5aadecc4-3133-4091-aadf-444454e04a04 lancé |
| 23:02 | run SUCCEEDED ; version 13 créée mais refusée par la gate, @champion reste la version 12 |

La gate a rejeté la version 13 (promotion=rejected, validation_status=failed). Ses métriques sont
identiques à celles de la version 12 (ROC AUC 0,8094, coût métier 108) : un modèle qui n'est pas
meilleur que le champion n'est pas promu. Aucun commit de modèle n'a été poussé et la prod n'a
pas changé.

Limite constatée : le champ ct_data_uri de la version 13 vaut src.download. Le ré-entraînement
semble donc avoir utilisé les données d'origine, et non le lot de demandes dérivées : le drift est
bien détecté et déclenche le pipeline, mais celui-ci ne voit pas les nouvelles données.

Captures : alerte dans Prometheus, requête reçue sur webhook.site, gate dans KFP, rapport Evidently.




## 5. Analyse du canary

La gate ayant refusé la version 13, il n'y avait pas de nouveau modèle à comparer. J'ai donc
simulé une erreur de release : l'image localhost:5001/scoring-api:2.0.0 (Lab 5, sans /metrics,
modèle version 9) déployée en canary à 10 % (commit 5c5dea8).

Révisions comparées : stable scoring-model-predictor-00007, canary scoring-model-predictor-00008
(10 % du trafic), fenêtre de 5 minutes.

| Garde-fou | Résultat | Détail |
|---|---|---|
| observabilité | FAIL | canary non scrapé (up=0) : /metrics absent ou en erreur |
| volume | WAIT | stable 1650 requêtes, canary 0 (minimum 100) |
| erreurs | WAIT | 5xx : 0,00 % (stable 0,00 %) |
| latence | WAIT | P95 indisponible, pas de trafic sur le canary |
| scores | WAIT | histogramme des scores indisponible |
| décisions | WAIT | aucune décision sur l'une des révisions |

Décision : ROLLBACK, appliquée par Git avec `canary_analysis.py --apply --push` (commit d1a96ef
`gitops(prod): rollback 0% 2.0.0`). L'alias @champion est resté inchangé (canary v9, champion v12).
Le canary défaillant n'a reçu aucune requête : la version stable est restée chaude. J'ai
ensuite rétabli la bonne version avec `gitops deploy --env prod --canary 100 --push`
(commit 25f44d5, image 2.1.10).

État final de la prod :

```text
NAME            URL                                                  READY   PREV   LATEST   PREVROLLEDOUTREVISION   LATESTREADYREVISION             AGE
scoring-model   http://scoring-model-predictor.scoring.example.com   True           100                              scoring-model-predictor-00009   24d
```

## 6. Améliorations à prévoir

- **Fenêtres de burn rate** : en production, garder chaque palier de canary des heures sur le vrai
  trafic. Un canary de quelques minutes détecte un plantage, pas un écart de 2 points de taux de refus.
- **Ré-entraînement automatique** : envoyer au webhook le lot de demandes dérivées, et faire appeler
  le service de ré-entraînement par Alertmanager (récepteur webhook) plutôt que depuis un poste.
- **Labels réels retardés** : joindre les remboursements réels quand ils arrivent pour mesurer la
  performance, et non seulement les signaux avant-coureurs (drift, taux de refus).
- **Dashboards par équipe et alerte sur les logs** : séparer les vues SLO et ML ; alerter sur les
  requêtes Loki (taux d'erreurs dans les journaux).
- **Rétention et données personnelles** : les journaux de prédictions sont des données personnelles
  (rétention de 72 h dans Loki, LOG_PREDICTIONS=false pour les couper) ; durcir l'accès.

## Incidents rencontrés

- CI : l'étape setup-buildx a échoué avec une erreur 429 de Docker Hub (limite de téléchargements) ;
  le job a été relancé. SonarCloud signalait 37,9 % de duplication et une note de sécurité C,
  sur les scripts fournis du dossier monitoring (traffic.py, canary_analysis.py) ; ce contrôle
  n'était pas bloquant pour la fusion. La PR #9 a été fusionnée par mes soins, sans relecteur.
- Cluster : après un redémarrage de WSL, le DNS de CoreDNS n'était plus synchronisé (pods sans
  résolution externe) ; il a suffi de redémarrer CoreDNS. MLflow redémarrait en boucle faute
  d'accès à PyPI et est revenu avec les données intactes (volume persistant).
- `make check-m7` : le contrôle « Dashboard scoring-overview chargé par Grafana » exécute
  `test -f /tmp/dashboards/scoring-overview.json` dans le conteneur `grafana`, dont l'image ne
  contient aucun outil (`test`, `ls`, `sh` introuvables avec Grafana 13.2.3). Le dashboard est
  pourtant chargé : l'API Grafana (`/api/search?query=scoring`) renvoie `scoring-overview`, et
  le fichier `/tmp/dashboards/scoring-overview.json` est présent dans le conteneur
  `grafana-sc-dashboard` (sidecar), qui l'écrit depuis la ConfigMap `scoring-dashboards`.


## Captures

Dashboard `scoring-overview` en trafic normal (révision 00009, 14,5 req/s, 100 % de succès,
drift : 0 variable en dérive) :

![Dashboard en trafic normal](m7/captures/dashboard-normal.png)

Règles d'alerte chargées dans Prometheus (groupe `scoring.alerts`) :

![Alertes Prometheus](m7/captures/alerte-prometheus.png)
