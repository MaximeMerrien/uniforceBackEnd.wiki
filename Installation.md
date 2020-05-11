1. Démarrer **MySQL** en ouvrant le panneau de contrôle **XAMPP**, en cliquant sur *Start*, puis en cliquant sur *Shell*
2. Se connecter avec les identifiants par défaut : `mysql -uroot` puis <kbd>Entrée</kbd>
3. Créer la base de données en exécutant la commande : `create database <nom_base_de_donnees>`
4. Renseigner le nom de la base de données dans le fichier **.env** en modifiant la ligne : `DATABASE_URL=mysql://<username>:<password>@127.0.0.1:3306/<nom_base_de_donnees>?serverVersion=5.7`
et en **ajoutant les informations nécessaires**
5. Dans une invite de commande, se déplacer dans le répertoire du projet et **exécuter les migrations de base de données** en exécutant la commande : `php bin/console doctrine:migrations:migrate`

Le backend est désormais **opérationnel** et prêt à être utilisé par le frontend, ou par le back-office.