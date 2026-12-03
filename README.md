# M1-B1 — Pyrenex Crédit scoring


Pyrenex Crédit, un organisme de crédit conso régional, veut mettre à jour leur modèle de scoring pour évaluer la confiance des prêts datant de 2017.  On développe alors un modèle RandomForest pour le remplacer.

---

## 🚀 Démarrage

Python **3.11**, un environnement virtuel venv.

```bash
# 0. Clone ton repo perso fraîchement créé
git clone git@github.com:<ton-user>/M1-B1-scoring-<prenom>.git
cd M1-B1-scoring-<prenom>

# 1. Environnement virtuel (Python 3.11)
python -m venv .venv && source .venv/bin/activate     # Linux/macOS
# .venv\Scripts\activate                              # Windows
#    ▸ Avec uv : uv venv --python 3.11 && source .venv/bin/activate
#      (un `uv venv` n'embarque PAS pip : utilise `uv pip install`)

# 2. Dépendances
pip install -r requirements.txt

# 3. Kernel Jupyter = ton venv (une fois par repo, venv activé)
python -m ipykernel install --user --name m1-b1 --display-name "Python (M1-B1)"
#    puis dans Jupyter / VS Code / PyCharm : choisis le kernel « Python (M1-B1) »

# 4. Vérification
python src/train.py --help     # → doit afficher l'usage du script
```

---

## 📁 Structure du repo

```
M1-B1-scoring-<prenom>/
├── data/
│   ├── lending_club_train.csv          # données d'entrainement et de test 
│   └── lending_club_holdout.csv        # données de verification finale 
├── notebooks/
│   └── M1-B1_blanche_scoring.ipynb            
├── src/
│   ├── preprocess.py                    # transformations reproductibles
│   ├── train.py                         # script d'entraînement
│   └── evaluate.py                      # métriques sur holdout
├── models/                              
│   └── .gitkeep
|   └── pyrenex_risk_v2.joblib
|   └── pyrenex_risk_v2.json
├── ressources/                          # 📚 mini-cours d'appui
├── contract_test.py                     
├── experiments.md                       
├── verdict.md                           
├── requirements.txt
├── .gitignore
└── README.md (ce fichier — à compléter avec tes 3 preuves)
```

Le **dataset est dans le repo** : rien à télécharger.

---

## 🧾 Les 3 preuves à coller ici (à la place d'une démo)

Colle-les dans cette section de ton README, une fois ton modèle final committé.
Tu les obtiens sans travail supplémentaire.

1. **Tableau de métriques** : 

| Métrique | baseline 2017 (test 2017, chiffres de son README) | v2 (holdout) | Variation |
|---|---|---|---|
| F1 macro | 0.5018 | 0.6106 | 0.1088 |
| ROC-AUC | 0.7296 | 0.7346 | 0.005 |
| Rappel défaut | 0.05 | 0.6491387126019945 | 0.5991387126019945 |
| Précision défaut | 0.61 | 0.3269406392694064 | -0.2830593607305936 |
  
    
2. **Sortie complète de `python contract_test.py`** : les 3 lignes « Contract test OK », « Robustesse OK », « Anti-fuite OK ». 
Dessous, une phrase par vérification : que protège `check_raw_input_robustness` ? que protège `check_no_leakage` ?

```bash
python .\contract_test.py
Contract test OK — shapes valides, probas dans [0,1], stabilité confirmée.
Robustesse OK — modalités inconnues, valeurs manquantes et colonnes dans le désordre acceptées.
Anti-fuite OK — cible hors des features, prétraitement appris sur le train interne seul.
```
``` Contract ``` (contract_test_model) : vérifie la taille de la donnée de sortie, ainsi que les probabilités produites sont entre 0 et 1 et égales à celle attendue, avec des données du holdout en entrée.
``` Robustesse ``` (check_raw_input_robustness) : vérifdie la taille de la donnée de sortie ainsi que les prob biltés produites sont entre 0 et 1, avec une données d'entré (features) ne comprenant que des Nan.
``` Anti-fuite ``` (check_no_leakage) : vérifie que le modèle ne fonctionne pas que pour les données d'entraînement.


3. **Taille et sha256 du modèle committé** :
   ```bash
   python -c "import hashlib, pathlib; p = pathlib.Path('models/pyrenex_risk_v2.joblib'); print(p.stat().st_size, hashlib.sha256(p.read_bytes()).hexdigest())"
   ```

    Taille du modèle = 3441400 
sha2565 du modèle = a0bae550254a8b8db7a2d13df881e6e872775bf915a3512cc0c23991cde3e06f



