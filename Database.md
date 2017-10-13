# Database

## Config

This software needs a database to store its users information. The choice of relational database was made on MySQL for the easy and common acccess and that it's free of charge. It will be necessary to install a mysql server (for example wamp for windows) locally for the software to work.

In the `config ` directory are regrouped all the necessary files for the creation and the access of the specific database.

### dbconfig

This is the configuration file for access to mysql. It look like this (here basic wamp access) :

    serverAddress="localhost"
    port="3306"
    dbName="mydb"
    login="root"
    password=

You will need to modify it to match your own configuration. Each data must be comprised between `""` to be interpreted by the software. If, liked above, you do not have a password : leave the space after `=` completely blank.

### structure.sql

This is the file translating the architecture of the software in sql. It will be need once at the first launch for the creation of the database
**Do not modify it**


### testdatas.sql

This is a sql file offering some fake datas for testing purpose. It will be used once at the first launch for the creation of the database
Can be modify with caution, we will not provide follow-up.

## The v1.0.0 database
This is a projection of the database architecture for the v1, it may be subject to change

## MCD
![mcd for v1.0.0](https://github.com/LadyLithie/MatchUp/blob/master/documentation/SQL/MCD_v1.jpg)
[ MatchUp/documentation/SQL/MCD_v1.jpg ](mcd)