# Documentation UML

Cette partie rassemble les diagrammes UML de la plateforme de mise en relation entre candidats et entreprises. Les diagrammes sont écrits en [PlantUML](https://plantuml.com/) et leurs fichiers source (`.puml`) peuvent être consultés et modifiés comme du texte.

## Diagrammes disponibles

| Fichier | Contenu |
| --- | --- |
| [usecase.puml](usecase.puml) | Diagramme de cas d’utilisation : fonctionnalités accessibles au visiteur, au candidat, à l’entreprise et à l’administrateur. |
| [diagramme_classes.puml](diagramme_classes.puml) | Diagramme de classes : utilisateurs et rôles, offres, candidatures, CV, notifications, catégories et signalements, avec leurs relations et statuts. |
| [sequence_inscription.puml](sequence_inscription.puml) | Inscription d’un candidat, avec vérification de l’adresse e-mail et gestion d’un compte déjà existant. |
| [sequence_connexion.puml](sequence_connexion.puml) | Connexion : vérification des identifiants, du statut du compte et génération d’un jeton JWT en cas de succès. |
| [sequence_candidature.puml](sequence_candidature.puml) | Dépôt d’une candidature, avec vérification de la disponibilité de l’offre et des candidatures en doublon. |
| [sequence_traitement_candidature.puml](sequence_traitement_candidature.puml) | Consultation et mise à jour des candidatures reçues par une entreprise, avec contrôle d’accès et notification du candidat. |
| [sequence_validation_offre.puml](sequence_validation_offre.puml) | Soumission d’une offre par une entreprise, puis validation ou refus par un administrateur. |

Les diagrammes de séquence montrent les échanges entre les acteurs, l’interface Angular, les contrôleurs et services de l’API ainsi que la base de données MySQL.

## Prévisualiser les diagrammes

GitHub affiche les fichiers `.puml` comme du texte, mais ne les transforme pas automatiquement en diagrammes. Pour les prévisualiser, vous pouvez :

- ouvrir un fichier `.puml` dans Visual Studio Code avec une extension PlantUML et utiliser sa commande de prévisualisation ;
- installer Java et PlantUML, puis générer des images depuis le dossier `Documentation\UML` :

```powershell
java -jar plantuml.jar -tpng *.puml
```

La commande crée une image PNG pour chaque diagramme dans le dossier courant. Pour afficher les diagrammes directement dans GitHub, ajoutez les images générées au dépôt et référencez-les avec des liens Markdown relatifs.

## À propos

Ces diagrammes documentent la conception fonctionnelle et technique du projet. Ils servent de support de compréhension et de discussion ; en cas d’évolution du projet, pensez à vérifier que les diagrammes concernés restent cohérents avec le comportement attendu.
