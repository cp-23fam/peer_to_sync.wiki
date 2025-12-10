# Concept
Le but est de pouvoir faire communiquer des clients et les synchroniser de manière décentralisée.

# Différents messages
Pour avoir un usage le plus générique possible, les messages suivants sont disponibles aux clients :
- `startMe` : Commencer
- `sendThis` : Envoyer un objet
- `editAt` : Remplacer l'objet à l'index précisé
- `removeAt` : Supprimer l'objet à l'index précisé
- `newStatus` : Change le status avec celui fourni
- `notifyOthers` : Notifier les clients
- `overrideNow` : Remplacer l'état local avec l'état actuel distant
- `getChanges` : Obtiens la liste des différences entre l'état local et distant

# De la salle à la synchro

Un des grands challenges de l'application était de rendre les salles synchronisés les plus génériques possible pour permettre d'ajouter n'importe quoi par dessus.

## Stockage de la synchro
Pour stocker le tout efficacement et parce qu'il n'est pas passible de stocker un widget entier dans la base de données, seulement le type de synchro est 
stocké. Le problème vient du fait que les données de la synchro sont génériques et 2 types de synchro différents n'auront pas les mêmes champs.

Pour résoudre cela, une alternative à été trouvée. Le tout n'est pas automatique mais simplifiée au plus pour l'utilisateur qui veut ajouter un type de synchro.

1. Les méthodes `fromMap()` et `toMap()` de SyncedRoom font appel à une classe supplémentaire pour transformer les données (RoomType + JsonStorable)
2. RoomType permet de trouver le widget depuis le nom du type et inversement
3. JsonStorable permet de rendre le stockage de données inconnues général

- La classe SyncedRoom contient un widget qui va pouvoir rediriger l'utilisateur une fois dans la synchro.
- Un widget ne peut pas être stocké dans la BDD
- `room_type.dart` pour trouver le bon widget depuis le type et inversement
- JsonStorable

1. Dans le fichier `room_type.dart` les différents types de synchros doivent être précisés.  
    - Dans l'`enum` le nom du type de synchro  
    - Dans la variable `widgets` le **type** de widget a retourner
    - Dans la méthode suivante, l'initialisation du widget de la synchro
2. 