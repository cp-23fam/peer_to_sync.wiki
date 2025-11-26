# Présentation
Une API pour le projet a été crée et peut être trouvée [ici](https://github.com/cp-23fam/peer_to_sync_api). Elle est reliée à un MongoDB et utilise Express comme technologie principale. La liste des différentes routes peut être trouvée en allant sur le /doc de l'API. Le tout est généré automatiquement avec Swagger (packages swagger-autogen + swagger-ui-express)

L'organisation de l'API à été faite avec des controllers et middlewares.

# Status
Les status de retour sont retournés le plus fidèlement selon les normes mises. Une action API qui crée une entrée ne va pas retourner un *200* en cas de succès mais *201*.

Pour retourner le bon status, la référence de [wikipedia](https://fr.wikipedia.org/wiki/Liste_des_codes_HTTP) à été utilisée.

# Authentification
L'authentification pour l'API est stockée du coté client en utilisant des tokens (JWT). Les routes qui demandent une authentifications, sont marqués d'un cadenas dans le Swagger.

<p align=center>
    <img width=1000 alt="Listes des routes de l'API" src="https://github.com/user-attachments/assets/3a80f34b-5a5e-4b9c-844c-d66472a1f4cc" />
</p>

Si un test veut être fait en étant authentifié, sur le bouton *Authorize* il faut entrer le schéma suivant : `Bearer <token>`
## Host
Un middleware supplémentaire qui permet simplement de savoir si la requête vient du créateur de la salle est ajouté, pour empêcher par exemple tous les utilisateurs de supprimer ou enlever des utilisateurs d'une salle.