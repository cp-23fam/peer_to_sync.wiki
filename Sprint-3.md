# Sommaire
* [Figma](#figma)
* [ChatRoom](#ChatRoom) 
* [SyncClash](#SyncClash)
# <a name="figma"></a> Figma
Le design du troisième Sprint du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=100-221&p=f&t=hlyXN8ZAoV0R2iq1-0). La navigation du Figma n'est malheureusement pas fonctionnelle pour ce Sprint.
# <a name="ChatRoom"></a> ChatRoom
Prenons l'exemple d'un groupe d'amis qui souhaite pouvoir communiquer facilement et pouvoir utiliser notre application pour le faire sans avoir besoin de changer d'application.
## Implémentation d'une extension 
Notre application à pour but de pouvoir implémenter se que l'on veut dans les Rooms. Dans l'idée, si cette extension n'existe pas, notre groupe pourrais avec quelques notions de codage flutter, créer leur propre extension et pouvoir facilement l'implémenter dans notre application. Nous avons actuellement implémenter deux application de base à notre application principale :
```
enum RoomType {
  chatroom(icon: Icons.message_rounded),
  synclash(icon: Icons.gamepad);

  const RoomType({required this.icon});

  final IconData icon;
}

class SyncedType {
  static final widgets = <String, Type>{
    RoomType.chatroom.name: ChatRoomScreen,
    RoomType.synclash.name: GameScreen,
  };

  static Widget getSyncedWidget(RoomType type, SyncedRoomId id) {
    switch (type) {
      case RoomType.chatroom:
        return ChatRoomScreen(roomId: id);
      case RoomType.synclash:
        return const GameScreen();
    }
  }
```
## Champ Texte 
Sur la ChatRoom, ils pourront retrouver une application de Chat habituel avec un champ texte permettant d'écrire un message et de pouvoir l'envoyer. Le champ texte permet de revenir à la ligne si le texte écrit est trop long, le champ texte à également un nombre de lignes maximum se qui permet d'éviter à l'utilisateur de cacher toute la liste des messages de ses amis.
```
Expanded(
  child: TextFormField(
    controller: _controller,
    minLines: 1,
    maxLines: 5,
    style: TextStyle(color: colors.onSurface),
    decoration: InputDecoration(
      hintStyle: TextStyle(
        color: colors.onSurface.withAlpha(153),
      ),
      filled: true,
      fillColor: colors.secondary.withAlpha(51),
      contentPadding: const EdgeInsets.symmetric(
        vertical: 12,
        horizontal: 16,
      ),
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(20),
        borderSide: BorderSide.none,
      ),
    ),
  ),
),
```
## Bouton d'envoi
Le controller`_controller` est un simple controller qui permet de stocker le champ texte et de pouvoir l'envoyer lors de l'appuis sur le bouton d'envoi d'un message. Lors de l'envoi d'un message, le bouton appel la méthode d'envoi d'un message du repository et créer un nouveau message en fonction des information de l'expéditeur, du texte écrit et du moment où il a été envoyé grâce au package `intl`.
```
IconButton(
  icon: const Icon(Icons.send_rounded),
  color: Colors.white,
  iconSize: 26,
  onPressed: () async {
    final user = await getCurrrentUser(ref);
    ref
        .read(messageRepositoryProvider)
        .sendThis(
          widget.roomId,
          Mail(
            id: widget.roomId,
            message: _controller.text,
            userName: user.username,
            userId: user.uid,
            timestamp: DateFormat(
              'HH:mm',
            ).format(DateTime.now()),
          ),
        );
    setState(() {});
    _controller.text = '';
    WidgetsBinding.instance.addPostFrameCallback((_) {
      _scrollToBottom();
    });
  },
);
```
<p align='center'>
<img width="496" height="89" alt="Capture d’écran 2025-12-17 085935" src="https://github.com/user-attachments/assets/e9a80ce2-5fee-43a1-bd6c-592e72cb7dcb" />

## Carte et liste des Messages
Les messages des autres utilisateurs s'afficheront sur la page dans la liste des messages avec un composant `MessageCard`. Celui-ci représente les messages des autres utilisateurs avec leur Nom, leur PP, le message et l'heure de l'envoi.
```
MessageCard(
  message: sync.objects[index].message,
  isMe:
      currentUser.data!.uid ==
      sync.objects[index].userId,
  userName: sync.objects[index].userName,
  userId: sync.objects[index].userId,
  timestamp: sync.objects[index].timestamp,
  imageUrl: user.data?.imageUrl ?? '',
);
```
<p align='center'>
<img width="493" height="390" alt="Capture d’écran 2025-12-17 094507" src="https://github.com/user-attachments/assets/be690f38-860e-4cb3-b102-8cf428f557df" />


Le composant à également un paramètre permettant de renseigner si le message provient d'un autre utilisateur ou de nous. Ce paramètre permet d'afficher, si c'est nous qui avons envoyé le message, le message à droite de la liste et sans l'information du nom de l'utilisateur. Tout ce processus est uniquement géré par de multiples boucles `if` en programmation fonctionnel.
```
  decoration: BoxDecoration(
    color: isMe ? colors.primary : colors.secondary,
    borderRadius: BorderRadius.only(
      topLeft: const Radius.circular(16),
      topRight: const Radius.circular(16),
      bottomLeft: isMe
          ? const Radius.circular(16)
          : const Radius.circular(0),
      bottomRight: isMe
          ? const Radius.circular(0)
          : const Radius.circular(16),
```
<p align='center'>
<img width="230" height="135" alt="Capture d’écran 2025-12-17 094214" src="https://github.com/user-attachments/assets/22db23a1-e58a-45b6-a85a-45ffc9f385aa" />

<img width="260" height="135" alt="Capture d’écran 2025-12-17 094231" src="https://github.com/user-attachments/assets/d83cb4a5-b99a-4af8-816b-6128eca233d4" />

Les photos de profile sont les mêmes que celles de l'application principale, afin de ne pas perturber les utilisateur avec deux photos de profile pour une même application.

# <a name="SyncClash"></a> SyncClash
SyncClash est le nouveau nom du jeu qui avait été développé pour les portes ouvertes du Ceff Industrie. Le jeu ce base sur un système de tour en commun. Chaque joueur choisit une actions et définisse une cible à leur action, à la fin du tour, les actions de tous les joueur sont exécutées et afficher en même temps sur les application de tous les joueurs de la partie. Une phase d'affichage des actions est présente et après, le prochain tour commence dans le même principe que le précédent. Voici le [lien](https://github.com/cp-23fam/portes_ouvertes) du projet original pour plus d'inforamtions au sujet des règles.

Mise à part les deux pages ci-dessous, tout le reste du jeu à été repris à l'exacte identique à celui du jeu des portes ouvertes.
* MyGame
* GameScreen

## MyGame
Le `MyGame` à été recréé depuis zéro afin de faciliter la mise en place des messages de notre application principale. L'arborescence à été ajuster avec l'ajout de plusieurs fonctions permettant de mieux structurer le code et de plus facilement savoir quelle action est exécutée quand.

L'ajout d'une nouvelle fonctionnalité afin d'afficher l'actions que chaque utilisateur à fait à tous les autres joueurs au cours de la phase d'affichage des mouvement et actions. 
<p align='center'>
<img width="388" height="388" alt="Capture d’écran 2025-12-17 102011" src="https://github.com/user-attachments/assets/8651f094-3442-4e02-b6af-ca00fe882af5" />

<img width="388" height="388" alt="Capture d’écran 2025-12-17 102058" src="https://github.com/user-attachments/assets/b76eaefb-95d7-4dbb-909e-27ba1fd86466" />

<img width="388" height="388" alt="Capture d’écran 2025-12-17 102140" src="https://github.com/user-attachments/assets/3b78349d-3cf0-49a5-8a20-053d20970f0c" />


Chaque action est représenté par une icône qui sera afficher sur le joueur qui à exécuté l'action ou à l'endroit où il l'a exécutée.
<p align='center'>
<img width="220" height="220" alt="Capture d’écran 2025-12-17 102224" src="https://github.com/user-attachments/assets/1d991610-414d-4b9f-ae86-58e710d97717" />

<img width="220" height="220" alt="Capture d’écran 2025-12-17 102306" src="https://github.com/user-attachments/assets/b36157a4-ec64-4e11-b507-75fb2ca5aa7d" />

## GameScreen
La page `GameScreen` à également été modifier afin de de faciliter la mise en place des messages de notre application principale. L'arborescence à été ajuster avec l'ajout de plusieurs fonctions permettant de mieux structurer le code et de plus facilement savoir quelle action est exécutée quand.

Un redesign à également été fait afin de mieux représenter le jeu et de mieux s'intégrer dans le reste de l'application.

<p align='center'>
<img height="500" alt="Capture d’écran 2025-12-17 104812" src="https://github.com/user-attachments/assets/b8a7fd14-0c5b-4527-bc71-33373edbd4b0" />

# Conclusion
Toute cette documentation à été réalisé avec mon propre avis sur ce que doit être une documentation. J'attend avec impatience vos remarques et conseils afin d'améliorer ma réalisation de documentation.


