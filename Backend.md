# Impact sur le projet
Pour le projet, les parties suivantes ont été créées du côté backend :

## [API](https://github.com/cp-23fam/peer_to_sync/wiki/API)
l'*API* est ce qui va gérer les données envoyées par l'utilisateur par l'intermédiaire de routes. Selon la requête réalisée, le stockage sera mis à jour.
> Le stockage des données est géré par MongoDB

## [Repositories](https://github.com/cp-23fam/peer_to_sync/wiki/Repository)
Les *repositories* sont intégrés à l'application et permette de communiquer avec une source externe (l'API en étant une). Un repository est crée par route principale dans l'API.

Ce sont eux qui vont faire le premier traitement de données dans l'application et lever une erreur si besoin.

### Erreurs
Les erreurs relevées dans l'application, font planter le tout s'ils ne sont pas traités. Pour pouvoir traiter correctement le tout et savoir de quel type d'erreur, il s’agit, plusieurs types d'erreurs personnalisés ont été faits pour ce projet :
- `LoggedOutException` : Si une action demande d'être connectée, mais que l'utilisateur ne l'est pas.
- `EmailException` : Si l'adresse mail de la connexion n'existe pas dans la base de données
- `PasswordException` : Si le mot de passe de la connexion est invalide
- `NoSpaceLeftException` : Si la salle que l'utilisateur demande de rejoindre est déjà complète

## [Messages](https://github.com/cp-23fam/peer_to_sync/wiki/Messages)
Les *messages* sont ce qui permet d'avoir un même résultat pour tous les utilisateurs. C'est une partie un peu plus externe du projet qui permet à n'importe quel utilisateur s'il connaît la programmation de développer ce qu'il veut et en avoir une version multijoueur et synchronisée.

Pour créer un de ces outil, un [manuel d'utilisation](https://github.com/cp-23fam/peer_to_sync/wiki/Cr%C3%A9er-une-activit%C3%A9) est disponible.

> Les informations disponibles dans les salles synchronisés sont totalement indépendantes des salles classiques. Ce qui permettrait en théorie de supprimer la salle crée une fois l'activité démarrée.