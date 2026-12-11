# Model Card : SmartDelivery ML

**Auteur :** MBOO ATANGANA · Version 1.0 · 11/12/2026 · Chiffres issus de `models/metriques.json` (exécution du 11/12/2026).

## Résumé

Classifieur binaire estimant le risque qu'une livraison e-commerce arrive en retard (`retard` = 1) à partir de 9 caractéristiques de la commande. Projet de synthèse pédagogique.

## Usage prévu

- **Prévu :** démonstration et étude de cas dans un cadre académique ; aide à la lecture d'un risque de retard (alerte si P(retard) ≥ 0,5).
- **Non prévu :** décisions opérationnelles réelles, planification de tournées, toute décision concernant des personnes.

## Modèle

- Pipeline scikit-learn : imputation (médiane pour le numérique, valeur la plus fréquente pour les catégories), `StandardScaler`, `OneHotEncoder(handle_unknown="ignore")`, puis régression logistique (`max_iter=1000`).
- Choisi contre une forêt aléatoire (200 arbres) par validation croisée stratifiée à 5 plis sur l'entraînement uniquement.
- Fichier : `models/pipeline.joblib`. Versions : Python 3.13.5, scikit-learn 1.6.1, pandas 2.2.3, numpy 2.1.3, joblib 1.4.2.

## Données

- `data/livraisons.csv` : 2000 commandes, 11 colonnes, aucun doublon, 35 poids manquants (1,75 %), 46,2 % de retards.
- Entrées (9) : distance_km, poids_kg, zone, trafic, meteo, type_vehicule, heure_expedition, nombre_colis, delai_prevu_min. Exclues : id_commande (identifiant) et retard (cible).
- Séparation 80/20 stratifiée (random_state=42) : 1600 lignes d'entraînement, 400 de test.
- Les données semblent synthétiques : aucune donnée personnelle.

## Performances (jeu de test, seuil 0,5)

| Indicateur | Mesuré | Objectif | Statut |
|---|---|---|---|
| Rappel | 63,8 % | ≥ 75 % | Non atteint |
| F1 | 65,9 % | ≥ 70 % | Non atteint |
| Précision | 68,2 % | – | – |
| Exactitude | 69,5 % | – | – |
| AUC | 0,775 | – | – |
| Temps de prédiction (médiane) | 5,1 ms | < 2 s | Atteint |

Matrice de confusion : 160 vrais négatifs, 55 faux positifs, 67 faux négatifs, 118 vrais positifs. Validation croisée (régression logistique) : rappel 0,635 ± 0,032, F1 0,657 ± 0,013.

## Limites et risques

- **Retards manqués :** 36,2 % des retards réels ne déclenchent pas d'alerte. L'absence d'alerte ne garantit pas une livraison à l'heure.
- **Fausses alertes :** 55 commandes à l'heure sur 215 sont signalées à tort.
- **Séparabilité modérée :** les variables disponibles expliquent une partie seulement des retards.
- **Domaine de validité :** distance 1–35 km, poids 0,2–20 kg, heure 7–20, 1–15 colis, délai 30–120 min, catégories exactes (Urbaine/Peripherique/Residentielle, Faible/Moyen/Fort, Sec/Pluie, Voiture/Utilitaire/Moto). Hors de ces plages, l'interface refuse la saisie.
- **Données :** jeu de petite taille, probablement synthétique ; pas de validation sur des livraisons réelles ; pas de test d'équité.
- **Sécurité :** ne charger `pipeline.joblib` que depuis ce dépôt.

## Améliorations envisagées (spécification V2)

Abaisser le seuil d'alerte en le choisissant par validation croisée sur l'entraînement, ajouter des variables dérivées (distance par colis, heure de pointe), essayer un modèle de boosting, ou réviser les objectifs. Aucune de ces pistes n'est réglée sur le jeu de test.
