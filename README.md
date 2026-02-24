# Mini-projet RH : Analyse de l’attrition

## 🎯 Objectif du projet
Analyser les données RH pour identifier les facteurs d’attrition et les profils à risque.  
Ce projet illustre le rôle d’un **Data Analyst** dans un premier temps : EDA, visualisation, insights stratégiques.  
La prochaine étape sera le rôle de **Data Engineer** : ingestion, pipelines et industrialisation.

---

## 🔎 Dataset
- 1480 employés
- 38 colonnes, incluant :
  - `Age`, `Gender`, `JobLevel`, `MonthlyIncome`, `OverTime`, `JobSatisfaction`, `YearsAtCompany`, `Attrition`
- Données anonymisées pour analyses internes

---

## 🧹 Nettoyage & préparation
- Vérification des doublons et valeurs manquantes
- Remplacement ou gestion des valeurs manquantes (`YearsWithCurrManager` = 57 NaN)
- Suppression des colonnes inutiles pour l’EDA
- Formatage des colonnes catégorielles et numériques

---

## 📊 Analyse exploratoire (EDA)
- **Distribution de l’âge** : pic entre 30 et 40 ans, baisse progressive après 42 ans
- **Taux d’attrition global** : 16%
- **OverTime** : 30% d’attrition pour ceux qui font des heures supplémentaires, vs 10% sinon
- **JobSatisfaction** : satisfaction faible → risque d’attrition 2x plus élevé
- **Salaire et ancienneté** :
  - Salaire moyen des partis : 4 787 vs 6 828 pour les restés
  - Corrélation salaire / ancienneté : 0.51
  - Les juniors et faibles salaires → plus à risque
- **Genre** : peu d’écart salarial à JobLevel égal

---

## 🔍 Analyses avancées

### 1️⃣ Taux d’attrition par JobLevel et Gender

| JobLevel | Female | Male |
|----------|--------|------|
| 1        | 26.5%  | 26.2% |
| 2        | 8.2%   | 10.8% |
| 3        | 12.8%  | 16.0% |
| 4        | 2.0%   | 7.3%  |
| 5        | 12.5%  | 4.4%  |

**Insight :** Les juniors (JobLevel 1) sont les plus à risque. Les différences hommes/femmes sont marginales.  

---

### 2️⃣ Profils à risque : OverTime + JobSatisfaction + JobLevel

Top 10 profils à risque :

| OverTime | JobSatisfaction | JobLevel | AttritionRate |
|----------|----------------|----------|---------------|
| Yes      | 2              | 1        | 62%           |
| Yes      | 1              | 1        | 56%           |
| Yes      | 3              | 1        | 55%           |
| Yes      | 2              | 3        | 50%           |
| Yes      | 4              | 1        | 43%           |
| Yes      | 2              | 5        | 40%           |
| Yes      | 1              | 4        | 33%           |
| Yes      | 3              | 2        | 33%           |
| Yes      | 1              | 3        | 32%           |
| No       | 1              | 1        | 31%           |

**Insight :** Les employés surchargés, insatisfaits et juniors présentent le risque le plus élevé.  

---

### 3️⃣ Profils les plus critiques

| OverTime | JobSatisfaction | JobLevel | AttritionRate |
|----------|----------------|----------|---------------|
| Yes      | 1              | 1        | 55.9%         |
| Yes      | 1              | 4        | 33.3%         |
| Yes      | 1              | 3        | 31.6%         |
| Yes      | 1              | 5        | 25.0%         |
| Yes      | 1              | 2        | 12.5%         |

**Insight :** Surveiller particulièrement les juniors (JobLevel 1) très insatisfaits en heures sup.  

---

## 💡 Insights clés
1. **Niveaux juniors à risque** : JobLevel 1-2 → priorité pour la rétention  
2. **OverTime = Yes** → facteur clé d’attrition  
3. **Satisfaction faible** → risque d’attrition élevé  
4. **Salaire faible et faible ancienneté** → corrélés à l’attrition  
5. **Genre** : peu d’impact, différences marginales  
6. **Profils critiques** : juniors, insatisfaits, heures sup → taux d’attrition jusqu’à 56%  

---

## 🚀 Conclusion
Ce projet montre comment un dataset RH peut être transformé en insights stratégiques grâce à l’EDA et l’analyse combinée des facteurs.  
La prochaine étape sera le rôle de **Data Engineer** : ingestion, pipelines et industrialisation pour automatiser ces analyses.

---

## 📁 Structure du repo