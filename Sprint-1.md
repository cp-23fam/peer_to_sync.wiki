# Sommaire
* [Figma](#figma)
* [Thème](#theme)
* [Room](#room)
* [Navigation](#navigation)
* [User](#user)
* [Nouvel UI](#nouvelUi)
# <a name="figma"></a> Figma
Le design du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=0-1&t=l77K94N9Ot2k3NOb-1). La palette de couleur a été réalisée durant la création du Figma et la navigation du Figma est également fonctionnelle.
# <a name="theme"></a> Thème
Voici la palette de couleurs choisie pour l'application, vous pouvez également la retrouver [ici](https://coolors.co/303030-2a2a2a-242424-222222-1a1a1a). Elle est défini comme un thème sombre et également comme thème de base pour l'application.
[Ici](https://fonts.google.com/specimen/Kanit) se trouve le lien vers la font que j'ai utilisé dans tout le projet.
<p align='center'>
<img height="320" alt="Capture d’écran 2025-11-19 153913" src="https://github.com/user-attachments/assets/4ae5dd88-6e6f-4b55-9cc4-2d252a80666d" />
</p>

# <a name="room"></a> Room
Ici, vous trouverez toutes les pages concernant les Rooms.
## RoomListScreen
Cette page représente la page d'accueil de l'application, elle contient une barre de recherche afin de pouvoir retrouver les Rooms en les recherchant par leur nom.
Après, vous retrouverez une _ListView_ permettant d'afficher toutes les Rooms grâce à des _RoomCard_ présentes dans un autre fichier. Les _RoomCard_ permettent d'afficher les détails d'une Room. Dans un première aperçu, la _RoomCard_ affiche une version simplifier, en cliquant sur le bouton de flèche sur la _RoomCard_, celle-ci s'étend pour afficher des informations plus détaillés. Pour réussir cette manipulation, créer une condition qui regarde si la variable locale __showData_ est bien **true**, si c'est le cas, elle affiche simplement le reste des informations. Dans le cas contraire elle se contente d'afficher uniquement les information de base de la card.
### Animation
Afin de rendre la Card de l'utilisateur plus interactive, j'y ai ajouté une animation simple permettant de faire tourné la flèche d'indication de 90°. En début de fichier, vous retrouverez deux variables et leurs initialisation : 
```
  late Animation _arrowAnimation;
  late AnimationController _arrowAnimationController;

  @override
  void initState() {
    super.initState();
    _arrowAnimationController = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 150),
    );
    _arrowAnimation = Tween(
      begin: 0.0,
      end: pi / 2,
    ).animate(_arrowAnimationController);
  }
```
Ici, le _Tween_ permet de faire exécuté une rotation de 90° dans le sens des éguilles de la montre. 
Elles sont réutilisée plus tard dans la code, sur le bouton de la flèche afin de premièrement les exécuter et ensuite effectuer l'animation directement sur l'icone du bouton pressé.
```
                   IconButton(
                     onPressed: () {
                       setState(() => _showData = !_showData);
                       _arrowAnimationController.toggle();
                     },
                     icon: AnimatedBuilder(
                       animation: _arrowAnimationController,
                       builder: (context, child) => Transform.rotate(
                         angle: _arrowAnimation.value,
                         child: Icon(
                           Icons.arrow_forward_ios,
                           color: AppColors.whiteColor,
                         ),
                       ),
                     ),
                   ),
```
https://github.com/user-attachments/assets/031ac034-bfff-479b-9ca9-7dcbeb39fbf5
## RoomDetailScreen
Cette page montre les Users connecté à la Room. Le Host à une page différente des autres Users. Il peut virer des Users ou même lancer la Room quant il le veut.
## RoomCreationScreen
Cette page est un formulaire pour créer une nouvelle Room et en devenir le Host. 
# <a name="navigation"></a> Navigation
Ici, vous trouverez toutes les pages concernant la Navigation. Vous trouverez [ici](https://github.com/Rapid-Technology/custom_bottom_nav_flutter) le lien du projet qui ma servi d'exemple pour cette page de navigation.
## NavBarSceen
Cette page est la page permettant d'afficher la barre de navigation et les pages en fonctions de du choix fait sur la barre de navigation.
### NavBar
La barre de navigation est sur un autre fichier, elle permet simplement d'afficher dans une variable _pageIndex_ le numero de la page désiré par l'utilisateur et en fonction de ce numéro la page _NavBarSceen_ se charge d'afficher la page en question avec une condition. 
### FloatingActionButton
Le _FloatingActionButton_ utilise les paramètre du _Scaffold_ afin de s'afficher correctement. Le reste est simplement un _FloatingActionButton_ désigné avec Flutter de base. Voici les paramètre du _Scaffold_ utilisée par le _FloatingActionButton_ :
```
      floatingActionButtonLocation: FloatingActionButtonLocation.centerDocked,
      floatingActionButton: Container(
        margin: const EdgeInsets.only(top: 10),
        height: 64,
        width: 64,
        child: FloatingActionButton(
          backgroundColor: AppColors.greenColor,
          elevation: 0,
          onPressed: () {},
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(25),
          ),
          child: Icon(Icons.add, color: AppColors.whiteColor, size: 60),
        ),
      ),
```
https://github.com/user-attachments/assets/034605e2-ba34-4cf3-8168-dccfb993bb6e.mp3)](https://github.com/user-attachments/assets/034605e2-ba34-4cf3-8168-dccfb993bb6e
# <a name="user"></a> User
Ici, vous trouverez toutes les pages concernant les Users. 
## UserSettingsScreen
Cette page est une page de gestion du User une fois qu'il est connecté. Un formulaire avec les champs suivant y est présent et permet à l'utilisateur de modifier les paramètres de son compte.
* Nom d'utilisateur
* Adresse mail
* Mot de passe
## UserCreationScreen
Cette page est un formulaire pour créer un nouvel User et y être directement connecté. 
## UserLoginScreen
Cette page est un formulaire pour ce connecter à un User grâce à :
* un nom d'utilisateur ou une adresse mail
* un mot de passe
# <a name="nouvelUi"></a> Nouvel UI
Après plusieurs test visuels, le Figma à été amélioré avec un deuxième état. Voici toutes les choses qui on changées sur l'application :
* L'ajout d'une TopBar avec le titre de la page et elle reste en haut de la page
* La NavBar à été remplacer par une barre d'action
* La Police à été modifier pour une Police plus classique : lato
* Le déplacement des pages se fait uniquement avec GoRouter
* L'icon du User connecté est afficher en haut à droite de la page RoomsList et permet d'aller sur la page UserSettings
* La traduction de toute l'application uniquement en français
* Les bords de tout les Containers et Bouttons ne sont plus rond
* La recherche des Rooms
* Message d'erreur en cas de non connexion
* Ajout d'un code couleur pour le status de la Room
* Modification du DropDow du formulaire de création d'une Room
## TopBar et  icon User
La TopBar affiche le titre de la page et dans la page RoomsList, l'icon du User connecté est afficher à droite de la barre et permet d'aller sur la page UserSettings
<p align='center'>
<img width="493" height="157" alt="Capture d’écran 2025-11-24 161424" src="https://github.com/user-attachments/assets/326eb4ea-0aaa-4ba2-8c99-d0613c4f5870"/>
</p>

## Containers et Bouttons arrondis
Tout les Containers et Bouttons on été arrondis et rapetisser afin de faire un effet plus classique et moins gamique. Les RoomCard on également été modifier avec la suppression du mode de dépliage de ceux-ci et l'affichage constant des information sur la Room qu'ils contiennent. La Police à également été modifier pour une Police plus classique afin de faire moins gamique. La traduction de toute l'application à été faite en uniquement en français.
<p align='center'>
<img width="494" height="228" alt="Capture d’écran 2025-11-24 162028" src="https://github.com/user-attachments/assets/11636106-cd35-48a0-acd0-59425f781fec" />
</p>

## Barre d'action
La NavBar à été remplacer par une barre d'action et le déplacement des pages se fait maintenant uniquement avec GoRouter et plus avec une page de NavBar. Les boutons des choix que l'utilisateur aura à faire sur les différentes page de l'application apparaitront dans cette BottomBar. La tailles des boutons de choix à été ajuster et la police de ceux-ci à également été changé.
<p align='center'>
<img width="498" height="173" alt="Capture d’écran 2025-11-24 162710" src="https://github.com/user-attachments/assets/e30a4ed2-91c5-4077-bfa6-3197abdcdf6d" />
</p>

## Message d'erreur en cas de non connexion
Si vous souhaitez rejoindre une room ou en créer une mais que vous n'êtes pas connecter, cette PopUp apparait pour expliquer la situation et pour rediriger facilement l'utilisateur. Voici comment elle à été implémentée.
```
Future<dynamic> loggedOutDialog(BuildContext context) {
  return showDialog(
    context: context,
    builder: (context) {
      return AlertDialog(
        backgroundColor: AppColors.secondColor,
        title: StyledText('Vous n\'êtes pas connecté'.hardcoded, 30.0),
        content: Text(
          'Veuillez d\'abord vous connecter avant de pouvoir utiliser cette fonctionnalitée.'
              .hardcoded,
        ),
        actions: [
          ChooseButton(
            onPressed: () => context.goNamed(RouteNames.user.name),
            text: 'Connexion',
            color: AppColors.greenColor,
          ),
          ChooseButton(
            color: AppColors.firstColor,
            onPressed: () => Navigator.of(context).pop(),
            text: 'OK',
          ),
        ],
      );
    },
  );
}
```
<p align='center'>
<img width="437" height="229" alt="Capture d’écran 2025-11-26 115554" src="https://github.com/user-attachments/assets/740dbd21-cf16-4b7d-9df9-7e069b446a6c" />
</p>

## Code couleur pour le status de la Room
Le status de la Room peut maintenant changer de couleur en fonction de son état. Cela rend la lecture plus facile pour l'utilisateur et les informe immédiatement de la possibilité ou non de pouvoir rejoindre la room.
<p align='center'>
<img width="160" height="105" alt="Capture d’écran 2025-11-26 130153" src="https://github.com/user-attachments/assets/722b446a-3cc1-4a42-8f69-c5521518139a" />
<img width="163" height="107" alt="Capture d’écran 2025-11-26 120026" src="https://github.com/user-attachments/assets/5f8a03b0-2ba7-41d8-a10a-3672b2dc5a97" />
<img width="161" height="109" alt="Capture d’écran 2025-11-26 130112" src="https://github.com/user-attachments/assets/08ce426c-1ba5-4646-b6d1-68a527f3e759" />
</p>

## Formulaire de création d'une Room
Le champ pour le choix du type de la room à été modifier pour être plus clair et plus beau que l'ancien DropDown
```
class _RoomTypeListState extends State<RoomTypeList> {
  late List<RoomType> availableTypes;
  late RoomType selectedType;
  @override
  void initState() {
    availableTypes = RoomType.values.map((e) => e).toList();
    selectedType = availableTypes.first;
    super.initState();
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(Sizes.p8),
      child: Container(
        height: 180,
        padding: const EdgeInsets.all(Sizes.p16),
        color: AppColors.thirdColor.withValues(alpha: 0.5),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            StyledText('Type de la room :'.hardcoded, 16.0),
            gapH8,
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: availableTypes.map((type) {
                return Container(
                  height: 80,
                  width: 80,
                  margin: const EdgeInsets.all(Sizes.p4),
                  padding: const EdgeInsets.all(Sizes.p4),
                  color: type == selectedType
                      ? AppColors.goldColor
                      : Colors.transparent,
                  child: GestureDetector(
                    onTap: () {
                      setState(() {
                        widget.atSelection(type);
                        selectedType = type;
                      });
                    },
                    child: Container(
                      color: AppColors.firstColor,
                      child: type == RoomType.game
                          ? const Icon(Icons.games_outlined, size: 50.0)
                          : type == RoomType.collab
                          ? const Icon(Icons.handshake, size: 50.0)
                          : const Icon(Icons.question_mark, size: 50.0),
                    ),
                  ),
                );
              }).toList(),
            ),
            gapH8,
            StyledText(selectedType.name, 12.0, upper: true),
          ],
        ),
      ),
    );
  }
}
```
Et voic les changement que cela à apporter dans la page de la création d'une room.
```
RoomTypeList((newValue) {
  for (RoomType type in RoomType.values) {
    if (type == newValue) selectedType = type;
  }
}),
```
https://github.com/user-attachments/assets/7b7766ca-d00d-4938-924f-9261d5a2f17b

