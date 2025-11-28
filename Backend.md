# Impact sur le projet
Pour le projet, les parties suivantes ont été crée du côté backend :
## [API](https://github.com/cp-23fam/peer_to_sync/wiki/API)
l'*API* est ce qui va gérer les données envoyés par l'utilisateur par l'intermédiaire de routes. Selon la requête réalisé le stockage sera mis a jour.
> Le stockage des données est géré par MongoDB
# Dépendances
- [API](https://github.com/cp-23fam/peer_to_sync_api) : Récepteur des données et stockage dans la BDD (MongoDB)
- [dio](https://pub.dev/packages/dio) : Requêtes http pour communiquer avec l'API
- [secure storage](https://pub.dev/packages/flutter_secure_storage) : Stockage des données sensibles
- [equatable](https://pub.dev/packages/equatable) : Tester simplement et rapidement une égalitée
# Données temps réelles
Pour permettre des données temps réelles en utilisant une API REST, la solution utilisée est de faire du *polling*. Simplement une boucle pour faire des requêtes et mettre a jour les données si il y a du changement.

L'utilisation du polling se fait directement avec *riverpod*, en utilisant le code suivant :

<p align=center>
    <img width=800 src="https://github.com/user-attachments/assets/bf184d4f-9c62-49a8-8287-c5d6cb0df52d" />
</p>