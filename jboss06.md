<h1>Aseguramiento de plataforma</h1>

<p>
<strong>Meta:</strong>
<br>Entender los RBAC sobre JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Desplegar usuario, grupos y roles via GUI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>


<strong><h3>## Subsistema Security</h3></strong>

Antes de realizar cualquier operación, hacemos un respaldo temporal de nuestra instancia de jboss
```
[jboss-eap@server02 ~]$ tar -czvf standalone_bk01.tar.gz standalone/
```

Para este ejercicio vamos a reutilizar los recursos del datasource de MySql/MariaDB, específicamente el modulo y driver, por lo que el driver de mysql deberá estar disponible
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss85.png?raw=true"></p>

Ahora creamos una nueva base de datos dedicada a la autenticacion de usuarios, en este caso vamos a crear una base de datos InnoDB con la tabla usuario, sin embargo se recomienda crear mas tablas como las de permisos y roles

En el servidor jbossX1 con el usuario root creamos la nueva base de datos y agregamos información a ella
```
[root@jboss81 ~]#  mysql -u root -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 6666
Server version: 5.5.68-MariaDB MariaDB Server

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> CREATE DATABASE InnoDB;
Query OK, 1 row affected (0.00 sec)

MariaDB [(none)]> USE InnoDB;
Database changed

MariaDB [InnoDB]> CREATE TABLE usuario (login varchar(255) DEFAULT NULL, nombre varchar(255) DEFAULT NULL, password varchar(255) DEFAULT NULL, PRIMARY KEY (login)) ENGINE=InnoDB DEFAULT CHARSET=utf8;
Query OK, 0 rows affected (0.00 sec)

MariaDB [InnoDB]> INSERT INTO usuario(login,nombre, password) VALUES ('andy','Andy Reyes',SHA1('redhat')),('jaime','Jaime Zamudio',SHA1('centos')),('alvaro','Alvaro Quispe',SHA1('suse'));
Query OK, 3 rows affected (0.00 sec)
Records: 3  Duplicates: 0  Warnings: 0

MariaDB [InnoDB]> select * from usuario;
+--------+---------------+------------------------------------------+
| login  | nombre        | password                                 |
+--------+---------------+------------------------------------------+
| alvaro | Alvaro Quispe | 0bc9948b081ada720d27e3c73d23c6802dcc1f49 |
| andy   | Andy Reyes    | 3c767c41afb12ada140190ed82db3fd930e2efa3 |
| jaime  | Jaime Zamudio | b3a5425f7ebac5a1b19d0d34418ce0a4f64a7a51 |
+--------+---------------+------------------------------------------+
3 rows in set (0.00 sec)

MariaDB [InnoDB]> exit
Bye
```

Con la base de datos implementada crearemos un nuevo datasource llamado ```ejemplo_autenticacion```  que use justamente esa base de datos
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss86.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss87.png?raw=true"></p>

Customizamos el nombre del datasource a ```ejemplo_autenticacion``` y el jndi a ```java:jboss/datasources/ejemplo_autenticacion```





