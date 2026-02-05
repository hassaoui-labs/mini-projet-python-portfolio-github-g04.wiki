Bienvenue dans la documentation du projet **mini-projet-python-portfolio-github-g04**.

Ce projet est une application développée en **Python** permettant d'analyser
automatiquement les repositories GitHub d'un utilisateur et de générer
un **portfolio professionnel en HTML**.

## Objectif principal
Créer une vitrine claire et structurée des projets GitHub en affichant :
- le nombre de commits
- les langages utilisés
- les étoiles (stars)
- les forks
- un score calculé automatiquement

## Technologies utilisées
- Python 3
- GitHub REST API
- HTML5 / CSS3

# Présentation du projet

Le projet Portfolio GitHub Generator a pour but de faciliter la création
d'un portfolio professionnel à partir des données GitHub.

Il permet d'automatiser l'analyse des repositories publics et de générer
une page web statique prête à être consultée dans un navigateur.

# Architecture du projet

Le projet est organisé de manière modulaire afin de séparer les responsabilités.

## Arborescence

assets/
templates/
output/
analyzer.py
config.py
github_api.py
html_generator.py
main.py

# Fonctionnement

1. L'utilisateur saisit un nom d'utilisateur GitHub.
2. Les repositories sont récupérés via l'API GitHub.
3. Chaque repository est analysé (commits, langages, stars, forks).
4. Un score est calculé.
5. Un portfolio HTML est généré dans le dossier output.

# Analyse et calcul du score

Chaque repository est analysé selon plusieurs critères.

## Formule du score
Score = (Commits × 2) + (Stars × 5) + (Forks × 3)

Cette formule permet de mettre en avant les projets les plus actifs
et les plus populaires.

# Interface HTML / CSS

Le portfolio est présenté sous forme de cartes (cards).

Chaque carte affiche :
- le nom du repository
- les statistiques principales
- un lien vers GitHub

Le CSS permet un affichage responsive et une présentation claire.

# Conclusion

Le projet Portfolio GitHub Generator démontre l'utilisation de l'API GitHub
pour analyser des repositories et générer automatiquement un portfolio web.

La structure du projet est claire, modulaire et facilement extensible.


