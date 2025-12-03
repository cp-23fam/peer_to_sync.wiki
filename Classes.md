Les classes métiers utilisés sont similaires à celles crées pour le projet PO. Les utilisateurs ne gardent que les infos nécéssaires. Les salles doivent pour correctement diriger l'utilisateur avoir un *type* et une *redirectionId*

La *redirectionId* est la destination vers laquelle rediriger l'utilisateur une fois que le créateur lance

```mermaid
classDiagram
    Room -- User
    Room -- RoomStatus
    Room -- RoomType
    Room -- RoomVisibility
    Room -- SyncedRoom~T, U~
    SyncedRoom~T, U~ -- User

    class User {
        UserId user
        String username
        String email
        List~UserId~ friends
        List~UserId~ pending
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
        RoomVisibility visibility
        String? password
        SyncedRoomId? syncedRoomId

        Map toMap()
        Room fromMap(Map map)
    }

    class SyncedRoom~T, U~ {
        SyncedRoomId id
        bool started
        List~UserId~ users
        List~T~ objects
        U status
        List~UserId~ userNotifyList

        Map toMap()
        SyncedRoom fromMap(Map map)
    }

    class RoomStatus {
        <<enum>>
        waiting
        playing
    }

    class RoomType {
        <<enum>>
        game
        collab
    }

    class RoomVisibility{
        <<enum>>
        public
        friends
        private
    }
```