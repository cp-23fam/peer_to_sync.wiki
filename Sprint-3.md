# Sommaire
* [Figma](#figma)
* [ChatRoom](#ChatRoom)
# <a name="figma"></a> Figma
Le design du troisième Sprint du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=100-221&p=f&t=hlyXN8ZAoV0R2iq1-0). La navigation du Figma n'est malheureusement pas fonctionnelle pour ce Sprint.
# <a name="ChatRoom"></a> ChatRoom
Prenons l'exemple d'un groupe d'amis qui souhaite pouvoir communiquer facilement et pouvoir utiliser notre application pour le faire sans avoir besoin de changer d'application.
Notre application à pour but de pouvoir implémenter se que l'on veut dans les Rooms. Dans l'idée, si cette extension n'existe pas, notre groupe pourrais avec quelques notions de codage flutter, créer leur propre extension et pouvoir facilement l'implémenter dans notre application.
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
<p>
<img width="496" height="89" alt="Capture d’écran 2025-12-17 085935" src="https://github.com/user-attachments/assets/e9a80ce2-5fee-43a1-bd6c-592e72cb7dcb" />



