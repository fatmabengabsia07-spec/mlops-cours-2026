# Model Card — `scoring-model` v12 (risque de défaut sur crédits à la consommation)

Binôme : aucun (travail individuel, Maram Yahyaoui) · Dataset : `german-credit` · Date : 2026-12-28 ·
Statut : prototype pédagogique (Lab 8 du cours MLOps), non destiné à la production

> Format : Mitchell et al., *Model Cards for Model Reporting* (FAT* 2019), sections 1 à 9, complétées
> par la sécurité de la chaîne (section 10) et le cadre réglementaire (section 11). Sources des
> chiffres : `reports/fairness_baseline.json`, `reports/fairness_mitigated.json`,
> `reports/shap_importance.json`, `reports/explanations_local.md` et les métriques recalculées sur le champion.

## 1. Détails du modèle

- **Nom / version** : `scoring-model` version 12, alias `champion` du Registry MLflow, run `c8db130e17c446cb97eefc2e38280fc7`.
- **Type** : Pipeline scikit-learn, prétraitement décrit par `dataset.yaml` (7 variables numériques, 13 catégorielles) puis régression logistique.
- **Sortie et décision** : probabilité de la classe `bad` (client à risque). La demande est refusée si P(`bad`) ≥ 0,3182, seuil enregistré dans le run (`decision_threshold`) et choisi pour minimiser le coût métier : un faux négatif coûte 5, un faux positif 1 (valeurs déduites des références « tout accepter » = 300 et « tout refuser » = 140).
- **Artefacts** : modèle skops dans le Registry (seul type non listé : `numpy.dtype`), export ONNX opset 17 (sha256 `4b7517525ab6398be391bb58404f8584bdb49502cace1ca070d43b99ddaa222e`, exporté le 2026-12-13), image `scoring-api` durcie (digest `sha256:5e82ada523aa4fd3efb41f418adacc3e194b2ab394880ea8faab26c50afff16b`).
- **Traçabilité** : données versionnées avec DVC (`dvc.lock`), run MLflow ci-dessus, ré-entraînement continu déclenché par le drift (run KFP `258b12e7-e015-4701-ba0b-d80e2017a749`, part de variables en dérive 0,15, version précédente : 11), commit Git `817992a`.
- **Auteurs / licence / données** : Maram Yahyaoui. Données sous licence CC BY 4.0, citation : Hofmann, H. (1994), Statlog (German Credit Data), UCI Machine Learning Repository, https://doi.org/10.24432/C5NC77.

## 2. Usage prévu

- **Usage primaire** : démontrer, dans un cadre pédagogique, un cycle MLOps complet (versionnement, serving, supervision, audit) sur un score de risque de crédit.
- **Utilisateurs visés** : étudiants et enseignants du cours ; en cas d'usage réel, un analyste crédit qui garde la décision finale.
- **Usages interdits (hors périmètre)** :
  - décider automatiquement d'un refus de crédit sans intervention humaine ;
  - fixer un taux, une durée ou un plafond de crédit à partir du score ;
  - appliquer le modèle à une autre population (autre pays, autre époque que 1973-1975) ;
  - utiliser le score ou les attributs sensibles pour cibler ou segmenter un groupe de personnes ;
  - réutiliser le modèle pour l'assurance, le logement ou l'emploi.

## 3. Facteurs

- **Attributs sensibles** (section `sensitive` de `dataset.yaml`) : `age` (tranches `<25` / `>=25`), `personal_status`, `foreign_worker`.
- **Le modèle les utilise-t-il directement ?** Oui : les trois sont des variables d'entrée du modèle.
- **Proxies** (test de proxy sans la colonne, `reports/fairness_mitigated.json`) : l'âge se retrouve avec une AUC de 0,77 (`housing` 0,69, `personal_status` 0,67, `employment` 0,63) ; `personal_status` avec 0,71 (`age`, `housing`, `employment`) ; `foreign_worker` avec 0,78 (`duration` 0,77, `property_magnitude`, `purpose`).
- **Facteurs d'environnement** : données d'une banque allemande de 1973-1975, montants en deutschemarks ; aucune donnée récente, aucune autre zone géographique.

## 4. Métriques

### Performance globale (jeu de test, seuil 0,3182)

Champion v12, seuil 0.3182, 200 demandes de test

| Métrique | Valeur |
|---|---|
| ROC AUC | 0.803 |
| Précision moyenne | 0.624 |
| Rappel (mauvais payeurs refusés) | 0.867 |
| Précision (refus justifiés) | 0.444 |
| F1 | 0.588 |
| Accuracy | 0.635 |
| Taux de refus | 0.585 |
| Coût métier | 105 |
| Matrice de confusion (tn / fp / fn / tp) | 75 / 65 / 8 / 52 |

| Référence | Taux de refus | Coût métier |
|---|---|---|
| Champion | 58% | 105 |
| Tout refuser | 100% | 140 |
| Tout accepter | 0% | 300 |

Sources : métriques recalculées sur le champion v12 chargé depuis le Registry, avec les mêmes prédictions que l'audit d'équité. Deux autres sources donnent des valeurs un peu différentes : les tags MLflow de la version 12 (ROC AUC 0,8094, coût 108, posés par le pipeline de ré-entraînement) et `reports/metrics.json`, daté du 29/10, antérieur à la version 12. L'écart (ROC AUC 0,803 contre 0,809 ; coût 105 contre 108) n'est pas expliqué à ce stade ; ce document utilise les valeurs recalculées.

### Performance par groupe

#### age

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| <25 | 39 | 49% | 69% [55% ; 83%] | 89% | 50% | 0.51 |
| >=25 | 161 | 25% | 56% [47% ; 63%] | 85% | 46% | 0.53 |

#### personal_status

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| female div/dep/mar | 61 | 33% | 70% [57% ; 80%] | 95% | 59% | 0.48 |
| male div/sep | 9 | 33% | 67% [33% ; 100%] | 100% | 50% | 0.33 |
| male mar/wid | 12 | 25% | 58% [25% ; 88%] | 67% | 56% | 0.83 |
| male single | 118 | 29% | 52% [42% ; 60%] | 82% | 39% | 0.53 |

#### foreign_worker

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| no | 6 | 17% | 33% [0% ; 84%] | 100% | 20% | 0.17 |
| yes | 194 | 30% | 59% [51% ; 66%] | 86% | 47% | 0.54 |

### Indicateurs d'équité (champion)

| Attribut | Écart de parité | Ratio d'acceptation | Écart equalized odds | Groupe le plus refusé | Groupes < 30 |
|---|---|---|---|---|---|
| age | 0.133 | 0.698 | 0.042 | <25 | aucun |
| personal_status | 0.188 | 0.611 | 0.333 | female div/dep/mar | male div/sep, male mar/wid |
| foreign_worker | 0.259 | 0.611 | 0.274 | yes | no |


## 5. Données d'évaluation

200 demandes (20 % des 1 000 lignes du jeu), produites par le pipeline de préparation versionné avec DVC. Les effectifs par groupe sont dans les tableaux de la section 4. Limites : trois groupes comptent moins de 30 demandes (`male div/sep` : 9, `male mar/wid` : 12, `foreign_worker = no` : 6), leurs taux sont inexploitables ; avec 39 demandes de moins de 25 ans, les intervalles de confiance restent larges.

## 6. Données d'entraînement

German Credit (UCI 144) : 1 000 demandes d'une banque allemande, 1973-1975, publiées en 1994, licence CC BY 4.0 ; 800 lignes pour l'entraînement, 200 pour le test. Représentativité limitée (un seul pays, une seule époque). Le groupe `foreign_worker = no` ne compte que 31 personnes à l'entraînement. Qualité des attributs sensibles : la documentation du jeu corrigé « South German Credit » (Grömping, 2019) signale que le codage de `personal_status` est erroné dans la version utilisée ici ; les libellés `male` / `female` sont donc à prendre avec précaution.

## 7. Analyse quantitative

**Disparités observées** (champion, `reports/fairness_baseline.json`) :

- **Âge** : les moins de 25 ans sont refusés à 69 % contre 56 %, pour un taux de défaut réel de 49 % contre 25 %. Les taux d'erreur sont proches (TPR 89 % / 85 %, FPR 50 % / 46 %, écart equalized odds 0,042) : l'écart de refus suit l'écart de risque observé. Le ratio d'acceptation (0,698) reste sous la règle des 4/5, et les intervalles de confiance se chevauchent (39 demandes).
- **Statut personnel** : `female div/dep/mar` (61 demandes) est refusé à 70 % (FPR 59 %) contre 52 % (FPR 39 %) pour `male single` (118 demandes), alors que les taux de défaut sont proches (33 % et 29 %). C'est l'écart le plus préoccupant, car il porte sur des bons payeurs refusés à tort. Les deux autres groupes (9 et 12 demandes) rendent l'écart equalized odds global (0,333) inexploitable.
- **Travailleur étranger** : le groupe `no` compte 6 demandes de test, intervalle de refus [0 % ; 84 %] : aucune conclusion possible.

### Atténuations comparées


#### age

Test de proxy : AUC 0.77 sans la colonne (variables : housing (0.69), personal_status (0.67), employment (0.63)).

| Stratégie | Coût | Δ coût | Refus | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|---|
| champion | 105 | +0.0% | 58% | 0.133 | 0.70 | 0.042 | oui |
| sans_attribut | 111 | +5.7% | 64% | 0.154 | 0.60 | 0.094 | non |
| threshold_optimizer_accuracy | 248 | +136.2% | 7% | 0.040 | 0.96 | 0.037 | oui |
| threshold_optimizer_cout | 120 | +14.3% | 60% | 0.013 | 0.97 | 0.117 | oui |
| exponentiated_gradient | 116 | +10.5% | 64% | 0.065 | 0.83 | 0.118 | non |

#### personal_status

Test de proxy : AUC 0.71 sans la colonne (variables : age (0.64), housing (0.61), employment (0.61)).

| Stratégie | Coût | Δ coût | Refus | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|---|
| champion | 105 | +0.0% | 58% | 0.188 | 0.61 | 0.333 | oui |
| sans_attribut | 119 | +13.3% | 68% | 0.172 | 0.49 | 0.389 | non |
| threshold_optimizer_accuracy | 154 | +46.7% | 26% | 0.199 | 0.74 | 0.529 | oui |
| threshold_optimizer_cout | 100 | -4.8% | 65% | 0.194 | 0.53 | 0.333 | oui |
| exponentiated_gradient | 118 | +12.4% | 65% | 0.140 | 0.64 | 0.333 | non |

#### foreign_worker

Test de proxy : AUC 0.78 sans la colonne (variables : duration (0.77), property_magnitude (0.67), purpose (0.67)).

| Stratégie | Coût | Δ coût | Refus | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|---|
| champion | 105 | +0.0% | 58% | 0.259 | 0.61 | 0.274 | oui |
| sans_attribut | 107 | +1.9% | 62% | 0.129 | 0.74 | 0.119 | non |
| threshold_optimizer_accuracy | 178 | +69.5% | 20% | 0.034 | 0.96 | 0.559 | oui |
| threshold_optimizer_cout | 103 | -1.9% | 57% | 0.077 | 0.85 | 0.136 | oui |
| exponentiated_gradient | 110 | +4.8% | 64% | 0.144 | 0.71 | 0.141 | non |

**Décision retenue** : aucune atténuation n'est déployée dans ce prototype. Raisons : (1) `ThresholdOptimizer` applique un seuil différent selon le groupe au moment de la prédiction, donc un traitement différencié fondé sur l'attribut protégé, et son objectif par défaut ne refuse que 7 % des demandes (coût +136 %) ; (2) `ExponentiatedGradient` atteint un ratio d'acceptation de 0,83 pour +10,5 % de coût, mais l'écart equalized odds passe de 0,042 à 0,118 et ses décisions sont tirées au sort ; (3) retirer la colonne n'aide pas (ratio 0,60, proxy AUC 0,77) ; (4) les groupes sont trop petits pour valider une contrainte. Recommandation : ré-entraînement sous contrainte sur davantage de données, avec revue humaine des refus. Décision prise par l'auteure (travail individuel).

**Explicabilité (SHAP)** (`LinearExplainer`, contributions en log-odds) : variables les plus influentes `checking_status` (0,534), `savings_status` (0,278), `installment_commitment` (0,253), `credit_history` (0,247), `purpose` (0,230). Les attributs sensibles se classent 6e (`personal_status`, 0,229), 16e (`foreign_worker`, 0,042) et 17e (`age`, 0,037) sur 20. Cas locaux (`reports/explanations_local.md`) : demande 230, refus net (P = 0,884) : `checking_status = <0`, `other_payment_plans = bank`, `property_magnitude = no known property` ; demande 160, accord net (P = 0,032) ; demande 807, cas limite (P = 0,318, accord) : changer un seul attribut sensible suffirait à inverser la décision, mais cette demande est à égalité avec le seuil, ce qui limite la portée de ce test. SHAP décrit le modèle, pas une causalité.

## 8. Considérations éthiques

- **Biais historiques** : les données reflètent les pratiques de crédit de 1973-1975 ; l'écart observé sur `personal_status` peut reproduire des inégalités anciennes liées à la situation familiale.
- **Discrimination directe et indirecte** : le modèle utilise directement l'âge, le statut personnel et la nationalité. Même sans ces colonnes, des variables proxies permettent de les retrouver (AUC de 0,71 à 0,78) : les retirer ne supprime pas le risque de discrimination indirecte.
- **Coût social des erreurs** : au seuil retenu, 65 des 140 bons payeurs du jeu de test (46 %) sont refusés à tort. Ce coût est supporté par les demandeurs et n'apparaît pas dans le coût métier.

## 9. Mises en garde et recommandations

- Ne pas utiliser ce modèle pour décider d'un crédit réel, ni pour fixer un taux ou un plafond.
- Avant tout usage réel : valider le modèle sur des données récentes et locales ; obtenir des groupes de taille suffisante pour chaque attribut sensible ; vérifier le codage de `personal_status` ; faire relire chaque refus par une personne et fournir une explication individuelle (RGPD art. 22) ; suivre en production le taux de refus par groupe (dashboard du Lab 7) ; documenter la décision d'atténuation ; faire valider le cadre juridique par un spécialiste.

## 10. Sécurité de la chaîne

- **Image** : `scoring-api:1.0.0` (Lab 4, Debian 13.7) : 65 CVE HIGH, dont 12 avec correctif publié. Image durcie `dhi.io/python:3.12-debian13` (Python 3.12.16, sans shell, utilisateur 65532) : 21 CVE HIGH (20 Debian sans correctif, 1 `setuptools` CVE-2025-47273 corrigeable), soit environ 68 % de moins ; aucun CRITICAL des deux côtés. Rapports : `reports/trivy_full.txt`, `reports/trivy_critical.txt`, `reports/trivy_distroless.txt`.
- **Modèle** : ModelScan détecte le pickle piégé (1 CRITICAL, opérateur `system` du module `posix`, code retour 1) et ignore l'ONNX (graphe déclaratif, code 3). Le modèle du Registry (skops) n'instancie que `numpy.dtype`.
- **RBAC** : ServiceAccount dédié `scoring-sa` (aucun jeton d'API monté), Role `scoring-reader` limité à `get` sur le seul Secret `s3-credentials`, RoleBinding associé (`k8s/rbac-scoring.yaml`). Vérifié avec `kubectl auth can-i` : créer des pods = non, lister les secrets = non, lire `s3-credentials` de son namespace = oui, le lire dans `storage` = non. L'InferenceService de prod est rattaché à ce compte par un patch de l'overlay Git (commit `1d74ea0`), appliqué par Argo CD à la fusion de la pull request.
- **Gestion des secrets** : les identifiants S3 ne sont plus créés à la main. External Secrets Operator (chart 2.11.0) copie le Secret `s3-credentials` du namespace `storage` (source de vérité simulée) vers `scoring`, via un SecretStore `course-secrets` et une identité `eso-s3-reader` autorisée à lire ce seul Secret. Aucune valeur secrète n'est versionnée : `k8s/` ne contient que des noms de clés. Le Secret supprimé a été recréé par l'opérateur (`refreshInterval` d'une minute).

## 11. Cadre réglementaire

Usage pédagogique : aucune obligation, rien n'est mis sur le marché. Déployé pour décider de vrais crédits, ce système serait à haut risque au sens de l'annexe III de l'AI Act (règlement (UE) 2024/1689, évaluation de la solvabilité). Le règlement (UE) 2026/1744 (Digital Omnibus), publié le 24 juillet 2026, repousse l'application de ces obligations au 2 décembre 2027. Le RGPD reste applicable : l'article 22 encadre les décisions fondées uniquement sur un traitement automatisé (intervention humaine, droit de contestation) ; `reports/explanations_local.md` est le brouillon de l'explication individuelle. Détail et écarts : `reports/compliance-ai-act.md`.
