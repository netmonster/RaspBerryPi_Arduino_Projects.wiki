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
"CREATE TABLE tempdat(id MEDIUMINT NOT NULL AUTO_INCREMENT, sensorID TEXT,date DATE, time TIME, temperature NUMERIC, humidity NUMERIC, PRIMARY KEY (id));
```

# Python code to connect the the database and send querries

Now that out database is created, We can populate it using our python software. in this example, we use the Logger.py script 

## Import the library
Before starting, Let's import the installed library compoenents :

```
import mysql.connector
from mysql.connector import errorcode
```
errcode is only needed if you want to handle errors

## Connect to the database

Now let's connect to the database :

```
cnx = mysql.connector.connect(user='TempLogger', password='raspberry',
                              host='localhost',
                              database='ATemps')
```
Now we get the cursor that can be used to execute querries :+1: 
```
cursor = cnx.cursor()
```

Another way to connect to the database would be to connect to the host first, verify if the database exist and if not create it :

```
# Database configuration
db_config ={
'User_NAME' : 'TempLogger',
'DB_NAME'   : 'ATemps',
'User_PASSWORD' : 'raspberry'}
# A function to create the database if it doesn not exist
def create_database(cursor):
    try:
        cursor.execute(
            "CREATE DATABASE {} DEFAULT CHARACTER SET 'utf8'".format(db_config['DB_NAME']))
    except mysql.connector.Error as err:
        print("Failed creating database: {}".format(err))
        exit(1)
        
# Connect to the database
print("Connecting to the host")
cnx = mysql.connector.connect(user=db_config['User_NAME'], password =db_config['User_PASSWORD'])
cursor = cnx.cursor()
print("Connected")

try :
    print("Selecting database")
    cnx.database = db_config['DB_NAME']  
    print("Database selected")
except mysql.connector.Error as err:
  if err.errno == errorcode.ER_ACCESS_DENIED_ERROR:
    print("Something is wrong with your user name or password")
  elif err.errno == errorcode.ER_BAD_DB_ERROR:
    print("Database does not exist. Creating it")
    create_database(cursor);
  else:
    print(err)
# Check weather the table is created
try:
    print("Creating table ATemp: ")
    cursor.execute("CREATE TABLE tempdat(id MEDIUMINT NOT NULL AUTO_INCREMENT, sensorID TEXT,date DATE, time TIME, temperature NUMERIC, humidity NUMERIC, PRIMARY KEY (id));")
except mysql.connector.Error as err:
    if err.errno == errorcode.ER_TABLE_EXISTS_ERROR:
        print("already exists.")
    else:
        print(err.msg)
else:
    print("OK")  
  
  
print("Ready to work...")
```


Now whenever we need to execute a querry, just do this :

```
cursor.querry(the_querry_string)
```

The output of the querry is a table that can be iterated on using a for loop, like
 
```
cursor.execute("SELECT * FROM tempdat")
print("id\t sensorID\t date\t time\t temperature\t humidity")
for (id, sensorID, date, time, temperature, humidity) in cursor:
  print("{}\t {}\t {}\t {}\t {}\t {}".format(id, sensorID, date, time,temperature, humidity))
```

