# 📊 Analyseur d'Offres d'Emploi Freelance

Un notebook Python complet pour analyser les tendances du marché freelance, identifier les compétences les plus demandées et créer un système de recommandation d'emplois.

## 🎯 Objectifs du Projet

- **Analyser les tendances du marché freelance** (types de facturation, niveaux d'expérience)
- **Identifier les compétences les plus recherchées** et leurs co-occurrences
- **Visualiser les patterns temporels** de publication d'offres
- **Créer un système de clustering** pour categoriser les offres
- **Développer un moteur de recommandation** pour matcher candidats et offres
- **Générer des insights exploitables** pour freelances et recruteurs



## 🚀 Installation

1. **Cloner le repository**
```bash
git clone https://github.com/AbdelkaderHamdi/data-jobs-market-analysis.git
cd job-market-analysis
```

2. **Créer un environnement virtuel**
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# ou
venv\Scripts\activate  # Windows
```

3. **Installer les dépendances**
```bash
pip install -r requirements.txt
```

4. **Lancer Jupyter**
```bash
jupyter notebook job_analysis_notebook.ipynb
```

## 📊 Format des Données

Votre fichier de données doit contenir les colonnes suivantes :

| Colonne | Type | Description | Exemple |
|---------|------|-------------|---------|
| `job_title` | string | Titre de l'offre | "Python Developer - Machine Learning" |
| `billing_type` | string | Type de facturation | "Hourly" ou "Fixed-price" |
| `experience_level` | string | Niveau requis | "Entry", "Intermediate", "Expert" |
| `description` | string | Description complète | "We are looking for..." |
| `skills_required` | string | Compétences (séparées par virgules) | "Python, Django, PostgreSQL, Docker" |
| `posted_date` | string | Date de publication | "2025-01-15" (YYYY-MM-DD) |


## 🔍 Analyses Incluses

### 1. **📈 Distribution des Types de Facturation**
- Répartition Hourly vs Fixed-price
- Évolution temporelle des préférences
- Analyses statistiques et visualisations

### 2. **👥 Analyse des Niveaux d'Expérience**
- Distribution Entry/Intermediate/Expert
- Corrélations avec les types de facturation
- Tests de significativité statistique

### 3. **📅 Tendances Temporelles**
- Nombre d'offres par jour/semaine
- Identification des pics d'activité
- Jours de la semaine les plus actifs

### 4. **🛠️ Analyse des Compétences**
- Top 15 des compétences les plus demandées
- Matrice de co-occurrence des compétences
- Nuages de mots interactifs

### 5. **📝 Analyse Textuelle des Descriptions**
- Statistiques de longueur et complexité
- Extraction des mots-clés les plus fréquents
- Analyse de sentiment (optionnel)

### 6. **🎯 Clustering des Offres**
- Regroupement automatique par similarité
- Visualisation t-SNE des clusters
- Profils types d'offres identifiés



## 🎨 Visualisations Générées

- **Graphiques en barres** pour distributions
- **Graphiques en secteurs** pour répartitions
- **Heatmaps** pour corrélations
- **Nuages de mots** pour compétences/descriptions
- **Scatter plots** pour clustering
- **Graphiques temporels** pour tendances



## 🔍 Cas d'Usage

### Pour les Freelances
- Identifier les compétences les plus rentables
- Trouver les offres les mieux adaptées à son profil
- Suivre les tendances du marché
- Optimiser son positionnement

### Pour les Recruteurs
- Comprendre les attentes du marché
- Optimiser la rédaction d'offres
- Identifier les profils recherchés
- Analyser la concurrence

### Pour les Plateformes
- Améliorer les algorithmes de matching
- Optimiser l'expérience utilisateur
- Identifier les niches de croissance
- Développer de nouvelles fonctionnalités

## 🐛 Dépannage

### Problèmes Courants

**Erreur de mémoire lors du clustering :**
```python
# Réduire le nombre de features TF-IDF
tfidf = TfidfVectorizer(max_features=20, stop_words='english')
```

**Problème d'encodage des caractères :**
```python
# Spécifier l'encodage lors du chargement
df = pd.read_csv('data.csv', encoding='utf-8')
```


