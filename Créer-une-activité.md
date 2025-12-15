# Messages disponibles
- `startMe` : Informe les utilisateur que l’activité à démarré
- `sendThis` : Envoie un objet au serveur
- `editAt` : Remplacer l'objet à l'index précisé
- `removeAt` : Supprimer l'objet à l'index précisé
- `newStatus` : Met à jour le status
- `notifyOthers` : Notifier les clients
- `overrideNow`* : Remplacer l'état local avec l'état actuel distant
- `getChanges` : Obtiens la liste des différences entre l'état local et distant

\* : Préviens le serveur que l'utilisateur est mis à jour

# Ce qu'il faut ajouter

Pour ajouter une nouvelle activité, les étapes à suivre sont les suivantes :  

> Pour intégrer les messages il faut reprendre sur la base du projet déjà crée.

1. Ajouter une nouvelle library dart dans le dossier packages.
2. Ajouter uniquement la dépendance du package *messages*
3. Ajouter le nom de votre activité dans l'enum RoomType (`packages/messages/lib/src/domain/room_type.dart`)
4. Ajouter le type de widget dans la variable `widgets` de `SyncedType` (se situe dans le même fichier)
5. Ajouter la construction du widget dans la méthode `getSyncedWidget()`
6. Ajouter Les méthodes `toMap` de toutes vos classes qui vont être sauvegardés sur le serveur dans `packages/messages/lib/src/domain/json_storable.dart`

# Contraintes
- Les informations des utilisateurs doivent être accédés depuis les méthodes `getCurrentUser()`* et `getUser()`*.  
Les informations ne représentent que l'`id` de l'utilisateur son nom d'affichage et sa photo de profil.

\* : Les méthodes sont asynchrones