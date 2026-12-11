# Guide d'installation : SmartDelivery ML

**Auteur :** MBOO ATANGANA · Version 1.0 · 11/12/2026

Ce guide permet d'installer le projet et de lancer les notebooks sur Windows (PowerShell). Les commandes ont été testées avec Python 3.13.5 et Git 2.52.

## 1. Prérequis

| Outil | Version testée | Vérification |
|---|---|---|
| Python | 3.13.5 | `python --version` |
| pip | 25.1 | `pip --version` |
| Git | 2.52 | `git --version` |

## 2. Récupérer le projet

Le dépôt est privé : seul l'enseignant (collaborateur invité) et l'auteure y ont accès. Il faut être connecté à GitHub avec un compte autorisé.

```powershell
git clone https://github.com/MBOODORIANNE/smartdelivery-ml.git
cd smartdelivery-ml
```

## 3. Environnement virtuel et dépendances

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install ipywidgets
```

Si PowerShell refuse d'activer l'environnement (politique d'exécution) :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Versions épinglées dans `requirements.txt` : pandas 2.2.3, numpy 2.1.3, scikit-learn 1.6.1, joblib 1.4.2, streamlit 1.45.1, matplotlib 3.10.0, jupyter 1.1.1. Le modèle `pipeline.joblib` a été produit avec scikit-learn 1.6.1 : utiliser une autre version peut empêcher son chargement.

## 4. Vérifier l'installation

```powershell
python -c "import pandas, numpy, sklearn, joblib; print(pandas.__version__, numpy.__version__, sklearn.__version__, joblib.__version__)"
```

Résultat attendu : `2.2.3 2.1.3 1.6.1 1.4.2`.

## 5. Lancer les notebooks

```powershell
jupyter lab
```

| Notebook | Rôle | Produit |
|---|---|---|
| `notebooks/entrainement.ipynb` | Entraîne et évalue les modèles | `models/pipeline.joblib`, `models/metriques.json`, `docs/figures/matrice_confusion.png` |
| `notebooks/prediction.ipynb` | Formulaire de prédiction | affichage à l'écran |

Pour chaque notebook : menu *Kernel → Restart Kernel and Run All Cells*. L'entraînement dure environ une minute. Le notebook de prédiction n'a besoin que de `models/pipeline.joblib` (déjà présent dans le dépôt).

## 6. Dépannage

| Symptôme | Cause probable | Solution |
|---|---|---|
| `partially initialized module 'pandas' (circular import)` | Noyau Jupyter dans un état incohérent | Redémarrer le noyau, exécuter seule `import pandas as pd` ; sinon `pip install --force-reinstall --no-deps pandas==2.2.3` |
| `FileNotFoundError: models/pipeline.joblib` | Modèle absent | Exécuter `entrainement.ipynb`, ou `git pull` |
| `InconsistentVersionWarning` ou erreur au chargement du modèle | Version de scikit-learn différente de 1.6.1 | `pip install -r requirements.txt` |
| Le formulaire affiche `VBox(children=...)` | ipywidgets absent | `pip install ipywidgets`, redémarrer le noyau |
| `Could not resolve host: github.com` | Pas de connexion internet | Rétablir la connexion puis relancer la commande Git |
| `fatal: ... Repository not found` | Compte sans accès au dépôt privé | Demander l'invitation de collaborateur |

## 7. Sécurité

- Ne jamais enregistrer de mot de passe ou de jeton dans le dépôt.
- Ne charger `pipeline.joblib` que s'il provient de ce dépôt : un fichier joblib peut exécuter du code à l'ouverture.
