# Impact sur le projet
Pour le projet, les parties suivantes ont été crée du côté backend :

## [API](https://github.com/cp-23fam/peer_to_sync/wiki/API)
l'*API* est ce qui va gérer les données envoyés par l'utilisateur par l'intermédiaire de routes. Selon la requête réalisé le stockage sera mis a jour.
> Le stockage des données est géré par MongoDB

## [Repositories](https://github.com/cp-23fam/peer_to_sync/wiki/Repository)
Les *repositories* sont intégrés à l'application et permette de communiquer avec une source externe (l'API en étant une). Un repository est crée par route principale dans l'API.

C'est eux qui vont faire le premier traitement de données dans l'application et lever une erreur si besoin.

### Erreurs
Les erreur relevés dans l'application, font planter le tout si ils ne sont pas traités. Pour pouvoir traiter correctement le tout et, savoir de quel type d'erreur il s’agit, plusieurs type d'erreurs personnalisés ont été faites pour ce projet :
- `LoggedOutException` : Si une action demande d'être connecté mais que l'utilisateur ne l'est pas.
- `EmailException` : Si l'adresse mail de la connexion n'existe pas dans la base de donnée
- `PasswordException` : Si le mot de passe de la connexion est invalide
- `NoSpaceLeftException` : Si la salle que l'utilisateur demande de rejoindre est déjà complète

## Messages
WIP