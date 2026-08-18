### **Prévision de la pollution atmosphérique**

### Introduction

La qualité de l'air constitue un enjeu important pour la santé publique et la protection de l'environnement. Les niveaux de pollution atmosphérique peuvent varier quotidiennement sous l'influence des conditions météorologiques et de la dynamique temporelle de la pollution.

La capacité à prévoir les niveaux futurs de pollution peut permettre d'anticiper les périodes de forte pollution et de faciliter la mise en place de mesures préventives.

Dans ce contexte, ce projet consiste à développer un modèle de prévision de la pollution atmosphérique quotidienne à partir de données historiques de pollution et de variables météorologiques.

Le jeu de données contient plusieurs variables explicatives, notamment la date, le point de rosée (dew), la température (temp), la pression atmosphérique (press), la vitesse du vent (wnd_spd), la neige (snow), la pluie (rain) et le niveau de pollution de la veille (pollution_yesterday).

La variable cible est pollution_today, qui représente le niveau de pollution enregistré au cours de la journée.

Plusieurs modèles de séries temporelles seront étudiés et comparés : **AR, MA, ARMA, ARIMA et SARIMA**, afin d'identifier l'approche offrant les meilleures performances de prévision.

### Problème métier 

La pollution atmosphérique peut représenter un risque important pour la santé des populations, notamment lors des épisodes de forte concentration de particules fines.

Cependant, les niveaux de pollution varient en fonction des conditions météorologiques et des niveaux de pollution observés les jours précédents. Une absence d'anticipation de ces épisodes peut limiter la capacité des autorités à mettre en place rapidement des mesures préventives.

Le problème métier consiste donc à **prévoir le niveau quotidien de pollution atmosphérique afin d'améliorer l'anticipation des épisodes de pollution et de faciliter la prise de décision environnementale**.

Un système de prévision fiable pourrait notamment contribuer à :

- Anticiper les périodes de forte pollution ;
- Améliorer la surveillance de la qualité de l'air ;
- Informer les populations en cas de risque élevé ;
- Aider les autorités à prendre des mesures préventives ;
- Mieux comprendre la dynamique temporelle de la pollution ;
- Améliorer la planification des actions de réduction de la pollution.


### Objectifs du projet

#### Objectif principal

Développer un modèle capable de prévoir le niveau quotidien de pollution atmosphérique à partir des données historiques.

#### Objectifs spécifiques

Le projet vise à :

- Analyser l'évolution temporelle de la pollution ;
- Identifier les tendances et les éventuelles saisonnalités ;
- Étudier les relations entre la pollution et les variables météorologiques ;
- Analyser l'influence du niveau de pollution de la veille sur celui du jour courant ;
- Vérifier les propriétés statistiques de la série temporelle ;
- Développer différents modèles de prévision ;
- Comparer les performances des modèles ;
- Sélectionner le modèle offrant les meilleures performances prédictives.

### Outils et technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

###  Feuille de route du projet

#### Phase 1 - Compréhension du problème métier
Définition du contexte, du problème métier et des objectifs.
#### Phase 2 - Compréhension des données
Découverte du jeu de données, description des variables et analyse de leur qualité.
#### Phase 3 - Nettoyage des données
Traitement des valeurs manquantes, des doublons, des anomalies et préparation des données.
#### Phase 4 - Analyse exploratoire des données
Analyse descriptive, visualisation, corrélations, évolution temporelle, tendance et saisonnalité.
#### Phase 5 - Modélisation
Construction et entraînement des modèles AR, MA, ARMA, ARIMA et SARIMA.
#### Phase 6 - Évaluation
Comparaison des performances des modèles et analyse des résidus.
#### Phase 7 - Sélection du modèle
Sélection du modèle présentant les meilleures performances prédictives.
├── README.md
└── requirements.txt
