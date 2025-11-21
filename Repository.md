# Organisation 
Les repository du projet fonctionnent avec l'API dédiée, pour cela ils ont tous une structure similaire :
- Une propriété `_mainRoute` qui redirige vers l'endpoint API qui sera le plus utilisé dans ce repository
- Un `@override toString()` pour retourner le nom du repository a des fins de debug
- Les fonctions nécéssaires pour le repository

## Quelques précisions
La grande majoritée des fonctions du repository font un `debugPrint` pour permettre de suivre le déroulement des actions depuis la console. Des types d'exceptions personnalisés ont étés crées pour permettre d'afficher le bon résultat en cas d'érreur au niveau de l'API. Le but est de gérer correctement les différents status de retour. Pour les requêtes vers l'API Dio est utilisé, cela permet de réduire grandement la quantité de code à écrire.

### Exceptions
- **EmailException** : L'email fourni n'est pas connu.
- **PasswordException** : Le mot de passe fourni n'est pas correct.
- **LoggedOutException** : L'action demande d'être connecté et l'utilisateur ne l'est pas.

## Code d'exemple
<p align='center'>
<img height="800" alt="room_repository code" src="https://github.com/user-attachments/assets/d7084a0a-f477-4512-b534-cfe930164bdc" />
</p>