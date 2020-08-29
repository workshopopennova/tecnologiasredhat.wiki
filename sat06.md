<h1>Entendimiento y gestión de usuarios</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de organizaciones y ubicaciones en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de Organizaciones y Ubicaciones en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Crear Usuarios en Satellite por GUI. (Demostrativo)
<br>- Crear Usuarios en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Grupos en Satellite por GUI. (Demostrativo)
<br>- Crear Grupos en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Roles en Satellite por GUI. (Demostrativo)
<br>- Crear Roles en Satellite por CLI hammer. (Demostrativo)
<br>- Laboratorio: Creando usuarios, grupos y roles en Red Hat Satellite por GUI y CLI
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Crear usuarios en Satellite por GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a crear usuarios por la herramienta gráfica.

**Administrar > Usuarios**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat600.png?raw=true"width="800" height="400"></p>

En la pagina de Usuarios darle click al boton **Crear usuario**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat601.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat602.png?raw=true"width="800" height="400"></p>

Verificar que el nuevo usuario se haya creado de manera satisfactoria en la pagina **Usuarios**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603.png?raw=true"width="800" height="400"></p>

Seleccionar en la lista de la **columna acciones** la opción **Impersonate** para validar los accesos efectivos

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_00.png?raw=true"width="800" height="400"></p>

Verificar que se ha cambiado al usuario temporalmente de manera satisfactoria

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_01.png?raw=true"width="800" height="400"></p>

Marcar el símbolo de Impersonate y confirmar para salir del modo

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_02.png?raw=true"width="800" height="400"></p>

Hacer click en el **nombre del usuario** para modificar sus propiedades y adicionarle el **rol de administrador**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_04.png?raw=true"width="800" height="400"></p>

Dentro del las opciones de **roles** marcar la **casilla de Administrador** y presionar el botón **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_05.png?raw=true"width="800" height="400"></p>

Verificar que el usuario ahora tenga en la **columna Administrador** el check **activado**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_06.png?raw=true"width="800" height="400"></p>

Salir temporalmente de la cuenta de administrador para validar el acceso a nivel administrador para el usuario

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_07.png?raw=true"width="800" height="400"></p>

Ingresar las credenciales

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_08.png?raw=true"width="800" height="400"></p>

Validar el acceso y rol Administrador

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat603_09.png?raw=true"width="800" height="400"></p>

# Crear usuarios en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear usuario con los datos que se muestran en la siguiente salida.

```
[root@satellite ~]# hammer user create --login andy.reyes --firstname Andy --lastname Reyes --mail andy.reyes@opennova.pe --default-organization 'Default Organization' --default-location 'Default Location' --password redhat --auth-source 'Internal' --admin true
```
NOTA: Para identificar la información de organización,ubicación y fuente de autenticación utilizar las salidas indicadas.
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
16 | Aplicaciones         | Aplicaciones         | Servidores del área de aplicaciones | apps
1  | Default Organization | Default Organization |                                     | Default_Organization
4  | Global Bank          | Global Bank          | Organización Principal              | principal
3  | Opennova             | Opennova             |                                     | ON
---|----------------------|----------------------|-------------------------------------|---------------------
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
14 | San Isidro       | San Isidro       | Data Center Level 3
---|------------------|------------------|--------------------
[root@satellite ~]# hammer auth-source list
---|----------|--------------------
ID | NAME     | TYPE OF AUTH SOURCE
---|----------|--------------------
1  | Internal | AuthSourceInternal
---|----------|--------------------
```

Listar los usuarios para validar
```
[root@satellite ~]# hammer user list
---|---------------|---------------|---------------------------|-------|---------------------|--------------
ID | LOGIN         | NAME          | EMAIL                     | ADMIN | LAST LOGIN          | AUTHORIZED BY
---|---------------|---------------|---------------------------|-------|---------------------|--------------
4  | admin         | Admin User    | root@opennova.pe          | yes   | 2020/08/29 16:38:26 | Internal
8  | andy.reyes    | Andy Reyes    | andy.reyes@opennova.pe    | yes   |                     | Internal
5  | jaime.zamudio | Jaime Zamudio | jaime.zamudio@opennova.pe | yes   | 2020/08/29 02:01:47 | Internal
---|---------------|---------------|---------------------------|-------|---------------------|--------------
```

Autenticarse por linea de comandos con el usuario andy.reyes y realizar consultas.
```
[root@satellite ~]# hammer auth login basic --username andy.reyes --password redhat
Successfully logged in as 'andy.reyes'.
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
16 | Aplicaciones         | Aplicaciones         | Servidores del área de aplicaciones | apps
1  | Default Organization | Default Organization |                                     | Default_Organization
4  | Global Bank          | Global Bank          | Organizacion Principal              | principal
3  | Opennova             | Opennova             |                                     | ON
---|----------------------|----------------------|-------------------------------------|---------------------
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
14 | San Isidro       | San Isidro       | Data Center Level 3
---|------------------|------------------|--------------------
[root@satellite ~]# hammer user list
---|---------------|---------------|---------------------------|-------|---------------------|--------------
ID | LOGIN         | NAME          | EMAIL                     | ADMIN | LAST LOGIN          | AUTHORIZED BY
---|---------------|---------------|---------------------------|-------|---------------------|--------------
4  | admin         | Admin User    | root@opennova.pe          | yes   | 2020/08/29 16:38:26 | Internal
8  | andy.reyes    | Andy Reyes    | andy.reyes@opennova.pe    | yes   |                     | Internal
5  | jaime.zamudio | Jaime Zamudio | jaime.zamudio@opennova.pe | yes   | 2020/08/29 02:01:47 | Internal
---|---------------|---------------|---------------------------|-------|---------------------|--------------
```

Validar el acceso por GUI

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat618.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat617.png?raw=true"width="800" height="400"></p>

Actualizar la contraseña del usuario andy.reyes
```
[root@satellite ~]# hammer user update --password redhat123 --login andy.reyes
[Foreman] Username: andy.reyes
[Foreman] Password for andy.reyes:
User [andy.reyes] updated.
```
Validar que ahora acepte la nueva contraseña
```
[root@satellite ~]# hammer auth login basic --username andy.reyes --password redhat
Invalid credentials, continuing with session for 'andy.reyes'.
[root@satellite ~]# hammer auth login basic --username andy.reyes --password redhat123
Successfully logged in as 'andy.reyes'.
[root@satellite ~]# hammer user list
---|---------------|---------------|---------------------------|-------|---------------------|--------------
ID | LOGIN         | NAME          | EMAIL                     | ADMIN | LAST LOGIN          | AUTHORIZED BY
---|---------------|---------------|---------------------------|-------|---------------------|--------------
4  | admin         | Admin User    | root@opennova.pe          | yes   | 2020/08/29 16:38:26 | Internal
8  | andy.reyes    | Andy Reyes    | andy.reyes@opennova.pe    | yes   | 2020/08/29 17:14:23 | Internal
5  | jaime.zamudio | Jaime Zamudio | jaime.zamudio@opennova.pe | yes   | 2020/08/29 02:01:47 | Internal
---|---------------|---------------|---------------------------|-------|---------------------|--------------
```

Borrar el usuario andy.reyes
```
[root@satellite ~]# hammer user delete --login andy.reyes
User [andy.reyes] deleted.
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer user list
---|---------------|---------------|---------------------------|-------|---------------------|--------------
ID | LOGIN         | NAME          | EMAIL                     | ADMIN | LAST LOGIN          | AUTHORIZED BY
---|---------------|---------------|---------------------------|-------|---------------------|--------------
4  | admin         | Admin User    | root@opennova.pe          | yes   | 2020/08/29 16:38:26 | Internal
5  | jaime.zamudio | Jaime Zamudio | jaime.zamudio@opennova.pe | yes   | 2020/08/29 02:01:47 | Internal
---|---------------|---------------|---------------------------|-------|---------------------|--------------
```

# Crear Grupos de usuarios en Satellite por GUI. (Demostrativo)
**Administrar > Grupos de usuario**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat604.png?raw=true"width="800" height="400"></p>

En la pagina de Grupos de usuario darle click al botón **Crear grupos de usuario**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat605.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat606.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat607.png?raw=true"width="800" height="400"></p>

Verificar y editar el grupo de usuarios

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat608_00.png?raw=true"width="800" height="400"></p>

En la opción de **roles** seleccionar la **casilla de Administrar** y darle al botón **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat608_01.png?raw=true"width="800" height="400"></p>

# Crear Grupos de usuario en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear el grupo de usuario dba_admins con los datos que se muestran en la siguiente salida.
```
[root@satellite ~]# hammer user-group create --name dba_admins --organization "Default Organization" --location "Default Location" --admin true --users andy.reyes
User group [dba_admins] created.
```
Listar los grupos de usuario para validar
```
[root@satellite ~]# hammer user-group list
---|-------------|------
ID | NAME        | ADMIN
---|-------------|------
1  | apps_admins | yes
2  | dba_admins  | yes
---|-------------|------

Listar la información del grupo de usuario dba_admins

```
[root@satellite ~]# hammer user-group info --name dba_admins
Id:                   2
Name:                 dba_admins
Admin:                yes
Users:
    andy.reyes
User groups:

External user groups:

Roles:

Created at:           2020/08/29 18:11:53
Updated at:           2020/08/29 18:11:53
```
Listar la información del usuario y verificar que tiene el grupo asociado
```
[root@satellite ~]# hammer user info --login andy.reyes
Id:                    9
Login:                 andy.reyes
Name:                  Andy Reyes
Email:                 andy.reyes@opennova.pe
Admin:                 yes
Last login:            2020/08/29 18:45:40
Authorized by:         Internal
Effective admin:       yes
Locale:                default
Timezone:              default
Description:
Default organization:  Default Organization
Default location:      Default Location
Roles:

User groups:
 1) Usergroup: dba_admins
    Roles:
Inherited User groups:

Created at:            2020/08/29 17:05:52
Updated at:            2020/08/29 18:45:25
```


```
Borrar la ubicación **'San Isidro'**
```
[root@satellite ~]# hammer location delete --name 'San Isidro'
Location deleted.
```
Listar las ubicaciones para validar
```
[root@satellite ~]# hammer location list
---|------------------|------------------|---------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|---------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
---|------------------|------------------|---------------
```

Crear la organización y ubicación eliminadas en los pasos anteriores
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
[root@satellite ~]# hammer location create --name 'San Isidro' --description 'Data Center Level 3'
```
Asignar la ubicación **'San Isidro'** a la organización **Aplicaciones**
```
[root@satellite ~]# hammer organization add-location --help
Usage:
    hammer organization add-location [OPTIONS]

Options:
 --id ID                         Organization ID
 --location LOCATION_NAME        Location name
 --location-id LOCATION_ID
 --location-title LOCATION_TITLE Location title
 --name NAME                     Organization name
 --title TITLE                   Organization title
 -h, --help                      Print help
```
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
15 | Aplicaciones         | Aplicaciones         | Servidores del area de aplicaciones | apps
1  | Default Organization | Default Organization |                                     | Default_Organization
4  | Global Bank          | Global Bank          | Organizacion Principal              | principal
3  | Opennova             | Opennova             |                                     | ON
---|----------------------|----------------------|-------------------------------------|---------------------
```
```
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
14 | San Isidro       | San Isidro       | Data Center Level 3
---|------------------|------------------|--------------------
```
```
[root@satellite ~]# hammer organization add-location --name Aplicaciones --location 'San Isidro'
The location has been associated.
```
```
[root@satellite ~]# hammer organization info --name Aplicaciones | tail -n 10

Locations:
    San Isidro
Created at:             2020/08/28 06:20:53
Updated at:             2020/08/28 06:20:53
Label:                  apps
Description:            Servidores del area de aplicaciones
Red Hat Repository URL: https://cdn.redhat.com
Service Levels:
```

# Crear Roles en Satellite por GUI. (Demostrativo)
**Administrar > Ubicaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat609.png?raw=true"width="800" height="400"></p>

En la pagina de Ubicaciones darle click al boton **Nueva ubicacion**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat610.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat611.png?raw=true"width="800" height="400"></p>

Verificar que la nueva ubicacion se haya creado de manera satisfactoria en la pagina **Ubicaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat612.png?raw=true"width="800" height="400"></p>

Asociar la nueva ubicación Panamá a la organización Global Bank

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat613.png?raw=true"width="800" height="400"></p>

En la pagina de Organizaciones darle click al boton **Editar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat614.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat615.png?raw=true"width="800" height="400"></p>

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat616.png?raw=true"width="800" height="400"></p>

# Crear Roles en Satellite por CLI hammer. (Demostrativo)
Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear la ubicación **'San Isidro'** con la descripción 'Data Center Level 3'
```
[root@satellite ~]# hammer location create --name 'San Isidro' --description 'Data Center Level 3'
Location created.
```
Listar las ubicaciones para validar
```
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
13 | San Isidro       | San Isidro       | Data Center Level 3
---|------------------|------------------|--------------------
```
Borrar la ubicación **'San Isidro'**
```
[root@satellite ~]# hammer location delete --name 'San Isidro'
Location deleted.
```
Listar las ubicaciones para validar
```
[root@satellite ~]# hammer location list
---|------------------|------------------|---------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|---------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
---|------------------|------------------|---------------
```

Crear la organización y ubicación eliminadas en los pasos anteriores
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
[root@satellite ~]# hammer location create --name 'San Isidro' --description 'Data Center Level 3'
```
Asignar la ubicación **'San Isidro'** a la organización **Aplicaciones**
```
[root@satellite ~]# hammer organization add-location --help
Usage:
    hammer organization add-location [OPTIONS]

Options:
 --id ID                         Organization ID
 --location LOCATION_NAME        Location name
 --location-id LOCATION_ID
 --location-title LOCATION_TITLE Location title
 --name NAME                     Organization name
 --title TITLE                   Organization title
 -h, --help                      Print help
```
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
15 | Aplicaciones         | Aplicaciones         | Servidores del area de aplicaciones | apps
1  | Default Organization | Default Organization |                                     | Default_Organization
4  | Global Bank          | Global Bank          | Organizacion Principal              | principal
3  | Opennova             | Opennova             |                                     | ON
---|----------------------|----------------------|-------------------------------------|---------------------
```
```
[root@satellite ~]# hammer location list
---|------------------|------------------|--------------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|--------------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
14 | San Isidro       | San Isidro       | Data Center Level 3
---|------------------|------------------|--------------------
```
```
[root@satellite ~]# hammer organization add-location --name Aplicaciones --location 'San Isidro'
The location has been associated.
```
```
[root@satellite ~]# hammer organization info --name Aplicaciones | tail -n 10

Locations:
    San Isidro
Created at:             2020/08/28 06:20:53
Updated at:             2020/08/28 06:20:53
Label:                  apps
Description:            Servidores del area de aplicaciones
Red Hat Repository URL: https://cdn.redhat.com
Service Levels:
```
# Laboratorio de la Unidad
