Le but de ce document est d'expliquer comment gérer la base de données.


1. **Initialiser la base de données**: Normalement, vous n'aurez pas besoin d'utiliser cette commande a moins de supprimer votre BD et le dossier de migrations. Cette commande créer le dossier de migrations
`python manage.py db init`
2. **Genérer le fichier migrations**: Créer le fichier de migration basé sur l'état actuel de classe représentant les tables de la BD défini dans l'API
`python manage.py db migrate -m "Message décrivant la migration"`
3. **Appliquer les migrations**: C'est avec cette commande qu'on applique les changement dans la BD
`python manage.py db upgrade`
4. **Rollback une migrations**: Cette commande revers les derniers changement appliquer, mais elle ne supprime pas le fichier de migrations relié. Ceci doit être fait manuellement.
`python manage.py db downgrade`

**La commande #2 & #3 devrait être rouler régulièrement pour avoir les derniers changements**

**Pour rouler dans docker rajouter `docker-compose exec backend python` devant**
Lien utile: 
* [Flask-migrate](https://flask-migrate.readthedocs.io/en/latest/)
* [Flask SQLALchemy](https://flask-sqlalchemy.palletsprojects.com/en/2.x/)