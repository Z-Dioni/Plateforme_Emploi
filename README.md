# Plateforme de mise en relation entre demandeurs d'emploi et entreprises

> Projet de Génie Informatique, L3 Groupe 2. Application Web responsive.

## Présentation

Cette plateforme centralise les offres d'emploi, les profils professionnels et les candidatures dans un espace en ligne. Elle met en relation les demandeurs d'emploi et les entreprises qui recrutent.

La plateforme facilite la mise en relation, mais elle ne garantit pas l'embauche. La décision finale revient aux entreprises et aux candidats.

## Contexte et problématique

Les candidats ont du mal à trouver des offres adaptées à leurs compétences. Les entreprises ont du mal à identifier les bons profils.

**Problématique :** comment offrir aux demandeurs d'emploi et aux entreprises une plateforme simple, sécurisée et accessible. Elle doit faciliter la diffusion des offres, le dépôt des CV, la recherche de profils et le suivi des candidatures.

## Objectifs

**Objectif général :** concevoir et réaliser une plateforme Web fiable. Elle gère de façon centralisée les profils, les offres et les candidatures.

**Objectifs spécifiques :**
- Gérer l'inscription, la connexion et les comptes.
- Créer et mettre à jour les profils des candidats et des entreprises.
- Déposer, remplacer et supprimer les CV.
- Créer, modifier et publier des offres d'emploi.
- Rechercher des offres et des profils avec plusieurs critères.
- Postuler aux offres et suivre l'état des candidatures.
- Permettre aux entreprises de traiter les candidatures reçues.
- Fournir à l'administrateur des outils de gestion et de modération.

## Périmètre

### Version 1 (MVP)
- Site responsive (ordinateur, tablette, smartphone).
- Gestion des comptes candidats, entreprises et administrateurs.
- Profils candidats et gestion des CV.
- Création, modification, publication et clôture des offres.
- Recherche et filtrage des offres.
- Recherche de profils par les entreprises, selon les autorisations.
- Dépôt et suivi des candidatures.
- Notifications dans l'application ou par e-mail, si le service est configuré.
- Espace d'administration.

### Hors périmètre
- La décision finale de recrutement.
- La signature des contrats.
- La gestion administrative des employés après recrutement.
- Toute garantie de recrutement.

## Acteurs et fonctionnalités

| Acteur | Fonctionnalités principales |
|---|---|
| Visiteur | Consulter la page d'accueil, les offres publiques et leurs détails. S'inscrire ou se connecter. |
| Candidat | Gérer son compte, son profil (formation, expériences, compétences, langues, visibilité) et son CV. Rechercher des offres, postuler et suivre ses candidatures. |
| Entreprise / recruteur | Gérer son compte et sa vérification. Créer, publier, suspendre et clôturer des offres. Traiter les candidatures, ajouter des notes internes et rechercher des profils. |
| Administrateur | Gérer les utilisateurs, vérifier les entreprises, modérer les offres, gérer les catégories, consulter les statistiques et suivre la sécurité. |

### Statuts d'une candidature
`Envoyée` → `En cours d'examen` → `Présélectionnée` → `Refusée` ou `Retenue`

### Contenu d'une offre
Une offre comprend :
- l'intitulé et la description du poste ;
- les missions principales ;
- les compétences requises ;
- le niveau d'études et l'expérience souhaités ;
- le lieu de travail et le type de contrat ;
- la date limite et le mode de candidature.

### Critères de recherche
- **Offres :** poste, secteur, localisation, type de contrat, niveau d'expérience, date de publication.
- **Profils :** compétences, formation, expérience, secteur, localisation, disponibilité.

## Règles de gestion

- Une adresse e-mail correspond à un seul compte.
- Chaque utilisateur n'accède qu'aux fonctionnalités de son rôle.
- Un candidat ne modifie que son profil et ne voit que ses candidatures.
- Une entreprise ne voit que les candidatures de ses offres. Elle n'accède qu'aux profils rendus visibles par les candidats.
- Une entreprise ne modifie ou ne clôture que ses propres offres.
- Une candidature n'est possible que si l'offre est publiée et que sa date limite n'est pas dépassée.
- Les candidatures en double sont interdites.
- Les CV ne sont jamais accessibles par une URL publique non protégée.
- Les mots de passe ne sont jamais stockés en clair.
- Les actions administratives sensibles sont réservées aux administrateurs autorisés et journalisées.

## Base de données

**Relations principales :**
- Un utilisateur a un rôle.
- Un candidat est lié à un utilisateur et peut avoir un ou plusieurs CV.
- Une entreprise publie plusieurs offres. Une offre appartient à une seule entreprise.
- Un candidat envoie plusieurs candidatures. Une offre en reçoit plusieurs. Chaque candidature concerne un seul candidat et une seule offre.
- Un utilisateur peut recevoir plusieurs notifications.

Les mots de passe sont hachés. Les CV sont stockés dans un espace protégé, et la base ne garde que leurs métadonnées et leur emplacement. Le modèle final (MCD/MLD) sera établi pendant la conception.

## Architecture

Le projet suit une architecture Web en trois parties :
- **Frontend :** interface utilisateur et interactions.
- **Backend :** logique métier et contrôle des droits.
- **Base de données :** stockage des informations.

**Flux :**
1. L'utilisateur accède à la plateforme depuis son navigateur.
2. Le frontend transmet les demandes au backend.
3. Le backend vérifie les droits et applique les règles de gestion.
4. Le backend lit ou écrit dans la base de données.
5. Le résultat revient au frontend, qui l'affiche.

**Hébergement :** accès en ligne multi-appareils, nom de domaine, HTTPS, sauvegardes régulières et restauration des données. Le choix final des technologies dépend des compétences de l'équipe et des contraintes du projet.

> *À compléter : technologies retenues (frontend, backend, base de données).*

## Sécurité et données personnelles

- Hachage sécurisé des mots de passe et authentification.
- Droits d'accès par rôle.
- Protection des fichiers CV.
- Validation des formulaires et protection contre les attaques Web courantes.
- HTTPS en production et sauvegardes régulières.
- Journalisation des actions administratives sensibles.
- Contrôle de la visibilité des profils.
- Politique de confidentialité sur l'usage et la conservation des données.

## Résultats attendus

- Plateforme Web fonctionnelle et responsive.
- Inscription et connexion sécurisées.
- Espaces candidat, entreprise et administrateur.
- Moteur de recherche et de filtrage.
- Suivi des candidatures.
- Base de données organisée et sécurisée.
- Documentation technique et fonctionnelle.

## Évolutions possibles

- Notifications avancées par SMS et e-mail.
- Recommandation automatique d'offres.
- Génération automatique de CV.
- Messagerie intégrée entre candidats et recruteurs.
- Application mobile Android et iOS.
- Analyse statistique du marché de l'emploi.
- Gestion de plusieurs recruteurs par entreprise.

## Installation

> *À compléter une fois les technologies choisies : prérequis, clonage du dépôt, configuration, lancement.*

## Équipe

> *À compléter : noms des membres du groupe 2 (L3 Génie Informatique).*

Le cahier des charges ne contient pas le tableau des technologies (10.1), celui des entités (9.1) ni celui des interfaces. Ces tableaux manquaient dans le texte que vous avez collé, donc je les ai laissés en « à compléter ». Si vous me les envoyez, je les ajouterai au README.
