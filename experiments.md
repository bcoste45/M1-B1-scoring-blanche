# Expériences — M1-B1 Pyrenex Crédit (Lending Club)

> Trace tes runs au fur et à mesure. Format : un bloc par run, avec
> configuration, hyperparamètres, F1 macro et ROC-AUC sur le **test interne
> uniquement** (ce que `train.py` affiche), verdict d'une ligne (la date est
> facultative).
> Commit à chaque run final (pas à chaque essai jetable).
>
> ⚠️ **Règle d'or — comparabilité.** Aucun score holdout dans les blocs `exp_NNN` ; la section finale « holdout » de `experiments.md` est remplie une seule fois, en tâche 5. Cf. mini-cours 04.

---

## exp_001 — RF par défaut

- **Configuration** : default
- **Hyperparamètres** : tous par défaut, `n_jobs=-1`, `random_state=42`
- **Test interne** :
  - F1 macro : 0.5136869401649095
  - ROC-AUC : 0.7157316699776305
- **Verdict** : Ce modèle RandomForest est meilleur que le Dummy (f1=0.449 et roc_auc=0.5=aléatoire) car f1 et roc_auc sont plus proches de 1.

---

## exp_002 — RF balanced 

- **Configuration** : balanced
- **Hyperparamètres** : n_estimators= 200, max_depth= 10, min_samples_leaf= 10, class_weight="balanced", random_state= 42, n_jobs= -1
- **Test interne** :
  - F1 macro : 0.6154252576730618
  - ROC-AUC : 0.7445160928449934
- **Verdict** : Ce modèle est mieux que le premier car f1 et roc_auc se rapprochent de 1.

---
## exp_003 — perso

  - **Configuration** : perso
- **Hyperparamètres** : n_estimators= 300, max_depth= 5, min_samples_leaf= 10, class_weight="balanced", random_state= 42, n_jobs= -1
- **Test interne** :
  - F1 macro : 0.6018361383003961
  - ROC-AUC : 0.7420949596540445
- **Verdict** : e modèle est moins bon que le précédent.

## exp_004 — perso2

  - **Configuration** : perso2
- **Hyperparamètres** : n_estimators= 150, max_depth= 20, min_samples_leaf= 20, class_weight="balanced", random_state= 42, n_jobs= -1
- **Test interne** :
  - F1 macro : 0.6140210483855365
  - ROC-AUC : 0.7439216517367309
- **Verdict** : Ce modèle est moins bon que le balanced.
---

On retient le modèle balanced.

## 🏁 Évaluation finale sur holdout (modèle retenu)

> **À remplir une seule fois**, à la tâche 5 du brief, avec la sortie de
> l'appel unique `python src/evaluate.py --update-meta`, **après** avoir
> choisi et promu ton modèle retenu parmi les `exp_NNN` ci-dessus.
> Copie toute la sortie console de cette commande dans la section « holdout » de `experiments.md` : tu ne la relanceras pas, et c'est là que se trouvent la précision de la classe défaut et le rapport de classification.

### Sortie console complète de `python src/evaluate.py --update-meta`

```text
{
  "f1_macro": 0.6106,
  "f1_default": 0.4349,
  "roc_auc": 0.7346,
  "confusion_matrix": [
    [
      3423,
      1474
    ],
    [
      387,
      716
    ]
  ],
  "classification_report": {
    "Remboursé": {
      "precision": 0.8984251968503937,
      "recall": 0.6989993873800285,
      "f1-score": 0.7862639255771219,
      "support": 4897.0
    },
    "Défaut": {
      "precision": 0.3269406392694064,
      "recall": 0.6491387126019945,
      "f1-score": 0.4348618281202551,
      "support": 1103.0
    },
    "accuracy": 0.6898333333333333,
    "macro avg": {
      "precision": 0.6126829180599,
      "recall": 0.6740690499910116,
      "f1-score": 0.6105628768486885,
      "support": 6000.0
    },
    "weighted avg": {
      "precision": 0.7933672856817555,
      "recall": 0.6898333333333333,
      "f1-score": 0.7216645066613012,
      "support": 6000.0
    }
  }
}

Updated models\pyrenex_risk_v2.json with metrics_holdout.
```

- **Expérience retenue** : exp_002 (balnaced)
- **Modèle persisté** : `models/pyrenex_risk_v2.joblib`
- **Données holdout** : `data/lending_club_holdout.csv` (sha256 …, n=…)
- **Métriques** :
  - F1 macro : 0.6106
  - F1 défaut : 0.4348618281202551
  - ROC-AUC : 0.7346
  - Recall défaut : 0.6491387126019945
- **Matrice de confusion** :

|  | Pred Fully Paid | Pred Charged Off |
|---|---|---|
| **Vrai Fully Paid** | 3423 | 1474 |
| **Vrai Charged Off** | 387 | 716 |

- **Comparaison baseline 2017** : (cf. `verdict.md`)