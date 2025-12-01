Les fichiers de repositories se trouvent au chemin d'accès suivant : `lib/src/features//data`. Chacun étant spécifique à la *feature* qu'il complète.

# Modèles récurrents
Dans chaque *repository*, certains points sont similaire pour aider au développement de l'application
1. La création de la classe peut dépendre de 2 paramètres pour intégrer facilement les tests unitaires. (dio + secureStorage)
2. Une variable `_mainRoute` définit la route vers l'API qui sera principalement utilisée par le repository.  
Cela d'écrire moins et, aussi, si un changement doit être fait au niveau de la route, il est fait à un seul endroit puis appliqué partout.
3. Toutes les fonctions écrivent dans la console les actions réalisées avec leur résultat.
4. Si un statut de retour n'est pas géré dans le code, une `UnimplementedError()` est lancée.

# Authentification
Certaines requêtes demandent à l'utilisateur d'être connecté pour pouvoir les exécuter. Les informations de l'utilisateur sont stockées en **local** dans un **token** qui est sauvegardé en utilisant la dépendance *FlutterSecureStorage*.

L'utilisateur n'est pas connecté si :
1. Son *token* est vide
2. Le serveur ne connait pas le *token* fourni par l'utilisateur.

# room_repository
Ce fichier va faire la communication entre l'API et l'application pour gérer les actions de l'utilisateur concernant les salles.
Les requêtes vers l'API sont désignées comme Future, car la réponse n'est pas instantanée. Le *provider* nécessaire pour ses requêtes sera un *FutureProvider*.

## Lecture
Les méthodes qui permettent de récupérer des informations sont les suivantes :
- `fetchRoomList()` : récupère la liste entière des salles disponibles.
- `fetchRoom(RoomId)` : Récupère les informations d'une salle spécifique. (selon *RoomId*)

## Écriture
Les méthodes suivantes vont créer un changement dans les données disponibles :
- `createRoom(...)`* : Crée une nouvelle salle selon les informations données.  
Le mot de passe peut ne pas être référencé, ce qui donne un accès public à la nouvelle salle.
- `joinRoom(RoomId, {password})`* : Fait une demande pour rejoindre la salle donnée.  
Si la salle est remplie, une **NoSpaceLeftException()** est lancée
- `quitRoom(RoomId)`* : Quitte la salle demandée.
- `kickUser(RoomId, UserId)`* : Demande de forcer un utilisateur à quitter la salle.
- `deleteRoom(RoomId)`* : Fait la demande de suppression d'une salle

La fonction `quitRoom(...)` peut faire appel à la méthode `deleteRoom(...)` si une des deux conditions est vraie :
- La salle ne contient plus de joueurs.
- L'utilisateur qui quitte la salle est le créateur de celle-ci.

\* : Lance une **LoggedOutException()** si l'utilisateur n'est pas connecté.

# user_repository

Désigne les actions possibles pour l'utilisateur envers lui-même ou les autres.

## Lecture
- `fetchCurrentUser()` : Retourne les informations de l'utilisateur actuel de l'application.  
Si l'utilisateur n'est pas connecté, `null` (une valeur vide) est retourné.
- `fetchUser(UserId)` : Retourne les informations de l'utilisateur donné, selon son id.

## Écriture
- `logIn(email, password)` : Envoie une demande de connexion au serveur.  
Retourne une **EmailException()** si la réponse est invalide avec un message "Unknown email"  
Retourne une **PasswordException()** si la réponse est invalide avec un message "Wrong password"
- `logOut()` : Supprime le *token* du stockage local.
- `signUp(...)` : Demande de créer un nouvel utilisateur avec les informations données
- `addFriend(email)`* : Envoi une demande d'ami à l'utilisateur donnée (par mail)
- `removeFriend(UserId)`* : Supprime un ami de l'utilisateur actuel.
- `acceptUser(UserId)`* : Accepte la demande d'ami de l'utilisateur donné.
- `rejectUser(UserId)`* : Refuse la demande d'ami de l'utilisateur donné.

\* : Lance une **LoggedOutException()** si l'utilisateur n'est pas connecté.