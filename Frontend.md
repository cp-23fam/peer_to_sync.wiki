# Figma
Le design du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=0-1&t=l77K94N9Ot2k3NOb-1). La palette de couleur a été réalisée durant la création du Figma et la navigation du Figma est également fonctionnelle.
# Thème
Voici la palette de couleurs choisie pour l'application, vous pouvez également la retrouver [ici](https://coolors.co/303030-2a2a2a-242424-222222-1a1a1a). Elle est défini comme un thème sombre et également comme thème de base pour l'application.
[Ici](https://fonts.google.com/specimen/Kanit) se trouve le lien vers la font que j'ai utilisé dans tout le projet.
# Room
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
## RoomDetailScreen
## RoomCreationScreen
# Navigation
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
[Ici](url)
# User
Ici, vous trouverez toutes les pages concernant les Users. 
## UserSettingsScreen
Cette page est une page de gestion du User une fois qu'il est connecté. Un formulaire avec les champs suivant y est présent et permet à l'utilisateur de modifier les paramètres de son compte.
* Nom d'utilisateru
* Adresse mail
* Mot de passe