# Changement de la séquence

## Mise à jour de la base de données
Pour se rapprocher d'un environnement de production et anticiper les exigences du prochain module, mon script intègre déjà l'insertion en base de données des labels d'images. Une option permettant de télécharger le fichier SQL pour l'insertion est également disponible.

## Traitement individuel pour l'analyse d'image
Lors d'une demande d'analyse d'image depuis le client, l'image est d'abord enregistrée et publiée sur le bucket AWS. Ensuite, via la résolution d'une promesse (`finally`), l'analyse de l'image est lancée en utilisant l'URL de l'image dans le bucket AWS.

# Sous-modules

J'ai opté pour des sous-modules afin de diviser le projet en microservices, ce qui facilitera la dockerisation ultérieure. Chaque sous-module peut être installé et exécuté indépendamment du projet principal.