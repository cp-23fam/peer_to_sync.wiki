# Documentation
## Classes
Les classes métiers utilisés sont similaires à celles crées pour le projet PO. Les utilisateurs ne gardent que les infos nécéssaires. Les salles doivent pour correctement diriger l'utilisateur avoir un *type* et une *redirectionId*

La *redirectionId* est la destination vers laquelle rediriger l'utilisateur une fois que le créateur lance

```mermaid
classDiagram
    Room -- User
    Room -- RoomStatus
    Room -- RoomType

    class User {
        UserId user
        String username
        String? imageUrl

        Map toMap()
        User fromMap(Map map)
    }

    class Room {
        RoomId id
        String name
        UserId hostId
        List~UserId~ users
        RoomStatus status
        int maxPlayers
        RoomType type
        String? redirectionId

        Map toMap()
        Room fromMap(Map map)
    }

    class RoomStatus {
        <<enum>>
        creating
        waiting
        playing
    }

    class RoomType {
        <<enum>>
        game
        collab
    }
```
## Frontend
### Figma
Le design du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=0-1&t=l77K94N9Ot2k3NOb-1). La palette de couleur a été réalisée durant la création du Figma et la navigation du Figma est également fonctionnelle.
## Backend
### API
Une API pour le projet a été crée et peut être trouvée [ici](https://github.com/cp-23fam/peer_to_sync_api). Elle est reliée à un MongoDB et utilise Express comme technologie principale. La liste des différentes routes peut être trouvée en allant sur le `/doc` de l'API. Le tout est généré automatiquement avec Swagger (packages `swagger-autogen` + `swagger-ui-express`)
