# 1. Objectifs

Rennes Métropole souhaite diffuser ses données géographiques 3D. L'API 3D doit permettre de répondre à différents besoins d'utilisateurs des données 3D : usage professionnel ou personnel, options de textures ou non, obtention des données sur un secteur limité du territoire, données haute définition ou optimisées, etc.

Dans ce sens, l'API doit proposer un volet de téléchargement de fichiers (maquettes complètes HD, maquettes pour usage professionnel, données millésimées qui évoluent peu et nécessite une fréquence de téléchargement ajustée) et un volet d'accès à la donnée 3D par flux (donnée optimisée qui peut être facilement restreinte sur un secteur géographique) qui exploite une base de données de type [3DcityDB](https://www.3dcitydb.org/3dcitydb/).

La donnée 3D d'un large territoire peut représenter un volume important. L’enjeu est de pouvoir proposer un service robuste et rapide de diffusion de flux de données géographiques 3D tout en garantissant une conformité avec les normes OGC. Pour l'export des bâtiments 3D, la solution présente une gestion différenciée selon la demande et le poids du résultat : 
* si demande d'export sans texture et résultat léger : le résultat est un fichier plat (cityjson ou citygml) directement consultable
* si demande d'export sans texture et résultat lourd : le résultat est une archive zip contenant le fichier plat (cityjson ou citygml) 
* si demande d'export avec texture et résultat léger : le résultat est une archive zip contenant le fichier plat (cityjson ou citygml) et le dossier des textures
* si demande d'export avec texture et résultat lourd : le résultat est une URL de téléchargement de l'archive qui est disponible sur une durée limitée


# 2. Architecture générale

La solution proposée est un application JavaScript développée à l’aide de la suite logiciel Swagger et hébergée sur un serveur d’application NodeJS.
La Solution API3D est découpée en plusieurs modules constituant ainsi une architecture classique en 3 Tiers.
* Tiers présentation :
  *   Module API statique
  *   Module API 3d (Flux de données)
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
* Une Api Rest respectant les standards en la matière permettant la mise à disposition d'un flux de données. Le contrat d’interface de cette api sera spécifié conjointement avec les équipes de Rennes Métropole. Il se matérialisera par un fichier au format yaml qui pourra être mise à disposition de :
  *   Rennes Métropole pour ajouter les commentaires de description des APIs. Ce fichier sera ensuite reversé aux équipes de développement CGI afin d’être intégré à la documentation en ligne.
  *   Partenaires techniques réalisant des développements exploitant l’API 3D. Ce fichier leur permettra de générer simplement un serveur de test pour leurs besoins de développement. Cette solution leur permettra d’anticiper la livraison finale de l’API 3D.
* Un composant Importer/Exporter de 3DcityDB permettant d’extraire des CityJSON ou CityGML de la base de données.

# 3. Description de la solution
## 3.1. Composants techniques
### 3.1.1. Serveur d’application Node.JS
#### 3.1.1.1. Définition
[Node.js](https://nodejs.org/fr/) est une plateforme logicielle libre en JavaScript, orientée vers les applications réseau évènementielles hautement concurrentes qui doivent pouvoir monter en charge. De ce fait, Node.js est particulièrement adapté à l’hébergement d’application d’API.

Node.js a également pour but de rendre les applications qu’il héberge modulables et évolutives. En effet, une application doit être capable d'évoluer facilement en fonction de la charge qui lui est imposée (Par exemple, fort nombre de visites), un nouveau besoin ou encore un changement d'emplacement ou de type de base de données. Ce genre d'évènement doit être facilement gérable. C'est pourquoi Node.js utilise une grande variété de bibliothèques que l'on appelle modules qui peuvent être ajouter facilement et qui permettent ainsi de palier facilement à d’éventuels nouveaux besoins.

Parmi les modules natifs de Node.js, on retrouve http qui permet le développement de serveur http, ce qui autorise, lors du déploiement d'applications développés avec Node.js, de ne pas installer et utiliser des serveurs web tels que Nginx ou Apache.

#### 3.1.1.2. Utilisation de NodeJS
Ci dessous la liste des principaux modules utilisés et leurs utilités sur le projet

|    Nom du composant |    Description |
|---|---|
| [Express](https://expressjs.com/fr/)| Framework pour construire des applications web basées sur Node.js.|
| [EJS](https://ejs.co/) | Composant permettant de créer des templates de page HTML avec du code JavaScript. Utilisé pour la page de téléchargement. |
| [dotenv](https://www.npmjs.com/package/dotenv)| Permet de lire des variables d'environnement depuis un fichier.|
|[xml-js](https://www.npmjs.com/package/xml-js)| Permet de transformer des objets XML en JSON. Utilisé pour récupérer les métadonnées.|
|[jszip](https://www.npmjs.com/package/jszip)| Utilisé pour construire le zip en cas de demande de fichier avec textures.|
|[axios](https://www.npmjs.com/package/axios)| Client http permettant des configuration de proxy et de se connecter à des URLs sécurisées (https)|
### 3.1.2. Langage de développement

Node.Js permet l’exécution de code JavaScript coté serveur. Plusieurs langages de développements dérivés de JavaScript peuvent être utilisés afin de programmer l’application que l’on souhaite développer. L’API 3D sera développée en JavaScript car le générateur de serveur NodeJS d'OpenAPI génère du code javascript.

### 3.1.3. Open API (Swagger)
#### 3.1.3.1 Définition
La spécification OpenAPI définie un standard, une interface de description de langage de programmation agnostique pour les API REST, qui permet à la fois aux humains et aux machines de découvrir et comprendre les capacités offertes par un service sans avoir besoin d’accéder à son code, consulter une documentation supplémentaire, ou analyser le trafic réseau.

Lorsqu’une API a été correctement définie avec OpenAPI, les développeurs peuvent comprendre et interagir avec le service avec beaucoup moins d’effort d’implémentation.
#### 3.1.3.2 Pourquoi utiliser Open API

La spécification Open API (OAS) définit une description d'interface standard indépendante du langage de programmation pour les API REST, qui permet à la fois aux humains et aux machines de découvrir et comprendre les capacités offertes par un service sans avoir besoin d’accéder à son code, consulter une documentation supplémentaire, ou analyser le trafic réseau.

L’open API initiative met à disposition des équipes de développements 3 outils qui seront exploités dans le cadre de ce projet :
* OpenAPI Editor : un éditeur WYSIWIG permettant de rédiger au format yaml la définition du contrat d’interface d’une API. Il peut être utilisé en ligne (https://editor.swagger.io/) ou être installé simplement sur un poste de développement ou encore sur un serveur interne à une organisation afin de le mettre à disposition de l’ensemble des collaborateurs. 
Cet outils a été utilisé au début du projet afin de construire le contrat d'interface initial.
* OpenAPI UI : il s’agit d’une librairie pouvant être intégrée à n’importe quel développement Web et qui s’appuie sur le fichier yaml afin de générer dynamiquement la documentation en ligne de l’API. Il génère également des formulaires de saisies pour chacune des API permettant ainsi aux utilisateurs finaux de s’authentifier et d’exploiter l’API en mode « Test » sans avoir besoin de réaliser le moindre développement de leur côté. Cet outil est utilisé quand on se connecte sur la page de documentation de l'API.
* OpenAPI CodeGen : il s’agit d’un composant exécutables en ligne de commande permettant à partir du contrat d’interface Yaml de générer l’ossature de l’application exposant les APIs Rest. Il garantit ainsi une compatibilité totale entre la documentation en ligne et l’implémentation réelle de l’API. Le code peut ainsi être généré en plus d’une dizaine de langages cibles. En outre, il permet de générer le code « client » nécessaire aux applications qui seraient amenées à consommer l’API exposée. Cet outil a été utilisé au début du projet pour générer le socle applicatif une fois le contrat d'interface validé.

La norme définie par open API et les outils présentés ci-dessus représentent un accélérateur de développement significatif pour l’API3D et les services amenés à l’utiliser.

#### 3.1.3.3 Utilisation d'Open API

Création du contrat d'interface [openapi.yml](https://github.com/sigrennesmetropole/api-3D/blob/main/src/api/openapi.yaml) sur l'[éditeur swagger](https://editor.swagger.io/).

Génération du squelette du code source via le générateur NodeJS. 

# 4. Installation
## 4.1. Prérequis
* [Installation de docker](https://docs.docker.com/engine/install/)
* [Installation de compose](https://docs.docker.com/compose/install/) 
* [Création d'un token GitHub pour pouvoir télécharger le package depuis la VM](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) en sélectionnant l'option "read:packages"
## 4.2. Configuration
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
|DB_SCHEMA_EVOLUTION| Schéma de base de données pour les vues suivantes |
|DB_VIEW_ADDED_BUILDINGS| Nom de la vue des bâtiments ajoutés dans la base de données|
|DB_VIEW_MODIFIED_BUILDINGS| Nom de la vue des bâtiments modifiés dans la base de données|
|DB_VIEW_DELETED_BUILDINGS| Nom de la vue des bâtiments supprimés dans la base de données|
|PG_MAX_NB_CONNECTIONS| Nombre de connexions maximum|
|PG_CONNECT_TIMEOUT| Timeout de la connexion|
|PG_ROWS_LIMIT| Nombre maximum de lignes à retourner|
|COUCHE_ARBRES| Attribut couche envoyé a GeoServer pour la récupération de la végétation|
|COUCHE_MOBILIER| Attribut couche envoyé a GeoServer pour la récupération du mobilier urbain|
|DOWNLD_PATH| Répertoire racine de la gestion des fichiers téléchargeables |
|DOWNLD_FOLDERNAME| Nom du dossier qui contiendra les exports à télécharger |
|DOWNLD_LIMITSIZE_MO| Taille limite à partir de laquelle l'export texturé devient un fichier à télécharger et l'export non texturé est archivé |
|DOWNLD_RETENTION_MIN| Durée en minutes pendant laquelle me fichier téléchargeable restera disponible |
|DOWNLD_URL| Base de l'URL publique qui permet de télécharger un export|


**Point d'attention**: dans le cas où l'image docker est déployée sur le même serveur que la base de données 3dcitydb, il n'est pas possible d'utiliser la valeur localhost pour le champ DB_HOST. En effet, la valeur localhost fait référence au container docker uniquement.
La valeur DB_HOST peut prendre la valeur de l'adresse IP du serveur. 
Il est nécessaire d'autoriser le container docker à accéder à la base de données 3dcitydb dans le fichier pg_hba.conf de la base. Par exemple :
<pre>
# accès depuis un container docker qui tourne sur la même machine
host    all             all             172.17.0.0/16           trust
host    all             all             172.25.0.0/16           trust
</pre>

Il faut aussi préciser la méthode d'écoute dans le fichier postgresql.conf de la base de données. Par exemple : 
<pre>listen_addresses = '*'  </pre>

## 4.3. Connexion de docker à Github sur la VM

Utilisez le token généré en prérequis dans la commande suivante:

        docker login ghcr.io -u <USERNAME_GITHUB> -p <TOKEN_GITHUB>

## 4.4. Dépot des fichiers nécéssaires

Créer un dossier spécifique à l'installation du projet et déposer dans ce dossier les fichiers suivants:
* [deploy-env.yml](https://github.com/sigrennesmetropole/api-3D/blob/develop/compose/deploy-env.yml)
* < NomEnvironnement >.env 

## 4.5. Lancement de l'application

Dans le dossier d'installation, lancer la commande suivante:

        docker compose --env-file < NomEnvironnement >.env -f deploy-env.yml up -d

Vérifier que le conteneur est démarré avec la commande:

        docker ps

**Point d'attention** : si le numéro de version ne change pas (par exemple pour la branche develop), l'mage doit être mise à jour manuellement avec la commande suivante (après login)

        docker pull ghcr.io/sigrennesmetropole/api-3d:develop

## 4.6. Création d'une release

Pour créer une nouvelle release il faut aller sur la page [Release](https://github.com/sigrennesmetropole/api-3D/releases) et cliquer sur le bouton [Draft new release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) 

## 4.7. Générer une nouvelle image docker

Pour créer une image docker, il faut lancer le job [Docker](https://github.com/sigrennesmetropole/api-3D/actions/workflows/docker-publish.yml) disponible dans actions en choisissant la branche/tag voulu. Le résultat sera disponible dans la page [Package](https://github.com/sigrennesmetropole/api-3D/pkgs/container/api-3d)

# 5. Accès à l'application

La page de téléchargement est disponible à l'adresse suivante (en fonction de la configuration du serveur Apache/Nginx): 
* <URL_SERVEUR>/telechargements

La page de documentation swagger est disponible à l'adresse suivante (en fonction de la configuration du serveur Apache/Nginx): 
* <URL_SERVEUR>/api-docs/#/

# 6. Ajout/ Suppression de bloc de métadonnées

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

# 7. Ajouter un point d'entrée sur l'API
## 7.1. Modification du fichier Yaml
Les points d'entrée sont déclarés en suivant la norme Open API 3. La déclaration des services se fait via le fichier [Yaml](https://github.com/sigrennesmetropole/api-3D/blob/main/src/api/openapi.yaml).

Pour mieux comprendre la structure de ce fichier, la documentation est [disponible ici](https://swagger.io/specification/) mais vous pouvez aussi vous baser sur les points d'entrées déjà existant dans le fichier.

## 7.2. Modification de la couche controller
La couche [controller](https://github.com/sigrennesmetropole/api-3D/tree/main/src/controllers) est découpée en fonction des tags utilisés dans le fichier Yaml. Nous avons créé un fichier par tag et un controller global.

Par exemple pour ajouter un point d'entrée utilisant geoserver en WFS pour une couche spécifique, vous pouvez créer une nouvelle méthode en se basant sur la méthode [getVegetation](https://github.com/sigrennesmetropole/api-3D/blob/main/src/controllers/DataController.js#L37) et changer son paramètre typeName. Sinon vous pouvez faire en sorte que le controller appelle la couche service comme dans la méthode [getBuildings](https://github.com/sigrennesmetropole/api-3D/blob/main/src/controllers/DataController.js#L13)

La méthode handleRequest permet d'appeler la couche service avec les paramètres fournis dans la requête mais aussi en ajoutant des paramètres supplémentaires. La couche controller permet de faire la vérification technique des paramètres.

## 7.3. Modification de la couche service
La couche [service](https://github.com/sigrennesmetropole/api-3D/tree/main/src/services) est aussi découpée en fonction des tags. Il y a un service par tags et un service global. Nous avons aussi une classe utilitaire qui permet de faire de a validation de paramètres.

Une fois la méthode appelée par la couche controller, le traitement fonctionnel est effectué dans la couche service. La couche service fait la vérification fonctionnelle des paramètres et appelle un ou des clients ou d'autres services en cas de besoin.

## 7.4. Ajout d'un nouveau client
Le dossier [clients](https://github.com/sigrennesmetropole/api-3D/tree/main/src/clients) réunis toutes les classes permettant d'appeler des services externes. Vous pouvez les enrichir ou en ajouter de nouveaux en vous inspirant de ce qui est déjà fait dans ce dossier. Il faut exporter les méthodes créées pour pouvoir les appeler dans le couche service.

## 7.5. Modification du template de la page d'accueil
Le template de la page d'accueil est un template [EJS](https://ejs.co/), vous pouvez le modifier en facilement en vous basant sur la doc d'[EJS](https://ejs.co/) pour la partie dynamique et HTML pour la partie statique.

## 7.6. Ajout d'un point d'entrée autre que via swagger
Si vous souhaitez rajouter des points d'entrée autres que via swagger, il faut modifier la classe expressServer.js et ajouter une définition en se basant sur les autres exemples.