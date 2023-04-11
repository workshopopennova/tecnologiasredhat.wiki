<h1>Subsistemas basicos</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de despliegue de aplicaciones sobre JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar aplicaciones via GUI
<br>- Implementar aplicaciones via CLI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>

<strong><h3>## Subsistema Datasource</h3></strong>

El susbsistema datasource nos permite gestionar las conexiones a la base de datos via el servidor JBoss EAP, por lo tanto, podremos gestionar parámetros de conexión a la base de datos y monitorizar comportamientos que permitan obtener información sobre como afinar las aplicaciones.

Como primer paso para la implementación del datasource, implementamos un servidor postgresql en el server jbossX1
Primero habilitamos un repositorio para obtener la base de datos postgres en version 9.12
```
[root@jboss81 ~]# vi /etc/yum.repos.d/pgsql.repo
[pgsql]
name=pgsql
enabled=1
baseurl=ftp://192.168.100.203/pgsql
gpgcheck=0
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
```

Instalamos y configuramos el servidor
```
[root@jboss81 ~]# yum install postgresql12 postgresql12-server postgresql12-contrib postgresql12-libs -y
[root@jboss81 ~]# /usr/pgsql-12/bin/postgresql-12-setup initdb
[root@jboss81 ~]# systemctl enable postgresql-12.service
[root@jboss81 ~]# systemctl start postgresql-12.service
```

Con el servidor instalado, creamos un usuario y base de datos nueva, se recomienda usar su usuario personal
```
[root@jboss81 ~]# su - postgres
-bash-4.2$ psql
psql (12.14)
Type "help" for help.

postgres=# create user andy with password 'redhat';
CREATE ROLE
postgres=# create database dvdrental owner=andy;
CREATE DATABASE
postgres=# alter user andy with superuser;
ALTER ROLE
postgres=# \du
                                   List of roles
 Role name |                         Attributes                         | Member of
-----------+------------------------------------------------------------+-----------
 andy      | Superuser                                                  | {}
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS | {}

postgres=# \q
-bash-4.2$ exit
logout
```

Obtenemos la data de dvdrental desde el ftp del salon
```
[root@jboss81 ~]# cd /tmp
[root@jboss81 tmp]# wget ftp://192.168.100.203/jboss/dvdrental.tar
100%[===========================================>] 2,835,456   --.-K/s   in 
[root@jboss81 tmp]# cd
```

Ahora restauramos la información en la base de datos creada
```
[root@jboss81 ~]# su - postgres
-bash-4.2$ pg_restore -U postgres -d dvdrental < /tmp/dvdrental.tar
-bash-4.2$ exit
logout
```

Finalmente le damos acceso remoto al usuario personal en la base de datos dvdrental a la red del salón
```
[root@jboss81 ~]# vi /var/lib/pgsql/12/data/postgresql.conf
listen_addresses = '*' 
[root@jboss81 ~]# vi /var/lib/pgsql/12/data/pg_hba.conf
host dvdrental andy 192.168.100.0/24 md5
[root@jboss81 ~]# systemctl restart postgresql-12.service
[root@jboss81 ~]# firewall-cmd --permanent --add-port=5432/tcp
success
[root@jboss81 ~]# firewall-cmd --reload
success
```

Para validar el acceso a la base de datos de forma remota, usamos el equipo jbossX2 para iniciar una sesión remota a jbossx1
```
[root@jboss82 ~]# yum install -y postgresql 
[root@jboss82 ~]# psql -h 192.168.100.181 -U andy -d dvdrental
Password for user andy:
psql (9.2.24, server 12.14)

dvdrental=# select * from actor;
 actor_id | first_name  |  last_name   |      last_update
----------+-------------+--------------+------------------------
        1 | Penelope    | Guiness      | 2013-05-26 14:47:57.62
        2 | Nick        | Wahlberg     | 2013-05-26 14:47:57.62
        3 | Ed          | Chase        | 2013-05-26 14:47:57.62
        4 | Jennifer    | Davis        | 2013-05-26 14:47:57.62
        5 | Johnny      | Lollobrigida | 2013-05-26 14:47:57.62

dvdrental=# \q
```

Con la base de datos implementada y lista para las pruebas, procedemos a cargar el driver de postgresql para jboss en nuestra instancia en el server jbossX2
```
[root@jboss82 ~]# cd /tmp
[root@jboss82 tmp]# wget ftp://192.168.100.203/jboss/postgresql-42.5.4.jar
100%[===========================================>] 1,049,651   --.-K/s   in [root@jboss82 tmp]# cd
[root@jboss82 ~]# su - jboss-eap
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] module add --name=org.postgresql --resources=/tmp/postgresql-42.5.4.jar --dependencies=javax.api,javax.transaction.api
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] /subsystem=datasources/jdbc-driver=postgresql:add(driver-name=postgresql,driver-module-name=org.postgresql,driver-xa-datasource-class-name=org.postgresql.xa.PGXADataSource)
{"outcome" => "success"}
```

Podemos verificar la disponibilidad del driver en la sección CONFIGURATION > SUBSYSTEMS > DATASOURCES & DRIVERS > JDBC DRIVERS en algunos casos es necesario hacer un RELOAD a la instancia en la seccion RUNTIME

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss13.png?raw=true"></p>

Con el driver de postgres habilitado, creamos un nuevo datasource en la sección CONFIGURATION > SUBSYSTEMS > DATASOURCES & DRIVERS > DATASOURCES  > ADD DATASOURCE
 
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss14.png?raw=true"></p>

Seleccionamos postgresql

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss15.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss16.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss17.png?raw=true"></p>

Cambiamos los datos por nuestra base de datos personal en jbossX1
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss18.png?raw=true"></p>

Hacemos una prueba a la conexión
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss19.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss20.png?raw=true"></p>

Finalizamos la creación del datasource, de ser necesario haga reload a su instancia
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss21.png?raw=true"></p>

Con la implementación del datasource de postgresql, nos apoyamos en la documentación de Red Hat para incluir la llamada al datasource como parte del código de programación de aplicaciones, se muestra un ejemplo del proyecto testDS que usa esta programación
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss22.png?raw=true"></p>

Desde la ruta ftp://192.168.100.203/jboss/testDS.war descargamos el aplicativo y lo desplegamos en el jbossX2
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss23.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss24.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss25.png?raw=true"></p>

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss26.png?raw=true"></p>

Validamos el app testDS ingresando al url http://192.168.100.1X2:8080/testDS y validamos la consulta de base de datos vía datasource
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss27.png?raw=true"></p>



















<h3><strong>Laboratorio</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Despliegue el proyecto sample.war via CLI
<br>- Despliegue el proyecto calendar.war via GUI
<br>


<p><br><a href="idm">volver</a></p>