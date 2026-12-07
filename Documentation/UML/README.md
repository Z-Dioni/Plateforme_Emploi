# Documentation UML

Cette partie rassemble les diagrammes UML de la plateforme de mise en relation entre candidats et entreprises. Les diagrammes sont écrits en [PlantUML](https://plantuml.com/) et leurs fichiers source (`.puml`) peuvent être consultés et modifiés comme du texte.

## Diagrammes disponibles

| Fichier | Contenu |
| --- | --- |
| [usecase.puml](usecase.puml) | Diagramme de cas d’utilisation : fonctionnalités accessibles au visiteur, au candidat, à l’entreprise et à l’administrateur. |
| [diagramme_classes.puml](diagramme_classes.puml) | Diagramme de classes : utilisateurs et rôles, offres, candidatures, CV, notifications, catégories et signalements, avec leurs relations et statuts. |
| [sequence_inscription.puml](sequence_inscription.puml) | Inscription d’un candidat, avec vérification de l’adresse e-mail et gestion d’un compte déjà existant. |
| [sequence_candidature.puml](sequence_candidature.puml) | Dépôt d’une candidature, avec vérification de la disponibilité de l’offre et des candidatures en doublon. |
| [sequence_traitement_candidature.puml](sequence_traitement_candidature.puml) | Consultation et mise à jour des candidatures reçues par une entreprise, avec contrôle d’accès et notification du candidat. |
| [sequence_validation_offre.puml](sequence_validation_offre.puml) | Soumission d’une offre par une entreprise, puis validation ou refus par un administrateur. |
| [sequence_recherche_candidats_entreprise.puml](sequence_recherche_candidats_entreprise.puml) | Recherche de candidats par une entreprise. |
| [sequence_signalement_offre.puml](sequence_signalement_offre.puml) | Signalement d’une offre et traitement par un administrateur. |

Les diagrammes de séquence montrent les échanges entre les acteurs, l’interface Angular, les contrôleurs et services de l’API ainsi que la base de données MySQL.

## Prévisualiser avec Visual Studio Code

Les fichiers `.puml` contiennent du code PlantUML, encadré par `@startuml` et `@enduml`. Ce code ne lance pas l’application : PlantUML l’interprète pour produire une image du diagramme.

1. Dans Visual Studio Code, ouvrez **Extensions** (`Ctrl+Shift+X`), recherchez **PlantUML** et installez l’extension **PlantUML** publiée par *jebbs*.
2. Installez Java (JRE ou JDK) et vérifiez que la commande `java` est accessible dans le terminal avec `java -version`. Graphviz peut aussi être nécessaire pour le rendu de certains types de diagrammes ; installez-le et vérifiez la commande `dot -V` si l’extension le demande.
3. Ouvrez un fichier `.puml`, puis lancez **PlantUML: Preview Current Diagram** depuis la palette de commandes (`Ctrl+Shift+P`). L’aperçu se met à jour lorsque vous enregistrez le fichier.
4. Pour enregistrer une image depuis l’extension, lancez **PlantUML: Export Current Diagram** et choisissez le format proposé.

## Générer des images en ligne de commande

Vous pouvez aussi générer les images avec PlantUML en ligne de commande. Il faut Java et le fichier `plantuml.jar` (téléchargeable depuis [plantuml.com](https://plantuml.com/download)). Dans un terminal PowerShell, placez-vous dans `Documentation\UML` et exécutez :

```powershell
java -jar .\plantuml.jar -tpng .\*.puml
```

Remplacez `.\plantuml.jar` par le chemin vers le fichier JAR si celui-ci se trouve ailleurs. Pour ne générer qu’un diagramme, remplacez `.\*.puml` par son nom, par exemple `.\usecase.puml`. L’option `-tpng` produit des fichiers PNG à côté des sources ; utilisez `-tsvg` à la place pour générer des fichiers SVG. La génération n’exécute pas le code de l’application.

GitHub affiche les fichiers `.puml` comme du texte et ne les transforme pas automatiquement en diagrammes. Pour afficher les diagrammes dans le dépôt, ajoutez les images générées et référencez-les avec des liens Markdown relatifs.

## À propos

Ces diagrammes documentent la conception fonctionnelle et technique du projet. Ils servent de support de compréhension et de discussion ; en cas d’évolution du projet, pensez à vérifier que les diagrammes concernés restent cohérents avec le comportement attendu.
