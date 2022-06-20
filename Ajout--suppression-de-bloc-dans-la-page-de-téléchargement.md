Le mécanisme d'affichage de bloc se repose sur une variable d'environnement "FILES_IDS" présente dans le fichier "docker-compose.yml". Cette variable contient la liste des ID des métadonnées à aller récupérer séparés par une ",". Pour ajouter ou supprimer un bloc, il faut modifier cette variable d'environnement.
Ensuite pour que le fichier soit disponible en téléchargement, il faut ajouter le fichier dans "/data/files/" et ajouter une variable d'environnement ayant pour nom l'ID de la métadonnée et pour valeur le nom du fichier avec son extension.

ex: 0d75bd55-be52-4493-9bd7-f623c49f6531: 3d_rennesmetropole_batis_cityjson.zip

Un redémarrage du conteneur est nécessaire pour être pris en compte.