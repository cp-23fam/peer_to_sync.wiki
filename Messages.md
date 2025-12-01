# Concept
Le but est de pouvoir faire communiquer des clients et les synchroniser de manière décentralisée.

# Différents messages
Pour avoir un usage le plus générique possible, les messages suivants sont disponibles aux clients :
- `startMe` : Commencer
- `sendThis` : Envoyer un objet
- `newStatus` : Change le status avec celui fourni
- `notifyOthers` : Notifier les clients
- `overrideNow` : Remplacer l'état local avec l'état actuel distant
- `getChanges` : Obtiens la liste des différences entre l'état local et distant