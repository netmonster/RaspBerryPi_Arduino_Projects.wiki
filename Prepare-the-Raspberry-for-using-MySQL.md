# Outline
In this tutorial, we present how to install the MYSQL server and configure the default user. Then we use the TempLogger example for creating a database and accessing it using python.

# MySQL installation
To prepare the raspberry to use mySQL, we have to install mysql and python wrappers :
```
# sudo apt-get install mysql-server python3-mysql.connector
```
> If you use python 2 please install python-mysqldb instead of python3-mysql.connector. This tutorial is dedicated to python3 

While installing, choose the root password.

# Create the Database
Now, open mysql terminal and create the database. 
```
$ mysql -u root -p
Enter password:
mysql> CREATE DATABASE ATemps;
mysql> USE ATemps;
```

Now that we have created out database, let's add a user and grant priveleges on our database. Our user is tempLogger and we set the password for raspberry (just for the purposes of the tutorial). Next, anyone can put its own password for security issues.

```
mysql> CREATE USER 'TempLogger'@'localhost' IDENTIFIED BY 'raspberry';
mysql> GRANT ALL PRIVILEGES ON temps.* TO 'TempLogger'@'localhost';
mysql> FLUSH PRIVILEGES;
mysql> quit;
```

Now log as TempLogger to mysql terminal :

```
mysql -u TempLogger -p
```

Let's create our first table to the ATemp database :

```
USE ATemps;
CREATE TABLE tempdat(tdate DATE, ttime TIME, temperature NUMERIC, humidity NUMERIC);
```

# Python code to connect the the database and send querries

Now that out database is created, We can populate it using our python software. in this example, we use the Logger.py script 

sudo apt-get install mysql-server 
