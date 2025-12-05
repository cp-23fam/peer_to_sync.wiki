# Sommaire
* [Figma](#figma)
* [Thème clair/sombre](#theme)
* [Amélioration des RoomCard](#roomCard)
* [Amis](#amis)
* [Visibilisée des salles](#visibility)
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

# <a name="visibility"></a> Visibilisée des salles










