# 💖 Tinder Strategy : Décryptage des Dynamiques de Match

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Data_Analytics-Expert-orange?style=for-the-badge)

## 📌 Présentation du Projet
Dans un marché du dating saturé, comprendre les leviers réels de l'attraction est crucial pour optimiser l'engagement. Ce projet analyse **8 378 interactions** issues d'événements de Speed Dating pour identifier les facteurs qui déclenchent réellement un "Match".

**L'objectif :** Confronter les attentes déclarées des utilisateurs à leurs comportements réels et mesurer l'impact des biais de perception.

---

## 🛠️ Structure du Projet (Parcours Analytique)

Le Notebook est structuré selon une méthodologie rigoureuse de Data Analysis :

### 1. Importation des librairies & Dataset
* Mise en place de l'environnement de travail (Pandas, Numpy, Seaborn, Matplotlib, Plotly).

### 2. Chargement des données et premier aperçu du Dataset
* Exploration rapide des dimensions et des premières statistiques descriptives.

### 3. Audit de Qualité (Data Quality Audit)
* Analyse de la structure, des types de données et évaluation de la complétude (gestion des 30% de valeurs manquantes).
* Vérification de l'intégrité relationnelle (paires `iid`/`pid`) et nettoyage des anomalies (Wave 5).

### 4. Data Cleaning & Feature Engineering
* Sélection des variables pertinentes (seuil de complétude > 85%).
* Gestion des données manquantes (lignes et colonnes)
* Data Intégrité & corréctions relationnelles (IDs, âge, race).
* Mapping catégoriel / Création de nouvelles variables (écarts de perception, différences d'âge).

### 5. Analyse Exploratoire des Données (EDA)
Cette phase décortique les mécanismes du succès sur deux axes :

**Analyse du déterminisme Identitaire** : 
* **5.1. Qui se ressemble s'assemble ?**
Étude de l'influence des variables "statiques" (centres d'intérêts, âge, origine ethnique, similarité confessionnelle) sur le taux de match.

**Etude des dynamiques d'interactions** :
* **5.2. Préférences déclarées** : Analyse des attentes comparées entre les genres (Hommes / Femmes).
* **5.3. Le Paradoxe des Préférences (Attentes vs Réalité)** : Analyse du décalage entre les critères déclarés et les corrélations réelles de décision.
* **5.4. Distorsion de Perception (Auto-évaluation vs Regard de l'autre)** : Mesure du biais d'auto-complaisance via l'analyse des écarts (Gap Analysis).

**Synthèse de l'Exploration** : Regroupement des 3 insights majeurs.
![1771320042552](image/README/1771320042552.png)
![1771320238363](image/README/1771320238363.png)
![1771323666895](image/README/1771323666895.png)

## 📊 Insights Clés
* **Instinct vs Déclaratif** : L'attractivité physique est le moteur réel ($r \approx 0.45$), même si l'intelligence est déclarée prioritaire.
* **Le Facteur Fun** : Unique critère où les attentes s'alignent sur la réalité, catalyseur indispensable du match.
* **Biais de Perception** : Les participants surestiment systématiquement leur potentiel, créant des attentes irréalistes.

---

## 🚀 Recommandations Business pour Tinder
1.  **Valoriser le 'Fun'** : Intégrer des formats dynamiques (vidéo/audio) pour dépasser le cadre statique des photos.
2.  **Algorithme Comportemental** : Prioriser les recommandations sur les actions réelles plutôt que sur les filtres déclarés.
3.  **Réduction du Gap de Perception** : Aider les utilisateurs à aligner leur image projetée avec les attentes du marché.

---

## 💻 Installation et utilisation
1. **Cloner le repository** sur votre machine locale.
2. **S'assurer que le fichier** `Speed+Dating+Data.csv` est présent à la racine du répertoire.
3. **Installer les dépendances** nécessaires avec la commande suivante :
   pip install `pandas` `numpy` `seaborn` `matplotlib` `plotly` `chardet`
4. **Lancer le Jupyter Notebook** (Tinders_Projet.ipynb) pour visualiser l'analyse.

---