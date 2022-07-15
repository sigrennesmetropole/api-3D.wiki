# Objectifs
Le premier objectif de cette API est de faciliter le téléchargement des données 3D du Jumeau Numérique pour un usage professionnel.

En effet, l'un des principaux obstacles à la distribution de données 3D via des API est le volume considérable de données. Il est déjà prévu de partager des données 3D non pas basées sur des API, mais sur des systèmes de fichiers, comme celui que le gouvernement néerlandais a établi sur son Geo Portal en 2020. Mais les objets 3D ne peuvent pas être interrogés directement : si l'utilisateur a besoin d'extraire des données pour une zone spécifique, il est contraint de télécharger le fichier de la tablette où se trouve la zone, au lieu de seulement la zone où se trouve la zone. En conclusion, l'inconvénient de ce système est le manque de flexibilité, d'évolutivité et d'efficacité. La mise en œuvre d'API est une alternative technique efficace pour atteindre les objectifs de diffusion d’un grand volume de données 3D.

Le deuxième objectif est de mettre à disposition un service d’accès par flux à la données 3D pour des besoins de visualisation ou de simple consultation. L’enjeu est de pouvoir proposer un service robuste et rapide de diffusion de flux de données géographiques 3D texturés tout en garantissant une conformité avec les normes OGC.

# Architecture générale

La solution proposée est un application JavaScript développée à l’aide de la suite logiciel Swagger et hébergée sur un serveur d’application NodeJS.
La Solution API3D est découpée en plusieurs modules constituant ainsi une architecture classique en 3 Tiers.
* Tiers présentation :
  *   Module API statique
  *   Module API 3d (Streaming)
  *   Module de documentation en ligne de l’Api 3D
* Tiers service :
  *   Couche de Service
* Tiers data
  *   Couche d’accès aux données 3DcityDB
  *   Couche d’accès aux données GeoServer
  *   Couche d’accès aux données « Fichiers »


Le schéma ci-dessous présente l’architecture de la solution
![](https://github.com/sigrennesmetropole/api-3D/tree/develop/documentation/architecture.png)
  
La solution repose sur :
* Une page html statique mettant à disposition des liens Hypertextes vers les fichiers disponibles au téléchargement. Cette page pourra être conçue afin de correspondre à la charte graphique en vigueur chez Rennes Métropole. Elle pourra à l’avenir être modifiée en toute autonomie par Rennes Métropole afin de mettre à dispositions de nouveaux fichiers à télécharger.
* Une Api Rest respectant les standards en la matière permettant la mise à disposition de données en « Streaming ». Le contrat d’interface de cette api sera spécifié conjointement avec les équipes de Rennes Métropole. Il se matérialisera par un fichier au format yaml qui pourra être mise à disposition de :
  *   Rennes Métropole pour ajouter les commentaires de description des APIs. Ce fichier sera ensuite reversé aux équipes de développement CGI afin d’être intégré à la documentation en ligne.
  *   Partenaires techniques réalisant des développements exploitant l’API 3D. Ce fichier leur permettra de générer simplement un serveur de test pour leurs besoins de développement. Cette solution leur permettra d’anticiper la livraison finale de l’API 3D (Exemple : Jumeau numérique).
* Un composant Importer/Exporter de 3DcityDB permettant d’extraire des CityJSON ou CityGML de la base de données.

