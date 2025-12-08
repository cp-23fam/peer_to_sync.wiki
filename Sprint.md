Cette page est dédié aux Sprint organisés pour le projet.
Les différents Sprints, la DoD sont présents.

## DoD
Pour les notions de base de la DoD nous nous sommes basés sur les cartes de Dod disponibles [ici](https://coach-agile.com/wp-content/uploads/2023/02/DoR-Kards-Francais.pdf).

Nos choix pour la DoD sont les suivants : 
- **Carte 16** : Toute l'équipe a participé à l'estimation
- **Carte 19** : Il n'y a pas besoin de plus de découpage
- **Carte 23** : Une documentation appropriée a été produite

En plus des cartes, un **coverage de 65%** et 0 erreurs dans le code sont requis.

## Sprints
### Première itération
Notre première itération se concentre sur les points suivants :
- Réalisation d'une base graphique
- Réalisation d'une API pour communiquer avec la base de données
- Gestion des utilisateurs
- Gestion des salles

Pour le travail du Sprint les récits utilisateurs sont : 
- [X] Afficher la liste des salles présentes
- [X] Créer un utilisateur (compte)
- [X] Se connecter
- [X] Se déconnecter
- [X] Créer une salle si l'utilisateur est connecté
- [X] Rejoindre une salle si l'utilisateur est connecté
- [X] Quitter une salle
- [X] Lister les utilisateurs d'une salle
- [X] Afficher le créateur d'une salle
- [X] Le créateur peut supprimer un utilisateur d'une salle
- [X] Le créateur peut supprimer une salle

> La première itération n'a pas réussi à aboutir à temps, nous nous sommes donc donné 2 jours de plus pour finir correctement le tout.

> Date de début : 17.11.2025  
> Date de fin : 26.11.2025 (21.11.2025)

## Deuxième itération
La deuxième itération rajoute des éléments de qualité de vie pour l'application. Le temps restant pour celui ci est prévu pour avancer de prévision du prochain qui sera le plus gros.

Le travail à réaliser est le suivant :
### Paramètres
- [X] Changer son nom d'affichage
- [ ] Changer son adresse mail
- [X] Changer son mot de passe
- [X] Changer sa photo de profil
- [ ] Importer une photo de profil depuis la galerie
- [X] Prendre une photo depuis l'appareil
- [X] Afficher sa photo dans toutes les pages ou l'utilisateur apparait
- [X] Changer le thème (jour / nuit)
- [X] Thème selon les paramètres système

### Amis
- [X] Visualiser ses amis
- [X] Ajouter des amis par mail
- [X] Supprimer des amis
- [X] Voir ses demandes en cours
- [X] Accepter / refuser les demandes
- [X] Créer une salle réservée aux amis
- [X] Visualiser les salles réservés aux amis
- [X] Créer une salle privée
- [X] Rejoindre une salle privée

### Suite
La partie backend est moins lourde pour ce sprint. Une fois le tout fini, de l'avance sur les différents messages et comment les intégrer sera faite.

> Un grand avancement a pu être fait pour les messages (repo + api déjà prets).  
> L'importation de la photo depuis la galerie du téléphone (autre que web) n'a pas pu être testé

> Date de début : 26.11.2025  
> Date de fin : 5.12.2025

## Dernière itération
La dernière itération se porte sur l'implémentation des messages qui ont étés prévus à l'itération précédente.

Les objectifs de ce dernier Sprint sont les suivants : 

### Le plus important
- [ ] Création d'une salle chatroom (collaboration)
- [ ] Adaptation du jeu crée aux portes ouvertes avec les messages
- [ ] Les salles crées sont automatiquement supprimées au bout de 30 jours d'inactivité

### À réaliser selon le temps restant
- [ ] Les nouveaux types de salles sont automatiquement ajoutés aux choix (lors de la création)
- [ ] Visualiser les salles en cours de l'utilisateur
- [ ] l'hôte d'une salle peut supprimer une salle en cours

> Date de début : 08.12.2025  
> Date de fin : 17.12.2025