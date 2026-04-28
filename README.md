# credit-scoring-machine-learning
Prédiction du risque de défaut de crédit — XGBoost, Random Forest, Credit Scoring — AUC 0.859

# Credit Scoring & Prédiction du Risque de Défaut de Crédit

Analyse complète de la prédiction du risque de défaut de crédit et mise en place 
d'un système de credit scoring.

**Université de Lorraine — Master 2 Expertise statistique pour l'économie et la finance — Janvier 2026**

## Contexte

À partir du dataset *Give Me Some Credit* (Kaggle, 150 000 observations), 
ce projet développe une démarche complète allant de l'exploration des données 
à la construction d'un outil opérationnel de credit scoring.

## Démarche

- Nettoyage des données : gestion des valeurs manquantes, suppression des doublons, 
  traitement des valeurs aberrantes (méthode IQR)
- Analyse descriptive : déséquilibre des classes (6,7 % de défauts), 
  discrétisation, matrice de corrélations
- Modélisation : régression logistique, arbre de décision, Random Forest, XGBoost
- Évaluation : validation croisée 4 plis, courbe ROC, AUC
- Credit scoring : transformation des probabilités en score 0–100, 
  segmentation en 5 tranches de risque, seuil optimal via indice de Youden

## Résultats

| Modèle | AUC |
|---|---|
| Régression logistique | 0.705 |
| Arbre de décision | 0.8326 |
| Random Forest | 0.8507 |
| **XGBoost** | **0.859** |

- Accuracy : 92,6 %
- Taux de défaut : de 4 % (risque très faible) à 77 % (risque très élevé)

## Stack technique

Python · Pandas · Scikit-learn · XGBoost · Matplotlib · Seaborn

## Variables clés

`RevolvingUtilizationOfUnsecuredLines` · `Age` · `DebtRatio` · 
`MonthlyIncome` · `NumberOfTimes90DaysLate`
