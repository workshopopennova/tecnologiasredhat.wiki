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





Para desplegar aplicaciones aplicaciones vía cli, primero descargamos un proyecto en formato WAR a nuestro servidor jbossX2
```
[jboss-eap@jboss82 ~]$ cd /tmp
[jboss-eap@jboss82 tmp]$ wget ftp://192.168.100.203/jboss/sample.war
100%[===========================================>] 4,606       --.-K/s   in 0s
[jboss-eap@jboss82 tmp]$ cd
```

Luego nos conectamos al jboss-cli con la IP de gestión
```
[jboss-eap@jboss82 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /] deploy /tmp/sample.war
[standalone@192.168.100.182:9990 /] deployment-info
NAME       RUNTIME-NAME PERSISTENT ENABLED STATUS
sample.war sample.war   true       true    OK
```

Examinamos el despliegue desde un navegador con el url http://192.168.100.1X2:8080/sample

<IMAGEN JBOSS08>

<strong><h3>## Implementar aplicaciones vía GUI</h3></strong>

Al igual que el CLI podemos desplegar apps en formato war desde el GUI, en la seccion DEPLOYMENTS > ADD > UPLOAD

<IMAGEN JBOSS09>

Desde nuestro equipo anydesk, descargamos y seleccionamos el proyecto calendar.war

<IMAGEN JBOSS10>

Dejamos el proyecto en ENABLED

<IMAGEN JBOSS11>

Al igual que el proyecto anterior, lo validamos con un navegador en el url http://192.168.100.1X2:8080/calendar

<IMAGEN JBOSS12>

También podemos verificar los despliegues vía GUI
```
[standalone@192.168.100.182:9990 /] deployment-info
NAME         RUNTIME-NAME PERSISTENT ENABLED STATUS
calendar.war calendar.war true       true    OK
sample.war   sample.war   true       true    OK
```

<h3><strong>Laboratorio</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Despliegue el proyecto sample.war via CLI
<br>- Despliegue el proyecto calendar.war via GUI
<br>


<p><br><a href="idm">volver</a></p>