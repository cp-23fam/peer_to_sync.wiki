Les classes métiers utilisés sont similaires à celles crées pour le projet PO. Les utilisateurs ne gardent que les infos nécéssaires. Les salles doivent pour correctement diriger l'utilisateur avoir un *type* et une *redirectionId*

La *redirectionId* est la destination vers laquelle rediriger l'utilisateur une fois que le créateur lance

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
    Room -- User
    Room -- RoomStatus
    Room -- RoomType
    Room -- RoomVisibility
    Room -- SyncedRoom~T, U~
    SyncedRoom~T, U~ -- User
    SyncedRoom -- UserInfos
    Room .. SyncedType
    SyncedType .. SyncedRoom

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

    class SyncedRoom~O, S~ {
        SyncedRoomId id
        bool started
        String name
        List~UserId~ users
        List~O~ objects
        S status
        List~UserId~ userNotifyList
        int expirationTimestamp
        Widget widget

        Map toMap()
        SyncedRoom fromMap(Map map)
    }

    class UserInfos {
        String uid
        String username
        String imageUrl
    }

    class SyncedType {
        static widgets

        static Widget getSyncedWidget(RoomType type, SyncedRoomId id)
        static RoomType getTypeFromWidget(Widget widget)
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