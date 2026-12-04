### Evaluation 


# ID : KOFL2008070001
# NOM COMPLET: Koffi lahoban jean-eudes
# NIVEAU : Licence 2
# FILIERE : Informatique Option Genie Logiciel


1. CONTEXTE :
Vous êtes développeurs dans l'équipe d'une jeune entreprise numérique de Yamoussoukro. Un client demande un outil de 
suivi de tâches utilisable dans un navigateur. Règles de l'équipe : le code est partagé sur GitHub, personne ne commite 
directement sur main, et chaque modification passe par une Pull Request relue par le responsable de l'intégration. Vous avez 
une heure pour livrer la première version. Les manipulations se font dans le terminal de VS Code (menu Terminal › Nouveau 
terminal) et sur le site GitHub.

2. APPLICATION A REALISEE :

Page web à trois fichiers, placés à la racine du dépôt. Le code ci-dessous est fourni : chaque membre saisit uniquement le 
fichier de son rôle (les noms et identifiants sont imposés pour que les fichiers fonctionnent ensemble). Comportement : le 
bouton Ajouter ajoute la tâche saisie (champ vide ignoré) ; un clic sur une tâche la barre ; le compteur indique les tâches 
restantes.

3. Rôles et branches
Dépôt à créer : groupe-07-taches ,public.
Rôle Branche Fichier Nom et prénoms Identifiant GitHub
M1 · HTML feature-html index.html
M2 · CSS feature-css style.css
M3 · JavaScript feature-js script.js
M4 · Intégration feature-readme README.md

4. Ajout des commandes Docker

docker compose up -d --build
docker compose down 

5. Ajou de badge CI

![CI](https://github.com/jeaneudes-lang/groupe-07-taches/blob/main/.github/workflows/ci.yml/badge.svg)