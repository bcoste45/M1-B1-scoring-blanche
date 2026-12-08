# Verdict — Modèle de scoring Pyrenex Crédit v2

## Contexte

Pyrenex Crédit, un organisme de crédit conso régional, veut mettre à jour leur modèle de scoring pour évaluer la confiance des prêts.


## Démarche

Le dataset utilisé comporte 24k lignes, des données Nan et présente beaucoup plus de "Fully Paid" que de "Charged Off".
4 configurations RandomForest furent testées. Nous avons choisi celle donant les f1 et roc-au plus proche de 1


## Verdict chiffré — capacité de tri

| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.5018 | 0.6106 | 0.1088 |
| ROC-AUC | 0.7296 | 0.7346 | 0.005 |
| Rappel défaut | 0.05 | 0.6491387126019945 | 0.5991387126019945 |
| Précision défaut | 0.61 | 0.3269406392694064 | -0.2830593607305936 |

Les deux jeux diffèrent : la comparaison est indicative, dis-le dans ton
verdict. Écris « n.d. » si une métrique n'existe pas dans le README baseline.

On constate que le nouveau modèle donne des métriques meilleurs, excepté pour la précision des défauts. Les données sont déséquilibrées (beaucoup plus de "Fully Paid" que de "Charged off", si on veut repérer le plus de "Charged Off", il ya aura alors plus de faux "Fully Paid", ce qui fait baisser la précision.

**Configuration retenue** : n_estimators= 200, max_depth= 10, min_samples_leaf= 10, class_weight="balanced", random_state= 42, n_jobs= -1

**Seuil de décision utilisé** : … — Garde ici le seuil par défaut (0,5) : tu choisiras ton seuil au challenge seuil de M1-B2.
La précision de la classe défaut se lit dans la sortie console de
`python src/evaluate.py --update-meta`, collée dans la section « holdout » de
`experiments.md`.

## Verdict chiffré — combien ça coûte (facultatif)

> Facultatif, non évalué.
> Tes hypothèses de coût, écrites noir sur blanc. Elles se dérivent du dossier
> (`loan_amnt`, `installment`, `term`), elles ne tombent pas du ciel :
>
> - un **défaut non détecté** coûte … €, parce que …
> - une **fausse alerte** coûte … €, parce que …

| Décision (holdout) | Défauts ratés (FN) | Fausses alertes (FP) | Coût total |
|---|---|---|---|
| *Plancher — tout accepter* | … | 0 | … € |
| *Plancher — tout refuser* | 0 | … | … € |
| Baseline 2017 | … | … | … € |
| **Modèle retenu (v2)** | … | … | … € |

**Mon modèle bat-il le meilleur des deux planchers ?** ☐ oui ☐ non — et si non,
qu'est-ce que j'en conclus ?

> ⚠️ Les deux planchers ne sont pas décoratifs. Un modèle qui ne les bat pas ne
> se déploie pas : il coûte des serveurs, de la maintenance et de la
> responsabilité juridique pour faire moins bien qu'une ligne de `if`.
> Si ton modèle passe dessous, regarde **ton seuil** avant de conclure que le
> modèle est mauvais.

## Trade-off explicité au métier

(2-3 phrases, en nombre de dossiers (et en euros si tu as rempli le tableau des
coûts), pas en points de F1. Qu'est-ce que le client gagne ? Qu'est-ce qu'il perd ? Combien de fausses alertes par défaut
rattrapé, et qui les instruit ?)

## Précautions avant mise en production

- Vérifier que le **schéma d'entrée** en production correspond exactement
  au schéma d'entraînement (cf. `pyrenex_risk_v2.json` → `feature_columns`)
- **Arbitrer le seuil de décision** avec l'équipe métier. Dis explicitement si
  l'arbitrage a eu lieu ou s'il reste à faire.
- Mettre en place un **monitoring** dès le déploiement (cf. M5/M6)
- Surveiller les **variables sensibles** identifiées (FICO, revenu, ancienneté
  d'emploi) — risque de disparate impact à auditer (M2/M7)

## Recommandation

Il vaut mieux remplacer le modèle par v2, car plus de refus de crédit sont détéctés.

---

*Signé : <prenom> <nom>, FastIA, le YYYY-MM-DD*

---

## Seuil

Le seuil par défaut est de 0,5 (demande d'un client considérée refusé si la probabilité est de plus de 0,5), mais en testant on constate qu'un seuil de 0,4 est meilleur.

- Seuil retenu : 0,4 , choisi sur le test interne parce qu'il donne le plus petit coût avec un défaut qui coûte 5 fois un refus (coût 2674 contre 2715 à 0,5).
- Ce qu'il coûte : 2711 refus sur 4 800 dossiers (contre 1708 au seuil 0,5).
- Ce qu'il rattrape : rappel défaut 0.840317 , précision défaut 0.273700 .
- Holdout (une seule fois) : rappel 0.8232094288304623 , précision 0.26943620178041544 , 3370 refus sur 6 000 : le choix tient .
- Ce que l'accuracy cache : « tout accepter » a une accuracy de 0.816042 parce que 81 % des clients remboursent, mais elle laisse passer tous les défauts.


|| Rappel | Précision | Nombre de refus |
|---|---|---|---|
| Test | 0.840317 | 0.273700 | 2711/4800 (56,48%) |
| Hold | 0.8232094288304623 | 0.26943620178041544 | 3370/6000 (56,17%) |

Les chiffres sont proches, le choix tient. 

