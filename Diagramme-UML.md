# Diagramme UML

![](https://i.goopics.net/9f1j8g.png)

## Texte descriptif diagramme UML

Le classe user et permission on été implémentée par le groupe s’occupant de la gestions de utilisateurs.
Notre groupe implémente donc 5 classes: Message, Channel, Team, Group et PrivateConversation. 

### Channel:
* send_to_db(): envois l’objet Channel sous forme d’un dictionnaire à la DB
* add_member(String): ajoute un membre dans la liste channel_membres et update le channel en la db 
* remove_member(String): supprime un membre de la liste channel_membres et update le channel en db

### Message:
* db_formating(): permet de mettre l’objet message dans le format de la db afin de l’envoyer à la db
* send_to_db(): permet d’envoyer le message à la db
* update_msg(new_msg): permet de remplacer la variable msg de l’objet message par un nouveau message (une string).
* delete_db(): supprime le message de la db.

### PrivateConversation:
* update_last_message(datetime): Permet de voir quand le dernier message a été envoyé.
* send_conversation_on_db(): Permet d’enregistrer les messages de la discussion dans la base de donnée.
* get_message_from_db(): Permet de récupérer les messages qui ont été enregistrés en base de données pour pouvoir les afficher dans la discussion.
* add_member(String): ajoute un membre dans une discussion privée.
* remove_member(String): supprime un membre dans une discussion privée.

### Team:
* add_channel_to_current_team(Channel): Permet d’ajouter un channel dans l’équipe dans laquelle nous nous trouvons. 
* add_channel_on_db(String): Permet d’enregistrer le nouveau channel dans la base de données.
* add_member(member): Permet d’ajouter des membres dans une équipe.
* remove_member(member): Permet de supprimer des membres d’une équipe.
* delete_channel(channel): Permet de supprimer un channel existant.
* add_group(String): Permet de créer un nouveau groupe dans la team
* is_admin_team(String): permet de vérifier si un utilisateur est un administrateur de la team
* is_member_team(String): permet de vérifier si un utilisateur est un membre de la team


### Group:
* Pas de méthode pour cette classe. Un groupe identifie un ou plusieurs channel(s).
