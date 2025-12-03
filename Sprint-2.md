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
* d’utiliser Material You tout en conservant un thème personnalisé.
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
* conserver un haut contraste.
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
# <a name="amis"></a> Amis
# <a name="visibility"></a> Visibilisée des salles










