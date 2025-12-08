# Sommaire
* [Figma](#figma)
* [Thème clair/sombre](#theme)
* [Amélioration des RoomCard](#roomCard)
* [Amis](#amis)
* [Visibilisée des salles](#visibility)
* [Photos de profile](#PP)
# <a name="figma"></a> Figma
Le design du deuxième Sprint du projet vient d'un Figma que vous pourrez retrouver en cliquant [ici](https://www.figma.com/design/WamS7WH3CCBLeYiXIYLM4W/Peer-to-Sync?node-id=0-1&t=l77K94N9Ot2k3NOb-1). La navigation du Figma est également fonctionnelle.
# <a name="theme"></a> Thème clair/sombre
L’application supporte désormais un thème dynamique permettant de basculer entre les modes clair, sombre ou système. Cette fonctionnalité améliore l’accessibilité, le confort visuel et la modernité de l’interface.
## ToggleSwitch
Le changement de thème est géré depuis la page UserSettings, grâce au widget ToggleSwitch.
Il propose 3 choix :
<p align='center'>
<img width="491" height="75" alt="Capture d’écran 2025-12-03 162222" src="https://github.com/user-attachments/assets/ccf9385a-aa16-44b8-95fd-d14d2f95bd18" />

L’état sélectionné déclenche l’une des fonctions suivantes :
```
if (index == 0) {
  AdaptiveTheme.of(context).setLight();
} else if (index == 1) {
  AdaptiveTheme.of(context).setDark();
} else {
  AdaptiveTheme.of(context).setSystem();
}
```

Ce Toggle affiche également un retour visuel avec des couleurs différentes selon le thème choisi.
## AdaptiveTheme
La gestion du thème est assurée par le package adaptive_theme, qui stocke automatiquement la préférence de l’utilisateur (clair / sombre / système).
Le widget racine MyApp intègre ce gestionnaire :
```
return AdaptiveTheme(
  initial: AdaptiveThemeMode.system,
  light: lightTheme,
  dark: darkTheme,
  builder: (light, dark) => MaterialApp.router(
    theme: light,
    darkTheme: dark,
    routerConfig: router,
  ),
);
```

Cela permet :
* de mémoriser le choix de l’utilisateur après redémarrage,
* de changer instantanément les couleurs dans toute l’UI,
## Light / Dark ThemeData
Le fichier theme.dart définit deux ThemeData complets.
### Thème sombre
Palette sombre détaillée :
```
colorScheme: const ColorScheme.dark(
  primary: Color(0xFF303030),
  secondary: Color(0xFF2A2A2A),
  surface: Color(0xFF242424),
  background: Color(0xFF1A1A1A),
  error: Color(0xFFA30000),
),
```

Ce thème est optimisé pour :
* réduire la fatigue visuelle,
* mettre en avant les contenus via les surfaces plus claires,
<p align='center'>
<img width="400" alt="Capture d’écran 2025-12-03 162924" src="https://github.com/user-attachments/assets/b3d8436d-d3cb-491d-94e1-e6bda3842e05" />

### Thème clair
Designed pour offrir un contraste lisible et simple :
```
colorScheme: const ColorScheme.light(
  primary: Color(0xFFBBBBBB),
  secondary: Color(0xFFCCCCCC),
  surface: Color(0xFFDDDDDD),
  background: Colors.white,
),
```

Ce thème adopte un style plus épuré et standard, en complément du thème sombre initial.
<p align='center'>
<img width="400" alt="Capture d’écran 2025-12-03 162857" src="https://github.com/user-attachments/assets/b91b08b2-0936-467e-a9d9-ce2b6d7a9651" />

# <a name="roomCard"></a> Amélioration des RoomCard
La RoomCard manquait cruellement de compréhension, elle a donc été redesigné afin de pouvoir rapidement accéder à :
* le nom
* le nom du host
* le nombre de personne présente
* le type
* le statuts
* la visibilité

Les quartes derniers points sont représenté par des icônes afin de faciliter la lisibilité de la Card et la vitesse de compréhension de l'utilisateur.
<p align='center'>
<img width="475" height="157" alt="Capture d’écran 2025-12-05 113820" src="https://github.com/user-attachments/assets/c12c8d76-3287-4f99-aae8-929774098066" />


# <a name="amis"></a> Amis
Le menu des amis est disponible depuis la page de paramètres de l'utilisateur.
Si un utilisateur souhaite ajouter un autre utilisateur en amis afin de pouvoir créer et rejoindre des Rooms sans avoir besoin de rentrer de mot de passe ou que d'autres utilisateur entre dans leur Room, il peut aller sur sa page de paramètre et cliquer sur le bouton "Amis" ce qui va le rediriger var le menu des amis.

https://github.com/user-attachments/assets/366030c0-5555-40b5-ad4e-e8411bef6dee

## NavBar
L'utilisateur peut accéder aux différentes page du menu grâce à une barre de navigation présente sur le haut de chaque page. Si il désire ajouter un autre utilisateur en ami,  il peut se rendre sur la page de la [Liste des utilisateurs](#usesrList), mais si l'autre utilisateur lui à déjà envoyé une demande, il peut se rendre sur la page [Liste des demandes d'amis](#demande) afin d'accepter sa demande. Une fois la demande envoyé et accepter, il pourra voir son nouvel ami apparaître dans la page [Liste des amis](#friends).
<p align='center'>
<img width="501" height="174" alt="Capture d’écran 2025-12-05 115839" src="https://github.com/user-attachments/assets/7af243ad-80af-4b09-99e1-44f6c95e2b76" />

## <a name="usesrList"></a> Liste des utilisateurs
Ici, l'utilisateur peut voir afficher la liste complète des utilisateur de l'application sauf lui-même et ses amis. Il peut rechercher un utilisateur avec son nom et à la possibilité de lui envoyer une demande d'ami. Une fois que l'utilisateur qui à reçu la demande la accepté, il va disparaître de la liste des utilisateur et va venir s'afficher sur la page [Liste des amis](#friends).

https://github.com/user-attachments/assets/3a7737d6-3979-4815-87b6-9c2e348e4b0e

## <a name="demande"></a> Liste des demandes d'amis
C'est sur cette page que notre utilisateur va recevoir les demandes d'ami que les autres utilisateurs lui on faite. C'est donc ici qu'il va reçevoir la demande de l'utilisateur qu'il veut ajouter en ami lui à faite. Il peut choisir de l'accepter ou de la décliner. 
Si il l'accepte, la demande va disparaître et l'utilisateur va venir s'afficher sur la page [Liste des amis](#friends). 
Si il décline, la demande va disparaître et il ne sera pas ami avec l'utilisateur, il va donc réapparaître sur la page de la [Liste des utilisateurs](#usesrList) et pourra à nouveau recevoir une demande d'ami.

https://github.com/user-attachments/assets/05579c27-cab5-4d60-b692-79f5f6efe32b

## <a name="friends"></a> Liste des amis
La liste de tout les ami de l'utilisateur apparaît sur cette page, mais elle est actuellement vide car notre utilisateur n'a pas encore d'ami. Une fois la demande envoyé et acceptée, c'est sur cette liste qu'il pourra voir son nouvel ami. Mais si il désire rompre son amitié avec cette utilisateur, il peut également le faire, il va donc réapparaître sur la page de la [Liste des utilisateurs](#usesrList) et pourra à nouveau recevoir une demande d'ami.

https://github.com/user-attachments/assets/6a177e7c-2e61-4567-8b72-7af981a34797

# <a name="visibility"></a> Visibilité des salles
La visibilité des salles peut être de trois types :
* public
* friends
* private

<p align='center'>
<img width="500" height="694" alt="Capture d’écran 2025-12-08 132951" src="https://github.com/user-attachments/assets/1c871927-7de1-4c2c-9124-34ee863034e0" />

<p align='left'>
<img width="48" height="49" alt="Capture d’écran 2025-12-08 132951 - Copie (2)" src="https://github.com/user-attachments/assets/d0d7e3d7-b06d-4d37-8059-4aa9efb1b92b" />

Si notre utilisateur souhaite créer une salle pour que tous le monde puisse le rejoindre, il doit créer une salle _**public**_.

<img width="46" height="47" alt="Capture d’écran 2025-12-08 132951" src="https://github.com/user-attachments/assets/37907a99-227c-45f3-ad63-d390c9474dd4" />

Si au contraire, il ne souhaite pas que n'importe qui puisse y rentrer, mais qu'il veut créer une salle avec des utilisateurs qu'il n'aimerais pas spécialement ajouter en amis ou alors qu'il voudrait rapidement créer un salle, il peut créer une salle _**private**_. Cette visibilité lui demandera de rentrer un mot de passe à la création de la salle et obligera tous les utilisateurs voulant rentrer a entrer le bon mot de passe. Le mot de passe est affiché pour tous les joueurs présents dans la room.

<img width="48" height="49" alt="Capture d’écran 2025-12-08 132951 - Copie" src="https://github.com/user-attachments/assets/13260f41-f18f-45dc-836a-613eb21ccff3" />

Et si pour finir, il aimerait créer une salle uniquement disponible pour ses amis, il peut créer une salle _**friends**_ qui va lui permettre de créer une salle qui ne s'affichera que sur la liste de ses amis. Une salle _**friends**_ que l'un de vos amis à créer sera toujours présent tous en haut de votre liste de salles. Il n'y a bien sûr pas besoin de mot de passe pour y entrer.

https://github.com/user-attachments/assets/00e32145-2e5e-4729-8399-9ee17dec2e69

https://github.com/user-attachments/assets/808d7196-69e5-46ea-b7d2-c2e36f1865f4

# <a name="PP"></a> Photos de profile
Si d'un coup, l'envie venait à notre utilisateur de changer de photo de profile, il peut le faire grâce à l'option de modification des photos de profile dans la page des paramètres de l'utilisateur. Si l'utilisateur appuis sur le bouton, il sera redirigé sur sa galerie où il pourra choisir une photo à définir en photo de profile avec l'aide du package _image_picker_. Voici comment faire pour l'utiliser :

```
final _picker = ImagePicker();

  pickImage(WidgetRef ref) async {
    final pickedFile = await _picker.pickImage(source: ImageSource.gallery);
    if (pickedFile != null) {
      ref.read(userRepositoryProvider).updateProfilePicture(pickedFile);
      setState(() {});
    }
  }
```

```
Stack(
  children: [
    ProfilePicture(user!.imageUrl),
    Padding(
      padding: const EdgeInsets.only(top: 110, left: 110),
      child: GestureDetector(
        onTap: () {
          pickImage(ref);
        },
        child: Container(
          padding: const EdgeInsets.all(Sizes.p12),
          decoration: BoxDecoration(
            color: colors.green,
            borderRadius: const BorderRadius.all(
              Radius.circular(100),
            ),
          ),
          child: Icon(
            Icons.edit,
            size: Sizes.p32,
            color: colors.onSurface,
          ),
        ),
      ),
    ),
  ],
),
```
<p align='center'>
<img width="218" height="262" alt="Capture d’écran 2025-12-08 140323" src="https://github.com/user-attachments/assets/68ef6f34-0ca1-4fcf-b606-5658f3deb5f1" />




