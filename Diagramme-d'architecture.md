# Diagramme d'architecture

![](https://i.goopics.net/hv4s1i.jpg)

Chaque utilisateur peut envoyer et recevoir des messages.
Ils interagissent directement avec la base de données, il n’y a pas d’intermédiaire.

Tous les messages sont stockés dans la BDD, ils peuvent être consultés par tous les
utilisateurs interagissant avec ces derniers (ex : tous les utilisateurs dans une même
channel/catégorie).

Les channels, catégories et identités des utilisateurs sont aussi stockés dans la BDD.
Si un utilisateur envoie un message personnel à un autre utilisateur, le message est stocké
également dans la BDD.

Rien n’est stocké localement, comme cela l’utilisateur aura accès aux messages peu
importe le pc qu’il utilise.