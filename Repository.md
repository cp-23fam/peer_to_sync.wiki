# Organisation 
Les repository du projet fonctionnent avec l'API dédiée, pour cela ils ont tous une structure similaire :
- Une propriété `_mainRoute` qui redirige vers l'endpoint API qui sera le plus utilisé dans ce repository
- Un `@override toString()` pour retourner le nom du repository a des fins de debug
- Les fonctions nécéssaires pour le repository

## Quelques précisions
La grande majoritée des fonctions du repository font un `debugPrint` pour permettre de suivre le déroulement des actions depuis la console.

Dio est utilisé pour les requêtes vers l'API, cela permet de réduire grandement la quantité de code à écrire.

## Code d'exemple
<p align='center'>
<img height="800" alt="room_repository code" src="https://github.com/user-attachments/assets/d7084a0a-f477-4512-b534-cfe930164bdc" />
</p>