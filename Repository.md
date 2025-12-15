Les fichiers de repositories se trouvent au chemin d'accès suivant : `lib/src/features/<feature>/data`. Chacun étant spécifique à la *feature* qu'il complète.

# Modèles récurrents
Dans chaque *repository*, certains points sont similaire pour aider au développement de l'application.
1. La création de la classe peut dépendre de 2 paramètres pour intégrer facilement les tests unitaires. (dio + secureStorage)
2. Une variable `_mainRoute` définit la route vers l'API qui sera principalement utilisée par le repository.  
3. Toutes les méthodes écrivent dans la console les actions réalisées avec leur résultat.
4. Si un statut de retour n'est pas géré dans le code, une `UnimplementedError()` est lancée.

# Authentification
Certaines requêtes demandent à l'utilisateur d'être connecté pour pouvoir les exécuter. Les informations de l'utilisateur sont stockées en **local** dans un **token** qui est sauvegardé en utilisant la dépendance *FlutterSecureStorage*.

L'utilisateur n'est pas connecté si :
1. Son *token* est vide.
2. Le serveur ne connait pas le *token* fourni par l'utilisateur.

> Selon la requête exécutée, une `LoggedOutException()` peut être lancée.

# room_repository
Ce fichier va faire la communication entre l'API et l'application pour gérer les actions de l'utilisateur concernant les salles.

## Lecture
Les méthodes qui permettent de récupérer des informations sont les suivantes :
- `fetchRoomList()` : Récupère la liste entière des salles disponibles.
- `fetchRoom(RoomId)` : Récupère les informations d'une salle spécifique. (selon *RoomId*)

## Écriture
Les méthodes suivantes vont créer un changement dans les données disponibles :
- `createRoom(...)`* : Crée une nouvelle salle avec les informations données.  
Le mot de passe peut ne pas être référencé, ce qui donne un accès public à la nouvelle salle.
- `joinRoom(RoomId, {password})`* : Fait une demande pour rejoindre la salle donnée.  
Si la salle est remplie, une **NoSpaceLeftException()** est lancée.
- `quitRoom(RoomId)`* : Quitte la salle demandée.
- `kickUser(RoomId, UserId)`* : Demande de forcer un utilisateur à quitter la salle.
- `deleteRoom(RoomId)`* : Fait la demande de suppression d'une salle.

La fonction `quitRoom(...)` peut faire appel à la méthode `deleteRoom(...)` si une des deux conditions est vraie :
- La salle ne contient plus de joueurs.
- L'utilisateur qui quitte la salle est le créateur de celle-ci.

\* : Lance une **LoggedOutException()** si l'utilisateur n'est pas connecté.

# user_repository

Désigne les actions possibles pour l'utilisateur envers lui-même ou les autres.

## Lecture
- `fetchCurrentUser()` : Retourne les informations de l'utilisateur actuel de l'application.  
Si l'utilisateur n'est pas connecté, une valeur vide est retourné. (null)
- `fetchUser(UserId)` : Retourne les informations de l'utilisateur donné, selon son id.

## Écriture
- `logIn(email, password)` : Envoie une demande de connexion au serveur.  
Retourne une **EmailException()** si la réponse est invalide avec un message "Unknown email".  
Retourne une **PasswordException()** si la réponse est invalide avec un message "Wrong password".
- `logOut()` : Supprime le *token* du stockage local.
- `signUp(...)` : Demande de créer un nouvel utilisateur avec les informations données.
- `addFriend(email)`* : Envoie une demande d'ami à l'utilisateur donné.
- `removeFriend(UserId)`* : Supprime un ami de l'utilisateur actuel.
- `acceptUser(UserId)`* : Accepte la demande d'ami de l'utilisateur donné.
- `rejectUser(UserId)`* : Refuse la demande d'ami de l'utilisateur donné.

\* : Lance une **LoggedOutException()** si l'utilisateur n'est pas connecté.

# message_repository

> Pour éviter la confusion les salles synchronisées sont appelés "synchros" dans la partie suivante.

Le repository suivant répond aux [messages](https://github.com/cp-23fam/peer_to_sync/wiki/Messages), il va communiquer avec l'*API* pour mener à bien les salles synchronisées. 

Les types de données `O` et `S` désignes un type générique. Ce qui concrètement dans la synchro désigne : 
- `O` : Le type d'objet à stocker.
- `S` : Le type de statut à stocker.

## Méthodes autres

- `createSyncedRoom<O, S>(...)`* : Crée une nouvelle synchro.
- `fetchSyncedRoom<O, S>(SyncedRoomId)`* : Récupère les informations de la synchro (sans prévenir le serveur).
- `_checkToken()`* : Raccourci pour vérifier si l'utilisateur est connecté ou non.

## Messages

- `sendNotified(SyncedRoomId)`* : Informe le serveur que le client à pris connaissance les modifications.
- `startMe(SyncedRoomId)`* : Démarre la synchro.
- `sendThis<O>(SyncedRoomId, O)`* : Ajoute un objet dans la synchro.
- `editAt<O>(...)`* : Modifie l'objet à l'index précisé.
> L'action peut être refusée si la taille de la liste d'objet est différente chez le client et le serveur.
- `removeAt<O>(...)`* : Supprime un objet à l'index précisé.
> L'action peut être refusée si la taille de la liste d'objet est différente chez le client et le serveur.
- `newStatus<S>(SyncedRoomId, S)`* : Change le statut de la synchro avec celui envoyé.
- `notifyOthers(SyncedRoomId)`* : Envoie une demande à tous les clients de se mettre à jour.
- `overrideNow(SyncedRoomId)`* : Récupère l'état distant de la synchro et informe le serveur que le client est à jour.
- `getChanges(SyncedRoom)`* : Demande au serveur de donner les différences entre l'état envoyé et celui du serveur.  
Les données envoyées ne sont pas formatées.

\* : Lance une **LoggedOutException()** si l'utilisateur n'est pas connecté.