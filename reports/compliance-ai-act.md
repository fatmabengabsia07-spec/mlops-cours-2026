# Rapport de conformité — AI Act et RGPD — `scoring-model` v12

Binôme : aucun (travail individuel) · Date : 2027-01-01 · Système : API de scoring `scoring-api`, InferenceService `scoring-model` (KServe, namespace `scoring`), modèle champion v12

## 1. Classification du risque

- **Usage pédagogique (ce projet)** : prototype, rien n'est mis sur le marché ni utilisé pour décider de vrais crédits : pas d'obligation de conformité au titre du chapitre III de l'AI Act.
- **Usage réel visé** (décider de crédits à la consommation) : système à haut risque, annexe III du règlement (UE) 2024/1689, qui vise l'évaluation de la solvabilité et le score de crédit des personnes physiques (point 5 b, cité par l'énoncé du lab).
- **Échéances** : le règlement (UE) 2026/1744 (Digital Omnibus on AI), publié au Journal officiel le 24 juillet 2026 et entré en vigueur le 27 juillet 2026, repousse l'application des obligations des systèmes à haut risque de l'annexe III au 2 décembre 2027 (2 août 2028 pour les systèmes de l'annexe I).
- **Textes déjà applicables** : le RGPD, dont l'article 22 (décisions fondées uniquement sur un traitement automatisé), l'article 15 (accès) et l'article 35 (analyse d'impact).

## 2. Checklist AI Act

| Obligation (système à haut risque) | Comment le projet y répond | Preuve |
|---|---|---|
| Gestion des risques (art. 9) | Disparités mesurées pour l'âge, le statut personnel et la nationalité ; trois atténuations comparées (coût, équité, usage de l'attribut en production) ; vulnérabilités de l'image et du modèle scannées ; décision de ne déployer aucune atténuation, justifiée | `reports/fairness_baseline.json`, `reports/fairness_mitigated.json`, `reports/trivy_*.txt`, `reports/modelscan_*`, Model Card section 7 |
| Données et gouvernance des données (art. 10) | Données versionnées avec DVC, schéma et attributs sensibles décrits dans `dataset.yaml`, licence et citation indiquées ; limites documentées : 800 lignes d'entraînement, groupes de moins de 30 demandes, données de 1973-1975, codage douteux de `personal_status` | `dataset.yaml`, `dvc.lock`, Model Card sections 5 et 6 |
| Documentation technique (art. 11) | Model Card en 11 sections, rapports d'audit, code et historique versionnés dans Git | `model-card/model-card.md`, `governance/` |
| Journalisation (art. 12) | Chaque prédiction est journalisée en JSON (version du modèle, version de l'API, score, décision), collectée par Alloy dans Loki (rétention de 72 h) ; runs MLflow ; historique GitOps des mises en production | `reports/rapport-m7.md`, `monitoring/`, Registry MLflow |
| Transparence (art. 13) | Model Card publiée avec le modèle, endpoint `/metadata` (version, seuil, variables), explications locales SHAP rédigées pour trois demandes | `model-card/model-card.md`, `reports/explanations_local.md`, `reports/shap_*.png` |
| Contrôle humain (art. 14) | Non mis en œuvre : le prototype rend une décision par score et seuil, sans revue humaine (voir les écarts) | section 4 |
| Exactitude, robustesse, cybersécurité (art. 15) | Exactitude : ROC AUC 0,803 et rappel 0,867 au seuil 0,3182. Robustesse : supervision du drift par PSI, analyse de canary avec rollback par Git. Cybersécurité : image durcie sans shell et non-root (65 CVE HIGH réduites à 21, aucune CRITICAL), ModelScan, RBAC au moindre privilège, secrets synchronisés par External Secrets | Model Card sections 4 et 10, `reports/trivy_distroless.txt`, `k8s/rbac-scoring.yaml`, `k8s/mlflow-creds-source.yaml` |

## 3. Preuves produites

- `reports/trivy_full.txt`, `trivy_critical.txt`, `trivy_distroless.txt` : scans de l'image du Lab 4 et de l'image durcie (65 CVE HIGH avant, 21 après ; 12 corrigeables avant, 1 après).
- `reports/modelscan_pickle.txt`, `modelscan_pickle.json`, `modelscan_onnx.txt` : le pickle piégé est détecté (CRITICAL), l'ONNX est ignoré car il ne contient pas de code.
- `reports/fairness_baseline.*` et `reports/fairness_mitigated.*` : disparités par attribut sensible, puis comparaison des stratégies d'atténuation.
- `reports/shap_summary_bar.png`, `shap_beeswarm.png`, `shap_importance.json`, `shap_waterfall_*.png`, `explanations_local.md` : explications globales et locales.
- `model-card/model-card.md` : Model Card complète.
- `k8s/rbac-scoring.yaml` et `k8s/mlflow-creds-source.yaml` : identité minimale de l'API et secrets synchronisés (aucune valeur secrète versionnée).

## 4. Écarts identifiés

**Non prouvable automatiquement** : contrôle humain des refus (art. 14), comité d'éthique, conservation de la documentation technique pendant dix ans, analyse d'impact. Ce travail individuel a été fusionné par son auteure, sans relecture par un tiers.

**Limites mesurées** :

- Le ratio d'acceptation est sous la règle des 4/5 pour les trois attributs sensibles : 0,698 pour l'âge, 0,611 pour le statut personnel et 0,611 pour la nationalité.
- Écart le plus préoccupant : les femmes divorcées, séparées ou mariées (61 demandes) sont refusées à 70 % avec un taux de faux refus de 59 %, contre 52 % et 39 % pour les hommes célibataires (118 demandes), à risque réel proche (33 % et 29 %).
- Les groupes `male div/sep` (9), `male mar/wid` (12) et `foreign_worker = no` (6) sont trop petits pour conclure.
- Aucune atténuation ne réunit coût maîtrisé, règle des 4/5 et absence d'attribut protégé en production ; retirer la colonne ne suffit pas (proxies, AUC de 0,71 à 0,78).
- 20 CVE HIGH Debian de l'image durcie n'ont pas de correctif publié ; une CVE corrigeable (`setuptools`, CVE-2025-47273) vient de l'image de base.
- Le ré-entraînement déclenché par le drift n'a pas utilisé les demandes dérivées (`ct_data_uri` vaut `src.download`) ; la gate a refusé la version 13.

## 5. Recommandations

Pour un usage réel à haut risque : une analyse d'impact relative à la protection des données (RGPD art. 35) ; l'analyse d'impact sur les droits fondamentaux que l'énoncé du lab présente comme obligatoire pour les déployeurs d'un scoring de crédit (AI Act art. 27) ; l'enregistrement du système dans la base de l'UE ; un audit annuel ; une revue humaine de chaque refus avec explication individuelle ; des données récentes et locales, avec des groupes assez grands pour chaque attribut sensible ; la vérification du codage de `personal_status` ; un ré-entraînement sous contrainte d'équité ; la signature des images (Cosign) et leur déploiement par digest.

## Sources

- Règlement (UE) 2024/1689 (AI Act), annexe III, point 5 b.
- Règlement (UE) 2026/1744 (Digital Omnibus on AI), publié le 24 juillet 2026 : https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act et https://www.lewissilkin.com/insights/2026/07/27/the-digital-omnibus-on-ai-enters-into-force-today-102nedo
- RGPD, articles 15, 22 et 35.
- CJUE, C-634/21 (SCHUFA, 7 décembre 2023) et C-203/22 (27 février 2025) : cités par l'énoncé du lab, non revérifiés.
