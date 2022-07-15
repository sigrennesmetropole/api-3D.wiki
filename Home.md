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

[[https://github.com/sigrennesmetropole/api-3D/blob/develop/documentation/architecture.png]]
  
La solution repose sur :
* Une page html statique mettant à disposition des liens Hypertextes vers les fichiers disponibles au téléchargement. Cette page pourra être conçue afin de correspondre à la charte graphique en vigueur chez Rennes Métropole. Elle pourra à l’avenir être modifiée en toute autonomie par Rennes Métropole afin de mettre à dispositions de nouveaux fichiers à télécharger.
* Une Api Rest respectant les standards en la matière permettant la mise à disposition de données en « Streaming ». Le contrat d’interface de cette api sera spécifié conjointement avec les équipes de Rennes Métropole. Il se matérialisera par un fichier au format yaml qui pourra être mise à disposition de :
  *   Rennes Métropole pour ajouter les commentaires de description des APIs. Ce fichier sera ensuite reversé aux équipes de développement CGI afin d’être intégré à la documentation en ligne.
  *   Partenaires techniques réalisant des développements exploitant l’API 3D. Ce fichier leur permettra de générer simplement un serveur de test pour leurs besoins de développement. Cette solution leur permettra d’anticiper la livraison finale de l’API 3D (Exemple : Jumeau numérique).
* Un composant Importer/Exporter de 3DcityDB permettant d’extraire des CityJSON ou CityGML de la base de données.

# Description de la solution
## Composants techniques
### Serveur d’application Node.JS

Node.js est une plateforme logicielle libre en JavaScript, orientée vers les applications réseau évènementielles hautement concurrentes qui doivent pouvoir monter en charge. De ce fait, Node.js est particulièrement adapté à l’hébergement d’application d’API.

Node.js a également pour but de rendre les applications qu’il héberge modulables et évolutives. En effet, une application doit être capable d'évoluer facilement en fonction de la charge qui lui est imposée (Par exemple, fort nombre de visites), un nouveau besoin ou encore un changement d'emplacement ou de type de base de données. Ce genre d'évènement doit être facilement gérable. C'est pourquoi Node.js utilise une grande variété de bibliothèques que l'on appelle modules qui peuvent être ajouter facilement et qui permettent ainsi de palier facilement à d’éventuels nouveaux besoins.

Parmi les modules natifs de Node.js, on retrouve http qui permet le développement de serveur http, ce qui autorise, lors du déploiement d'applications développés avec Node.js, de ne pas installer et utiliser des serveurs web tels que Nginx ou Apache.

### Langage de développement

Node.Js permet l’exécution de code JavaScript coté serveur. Plusieurs langages de développements dérivés de JavaScript peuvent être utilisés afin de programmer l’application que l’on souhaite développer. L’API 3D sera développée en TypeScript qui est le langage de référence pour le développement d’applications sous Node.JS.

TypeScript est un langage de programmation libre et open source développé par Microsoft qui a pour but d'améliorer et de sécuriser la production de code JavaScript. Il s'agit d'un sur-ensemble syntaxique strict de JavaScript (c'est-à-dire que tout code JavaScript correct peut être utilisé avec TypeScript). Le code TypeScript est « transcompilé » en JavaScript, et peut ainsi être interprété par n'importe quel navigateur web ou moteur JavaScript.
TypeScript permet un typage statique optionnel des variables et des fonctions, la création de classes et d'interfaces, l'import de modules, tout en conservant l'approche non-contraignante de JavaScript. Il supporte la spécification ECMAScript 6.

### Open API (Swagger)

Swagger est un projet open source lancé par une Startup en 2010. L’objectif est de mettre en place un Framework qui va permettre aux développeurs de documenter et de designer des API, tout en maintenant une synchronisation avec le code.

Parallèlement au développement du Framework, une spécification Swagger a été mise en place pour définir le standard à respecter pour designer et documenter son API. Le projet a attiré l’attention de nombreux développeurs, et est devenu la technologie la plus populaire pour designer et décrire les API RESTful.

En janvier 2016 le projet Swagger Spécification a été renommé OpenAPI Spécification (OAS) et est passé sous la gouvernance de la fondation Linux. L’OPEN API Initiative a été créé par la fondation pour offrir un cadre de travail aux entreprises participantes.
 
La spécification OpenAPI définie un standard, une interface de description de langage de programmation agnostique pour les API REST, qui permet à la fois aux humains et aux machines de découvrir et comprendre les capacités offertes par un service sans avoir besoin d’accéder à son code, consulter une documentation supplémentaire, ou analyser le trafic réseau.

Lorsqu’une API a été correctement définie avec OpenAPI, les développeurs peuvent comprendre et interagir avec le service avec beaucoup moins d’effort d’implémentation.

L’open API initiative met à disposition des équipes de développements 3 outils qui seront exploités dans le cadre de ce projet :
* OpenAPI Editor : un éditeur WYSIWIG permettant de rédiger au format yaml la définition du contrat d’interface d’une API. Il peut être utilisé en ligne (https://editor.swagger.io/) ou être installé simplement sur un poste de développement ou encore sur un serveur interne à une organisation afin de le mettre à disposition de l’ensemble des collaborateurs.
* OpenAPI UI : il s’agit d’une librairie pouvant être intégrée à n’importe quel développement Web et qui s’appuie sur le fichier yaml afin de générer dynamiquement la documentation en ligne de l’API. Il génère également des formulaires de saisies pour chacune des API permettant ainsi aux utilisateurs finaux de s’authentifier et d’exploiter l’API en mode « Test » sans avoir besoin de réaliser le moindre développement de leur côté.
* OpenAPI CodeGen : il s’agit d’un composant exécutables en ligne de commande permettant à partir du contrat d’interface Yaml de générer l’ossature de l’application exposant les APIs Rest. Il garantit ainsi une compatibilité totale entre la documentation en ligne et l’implémentation réelle de l’API. Le code peut ainsi être généré en plus d’une dizaine de langages cibles. En outre, il permet de générer le code « client » nécessaire aux applications qui seraient amenées à consommer l’API exposée.

La norme définie par open API et les outils présentés ci-dessus représentent un accélérateur de développement significatif pour l’API3D et les services amenés à l’utiliser.

# Installation
## Prérequis
* [Installation de docker](https://docs.docker.com/engine/install/)
* [Installation de compose](https://docs.docker.com/compose/install/) 
* [Création d'un token GitHub pour pouvoir télécharger le package depuis la VM](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) en sélectionnant l'option "read:packages"
## Configuration
Création d'un fichier de variable d'environnement en se basant sur le [ficher d'exemple](https://github.com/sigrennesmetropole/api-3D/blob/develop/compose/sample.env).
 
|    Nom de la variable |    Description |
|---|---|
|COMPOSE_PROJECT_NAME| Nom technique pour le groupe Docker|
|environnement| Nom de l'environnement (dev,recette,prod)|
|version| Version du [package](https://github.com/sigrennesmetropole/api-3D/pkgs/container/api-3d) sur GitHub |
|port| port d'écoute local du conteneur (utilisé pour Apache/Nginx)|
|impexp_local_path| Chemin sur la VM de l'installation de l'importer/exporter |
|download_file_path| Chemin sur la VM de stockage des fichiers disponibles sur la page de téléchargement|
|DB_USERNAME| Nom de l'utilisateur de la base de données|
|DB_HOST| Host de la base de données|
|DB_DATABASE| Nom de la base de données|
|DB_PASSWORD| Mot de passe de la base de données|
|DB_PORT| Port d'écoute de la base de données|
|HTTP_PROXY| URL du proxy si nécessaire|
|PROXY_HOST| Host du proxy si nécessaire|
|PROXY_PORT| Port du proxy si nécessaire|
|BBOX_MAX_SIZE| Taille maximum de requête sur BBOX en km² (défaut 10km²)|

## Connexion de docker à Github sur la VM

Utilisez le token généré en prérequis dans la commande suivante:

        docker login ghcr.io -u <USERNAME_GITHUB> -p <TOKEN_GITHUB>

## Dépot des fichiers nécéssaires

Créer un dossier spécifique à l'installation du projet et déposer dans ce dossier les fichiers suivants:
* [deploy-env.yml](https://github.com/sigrennesmetropole/api-3D/blob/develop/compose/deploy-env.yml)
* < NomEnvironnement >.env 

## Lancement de l'application

Dans le dossier d'installation, lancer la commande suivante:

        docker compose --env-file < NomEnvironnement >.env -f deploy-env.yml up -d

Vérifier que le conteneur est démarré avec la commande:

        docker ps

# Accès à l'application

La page de téléchargement est disponible à l'adresse suivante (en fonction de la configuration du serveur Apache/Nginx): 
* <URL_SERVEUR>/telechargements

La page de documentation swagger est disponible à l'adresse suivante (en fonction de la configuration du serveur Apache/Nginx): 
* <URL_SERVEUR>/api-docs/#/

# Ajout/ Suppression de bloc de métadonnées

Le mécanisme d'affichage de bloc se repose sur une variable d'environnement "FILES_IDS" présente dans le fichier "deploy-env.yml". Cette variable contient la liste des ID des métadonnées à aller récupérer séparés par une ",". 
Pour ajouter ou supprimer un bloc, il faut modifier cette variable d'environnement. 
Pour qu'un fichier soit disponible en téléchargement, il faut ajouter le fichier dans le dossier renseigné dans le fichier de variables d'environnement dans la variable "download_file_path" et ajouter une variable d'environnement ayant pour nom l'ID de la métadonnée et pour valeur le nom du fichier avec son extension dans "deploy-env.yml".

exemple:

        3faad540-1cc3-4224-a326-2bf1e8f550bc: 3d_rennesmetropole_terrain_maillage.zip

        72bca5d3-ee31-4a83-8a92-837e8d048cc3: 3d_rennesmetropole_terrain_raster.zip

        0d75bd55-be52-4493-9bd7-f623c49f6531: 3d_rennesmetropole_batis_cityjson.zip

        7f742cc7-97db-4619-bcf2-fc8451c22015: 3d_rennesmetropole_irradiance.zip

        FILES_IDS: 3faad540-1cc3-4224-a326-2bf1e8f550bc,72bca5d3-ee31-4a83-8a92-837e8d048cc3,0d75bd55-be52-4493-9bd7-f623c49f6531,7f742cc7-97db-4619-bcf2-fc8451c22015

Un redémarrage du conteneur est nécessaire pour être pris en compte.