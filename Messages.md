# Concept
Le but est de pouvoir faire communiquer des clients et les synchroniser de manière décentralisée. Pour chaque connexion synchronisée, une classe SyncedRoom est disponible avec plusieurs informations pour à chaque client.

> Pour éviter la confusion, les salles synchronisées sont appelées "synchros" dans la partie suivante.

# Différents messages
Pour avoir un usage le plus générique possible, les messages suivants sont disponibles aux clients :
- `startMe` : Démarre l’activité.
- `sendThis` : Envoie un objet.
- `editAt` : Remplace l'objet à l'index précisé.
- `removeAt` : Supprime l'objet à l'index précisé.
- `newStatus` : Change le statut avec celui fourni.
- `notifyOthers` : Demande à tous les clients de s'actualiser.
- `overrideNow` : Remplace l'état local avec l'état actuel distant.
- `getChanges` : Obtiens la liste des différences entre l'état local et distant.

# De la salle à la synchro
Un des grands challenges de l'application était de rendre les salles synchronisées les plus génériques possible pour permettre d'ajouter des activités de tout type.

## Stockage de la synchro
Pour stocker le tout efficacement et parce qu'il n'est pas passible de stocker un widget entier dans la base de données, seulement le type de synchro est 
stocké. Le problème vient du fait que les données de la synchro (objets + statut) sont génériques. Deux types de synchro différents n'auront pas les mêmes champs.

Pour résoudre cela, une alternative a été trouvée. Le tout n'est pas automatique mais simplifié au plus pour l'utilisateur qui veut ajouter un nouveau type de synchro.

1. Les méthodes `fromMap()` et `toMap()` de SyncedRoom, qui sont utilisés pour formater les données pour la BDD, font appel à une classe supplémentaire pour transformer les données (JsonStorable)
2. JsonStorable sert d’aiguillage pour savoir où le code doit se diriger afin de formater les données.
> C'est ici que l'utilisateur doit donner ses méthodes pour formater vers / depuis la BDD
3. La dernière chose à formater est le widget que la synchro va afficher. RoomType, la classe où tous les types de synchro sont disponibles, va pouvoir transformer le widget avec simplement le nom du type de synchro. (À l'aide des informations en plus de l'utilisateur.)

### JsonStorable
La démarche que *JsonStorable* va suivre pour aiguiller correctement le code est la suivante : 
> La démarche est la même pour l'encodage ou le décodage. 

1. Une variable que l'utilisateur **doit** modifier est disponible contenant : 
    - La classe de l'utilisateur.
    - La méthode a utiliser pour formater celle-ci.
2. La méthode de formatage demande un type générique de travail.
3. La méthode recherche dans la variable disponible si le type demandé est connu.
4. Un erreur est levée si le type est inconnu.
5. Si le type est connu, la méthode redirige vers cette référencé par l'utilisateur pour formater.

## Création de la synchro
Une fois qu'une salle démarre, elle peut créer une synchro qui pourra être stockée avec la démarche montrée précédemment.