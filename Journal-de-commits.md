# Journal de commits

Cette page présente le journal des commits du projet **mini-projet-python-portfolio-github-g04**.
Elle permet de suivre l'évolution du projet et de comprendre les différentes étapes de son développement.


## Objectif du journal de commits
Le journal de commits a pour but de :
- tracer l'historique du développement,
- justifier les choix techniques réalisés,
- montrer la progression du projet étape par étape,
- faciliter la compréhension et la maintenance du code.



## Historique des commits

### Commit 1 — Initial commit
**Description :**
- Création du dépôt GitHub.
- Ajout des fichiers de base (`README.md`, `LICENSE`).
- Mise en place de la structure initiale du projet.


### Commit 2 — API GitHub : récupération des repositories
**Description :**
- Implémentation du fichier `github_api.py`.
- Utilisation de l'API GitHub pour récupérer les repositories d'un utilisateur.
- Gestion des erreurs de requêtes (codes HTTP).



### Commit 3 — Analyse des commits et langages
**Description :**
- Ajout du fichier `analyzer.py`.
- Calcul du nombre de commits par repository.
- Récupération des langages utilisés via l'endpoint GitHub `/languages`.
- Calcul d'un score basé sur commits, stars et forks.

### Commit 4 — Génération du portfolio HTML
**Description :**
- Création du template `templates/portfolio.html`.
- Utilisation de Jinja2 pour injecter les données analysées.
- Génération automatique du fichier `output/portfolio.html`.



### Commit 5 — Mise en forme avec CSS
**Description :**
- Ajout du fichier `assets/style.css`.
- Mise en place d’une grille responsive.
- Affichage des repositories sous forme de cartes (cards).



### Commit 6 — Améliorations et corrections
**Description :**
- Correction des chemins des fichiers CSS.
- Amélioration de la lisibilité du portfolio.
- Stabilisation de l’application.



## Conclusion du journal de commits
Le journal de commits montre une progression logique du projet :
- initialisation,
- récupération des données,
- analyse,
- génération HTML,
- amélioration de l'interface.

Chaque commit correspond à une étape fonctionnelle clairement identifiée,
ce qui garantit la traçabilité et la qualité du développement.
