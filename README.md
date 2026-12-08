Django MariaDB Connection



Kenjo Andre L. Magno



This project is made for the teachers and students to list or to check the attendance of every students.



&#x20;Setup steps

1\. You need to activate the virtual environment first before proceeding, write the promt mkdir and name your project, after that use cd, next is to activate your virtual environment using python -m venv venv and then use venv\\Scripts\\activate to activate venv and lastly is to install Django using pip install django.

2\. You first put and write django-admin startproject connectdb, next is cd connectdb you need it because without it, connectdb wont show in dir, next is python manage.py startapp school, this will make the app, and lastly is to migrate, simply put python manage.py migrate, this will make a table for your dbsqlite.

3\. I used CREATE DATABASE schooldb CHARACTER SET utf8mb4 to create the database, USE schooldb and  SHOW TABLES to create the table.

4\. After that I installed mysqlclient using the promt pip install mysqlclient on the cmd. 

5\. To change the database, I used both the notepad and MariaDB command promt to change.

6\. To make the model for the studentdb, i used both cmd and notepad and in order for this to show the output, use makemigrations and migrate to make the table for your mysqlclient and schooldb.

7\. I input the promt checkdb to know whether the db is working fine and if it has any errors.

8\. The super admin was created through the codes that was made in the notepad and from the cmd, and to add the student info, you can add students info on the super admin.



How to run the project

1. Use venv\\Scripts\\activate to activate virtual environment.

2\. Set your DB\_PASSWORD using the password that you made.

3\. Run the server using the promt python manage.py runserver on your cmd.

4\. Test whether you are connected by typing the promt python manage.py checkdb





