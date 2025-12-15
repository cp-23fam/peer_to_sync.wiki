Pour gérer les requêtes de l'utilisateur, l'API a été créée en *Javascript* avec l'aide de dépendances externes, les plus importantes étants :
- Express : Permet de définir simplement les différentes routes de l'application
- Body-parser : Vérifie simplement et valide les données reçues.
- Mongoose : Communique avec la base de données.
- Swagger-autogen : Crée automatiquement le fichier pour afficher la documentation *Swagger*.

# Swagger
Swagger est un outil de documentation prévu spécialement pour les APIs. Il permet aussi de tester directement les routes mises en place, ce qui est un gain de temps lors du développement.

Pour accéder au swagger de l'API, la route `/doc` est disponible.

> Toutes les images pour représenter les routes de l'API sont des captures d'écran de la page swagger.
# Routes
Les routes disponibles sur l'API sont divisées en plusieurs parties. Le tout est divisé selon le domaine auquel la partie est la plus appropriée.

## Middleware
Pour les requêtes API, des vérifications supplémentaires sont nécessaires pour empêcher un accès général à toutes les routes. Pour résoudre ce problème, 2 vérifications sont disponibles pour les routes :
- L'utilisateur est authentifié. (logged)
- L'utilisateur est le créateur de la salle. (isHost)
- L'utilisateur est dans la salle. (isInRoom)
- L'utilisateur est dans la salle synchronisée. (isInSynced)

> Toutes les routes sur swagger avec un cadenas à droite, demandent d'être authentifié pour les utiliser

## Modèles
Pour travailler plus facilement, Mongoose propose de créer des modèles de données. Les modèles créés pour l'API sont disponibles [ici](https://github.com/cp-23fam/peer_to_sync/wiki/Classes#api).

## Rooms
<p align=center>
    <img width=1000 alt="image" src="https://github.com/user-attachments/assets/2a19b9a1-8c8c-46f4-835b-ee6c0eab96ce" />
</p>

### GET
Les différentes routes en bleu nommées *GET* permettent de récupérer une information.

- `/` : Situé à la racine, il permet de récupérer la liste complète des salles disponibles.
- `/{id}` : Permet d'obtenir une salle en particulier selon son identifiant

### POST
Les routes en vert (*POST*) désignent une action qui va demander au serveur un changement. 
- `/` : Crée une nouvelle salle.  
La requête doit être accompagnée des informations pour la salle qui va être créée.
- `/{id}/join` : Permet à l'utilisateur de rejoindre la salle donnée
- `/{id}/quit` : Permet de quitter la salle donnée  
- `/{id}/kick/{uid}` : Le créateur de la salle peut enlever des joueurs en précisant leur identifiant. (*uid*)

### PUT
La méthode *PUT* permet de mettre à jour une salle en changeant totalement les données.

- `/{id}` : Remplace les informations de la salle avec les données transmises.

### DELETE
- `/{id}` : Supprime la salle donnée.

## Users

<p align=center>
    <img width=1000 alt="image" src="https://github.com/user-attachments/assets/5ea0029d-4e9a-4ce0-bcf4-dbd6757f6363" />
</p>

### GET
Pour les routes des utilisateurs les méthodes *GET* sont en 2 parties différents :

#### Demande d'information
- `/` : Récupère une liste d'utilisateurs.
- `/self` : Récupère les informations de l'utilisateur actuel.
- `/{id}` : Récupère les informations d'un utilisateur précis. (selon son identifiant)
- `/email/{email}` : Récupère les informations d'un utilisateur depuis son adresse mail.

#### Formatage des données
> Les données ne sont pas toujours stockées dans un format directement lisible par l'utilisateur. Par exemple : les amis d'un utilisateur sont stockés par leur identifiant ce qui ne permet pas d'avoir leurs informations.

- `/friends/list` : Récupère tous les amis de l'utilisateur et retourne les informations importantes. (nom d'utilisateur, photo de profil, identifiant)
- `/pending/list` : Récupère toutes les informations des demandes en cours de l'utilisateur.

> Les routes de formatages retournent l'identifiant de l'utilisateur pour simplifier les actions qu'il peut faire sur ses amis.

### POST
- `/login` : Permet de se connecter avec un email et un mot de passe  
Peut retourner une erreur si l'adresse mail n'existe pas ou que le mot de passe est incorrect
- `/signup` : Crée un nouvel utilisateur avec les informations nécessaires. (adresse mail, nom d'utilisateur, mot de passe)

> La gestion des amis demandent un identifiant d'utilisateur sauf la route `/friends/add`. Ce choix a été fait car, une demande se fait depuis une adresse
mail. Cela simplifie le travail à faire côté client.

- `/friends/add` : Envoi une demande d'ami, demande un champ *email* dans le corps de la requête.
- `/friends/{id}/remove` : Supprime un ami existant.
- `/friends/{id}/accept` : Accepte une demande d'ami.
- `/friends/{id}/reject` : Refuse une demande d'ami.

## Salles synchronisées

<p align=center>
    <img width=1000 alt="image" src="https://github.com/user-attachments/assets/9be03d19-442a-4c78-87b1-37536fb8874a" />
</p>

> Pour éviter la confusion les salles synchronisées sont appelées "synchros" dans la partie suivante.

### GET
- `/` : Permet d'obtenir les synchros de l'utilisateur actuel.
- `/{id}` : Permet d'obtenir l'état actuel de la salle. (selon son identifiant)

### POST
- `/` : Crée une nouvelle salle synchronisée.

#### Actions dans une salle
- `/{id}/notify` : Ajoute tous les utilisateurs dans la liste des utilisateur à mettre à jour.
- `/{id}/add` : Ajoute un objet dans la syncro.
- `/{id}/edit`* : Modifie l'objet à l'index précisé.
- `/{id}/remove/{index}`* : Enlève un objet de la syncho à l'index précisé.  
- `/{id}/status` : Change le statut du serveur.

\* : Demande aussi la longueur des objets stockés au cas où l'état du serveur changerait durant la demande. Si la longueur n'est pas la bonne, la demande est refusée.

### PATCH
- `/{id}/renew` : Définit l'expiration de la salle à 30 jours dans le futur.
- `/{id}/start` : Change le statut de la synchro pour indiquer qu'elle a démarré. Demande à tous les utilisateurs de s'actualiser.
- `/{id}/notified` : Dit au serveur que l'utilisateur actuel est notifié.

### PUT
- `{id}/changes` : Demande au serveur uniquement les champs qui sont différents entre l'état local et distant.

### DELETE
- `/clean` : Supprime toutes les salles expirées.

# Statut
Les statuts de retour respectent au plus les usages prévus et documentés sur la page [Wikipedia](https://fr.wikipedia.org/wiki/Liste_des_codes_HTTP).

## Erreur
Si une action ne s'exécute pas correctement, une valeur en *JSON* avec un simple champ *message* est retourné avec le message d'erreur prévu.

# Authentification
L'authentification pour l'API est stockée du côté client en utilisant des tokens (*JWT*).

Lors de la création d'un nouvel utilisateur, un *token* est généré et est envoyé au client. Le *token*  est crypté en utilisant une méthode de cryptographie asymétrique, ce qui permet au serveur de stocker la clé secrète. Le serveur peut ainsi stocker uniquement la clé secrète pour vérifier si l'utilisateur est le bon.