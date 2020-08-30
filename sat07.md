<h1>Registrando Hosts de contenido</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento el procedimiento de registro de host de contenido en Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de los recursos host de contenido en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Registrar un host de contenido de forma manual GUI. (Demostrativo)
<br>- Crear una llave de activación por la GUI . (Demostrativo)
<br>- Registrar un host de contenido por una llave de activación. (Demostrativo)
<br>- Crear una llave de activación por la CLI . (Demostrativo)
<br>- Laboratorio: Registrando host de contenido
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Registrar un host de contenido de forma manual GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a registrar un host de contenido de forma manual por la herramienta gráfica.

**Administrar > Content Host**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat700.png?raw=true"width="800" height="400"></p>

En la pagina de Host de contenido darle click al boton **Registrar host de contenido**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat701.png?raw=true"width="800" height="400"></p>

Los datos que se muestran en las imágenes son los primeros pasos que se tendrán que realizar de manera secuencial en los clientes asignados para poder registrarlos

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat702.png?raw=true"width="800" height="400"></p>

Los siguientes pasos se realizaran posterior al registro de suscripción y al registro del canal respectivo

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat703.png?raw=true"width="800" height="400"></p>

Seguir la secuencia de pasos como se indica a continuación:

```
[root@client01 ~]#  curl --insecure --output katello-ca-consumer-latest.noarch.rpm https://satellite.opennova.pe/pub/katello-ca-consumer-latest.noarch.rpm
```
```
[root@client01 ~]# yum localinstall katello-ca-consumer-latest.noarch.rpm -y
```
```
[root@client01 ~]# subscription-manager register --org="Default_Organization" --environment="Library"
Registering to: satellite.opennova.pe:443/rhsm
Username: admin
Password:
The system has been registered with ID: f3e3aea1-abce-4647-8a02-5533c5062ff5
The registered system name is: client01.opennova.pe
```

Una vez registrado el host de contenido este estará en estado **Unentitled** darle click al enlace del host

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat704.png?raw=true"width="800" height="400"></p>

Se debe modificar el tab de Suscripciones como se muestra en la siguiente imagen para agregarle una suscripción valida.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat705.png?raw=true"width="800" height="400"></p>

Una vez modificado correctamente se deberá visualizar con el estado de **Fully Entitled**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat705_00.png?raw=true"width="800" height="400"></p>

En el tab de Información modificar el contenido como se muestra en la siguiente imagen

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat706.png?raw=true"width="800" height="400"></p>

Luego de esto se podrá visualizar que esta operativo en la columna de Estatus de suscripción

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat707.png?raw=true"width="800" height="400"></p>

Para validar deberemos ejecutar los siguientes comandos en el sistema operativo

```
[root@client01 ~]# subscription-manager list
+-------------------------------------------+
    Installed Product Status
+-------------------------------------------+
Product Name:   Red Hat Enterprise Linux for x86_64
Product ID:     479
Version:        8.2
Arch:           x86_64
Status:         Subscribed
Status Details:
Starts:         04/15/2020
Ends:           04/14/2021
```

Validar los repositorios asociados
```
[root@client01 ~]# subscription-manager repos --list
+----------------------------------------------------------+
    Available Repositories in /etc/yum.repos.d/redhat.repo
+----------------------------------------------------------+
Repo ID:   rhel-8-for-x86_64-appstream-rpms
Repo Name: Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
Repo URL:  https://satellite.opennova.pe/pulp/repos/Default_Organization/Library/content/dist/rhel8/8.2/x86_64/appstream/os
Enabled:   1

Repo ID:   satellite-tools-6.7-for-rhel-8-x86_64-rpms
Repo Name: Red Hat Satellite Tools 6.7 for RHEL 8 x86_64 (RPMs)
Repo URL:  https://satellite.opennova.pe/pulp/repos/Default_Organization/Library/content/dist/layered/rhel8/x86_64/sat-tools/6.7/os
Enabled:   0

Repo ID:   rhel-8-for-x86_64-baseos-rpms
Repo Name: Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
Repo URL:  https://satellite.opennova.pe/pulp/repos/Default_Organization/Library/content/dist/rhel8/8.2/x86_64/baseos/os
Enabled:   1
```

Ahora debemos habilitar el repositorio el repositorio satellite-tools-6.7-for-rhel-8-x86_64-rpms

```
[root@client01 ~]# subscription-manager repos --enable=satellite-tools-6.7-for-rhel-8-x86_64-rpms
[root@client01 ~]# yum repolist
Updating Subscription Management repositories.
repo id                                                      repo name
rhel-8-for-x86_64-appstream-rpms                             Red Hat Enterprise Linux 8 for x86_64 - AppStream (RPMs)
rhel-8-for-x86_64-baseos-rpms                                Red Hat Enterprise Linux 8 for x86_64 - BaseOS (RPMs)
satellite-tools-6.7-for-rhel-8-x86_64-rpms                   Red Hat Satellite Tools 6.7 for RHEL 8 x86_64 (RPMs)
```

Procedemos a instalar las clientes y herramientas de katello 
```
[root@client01 ~]# yum -y install katello-host-tools
[root@client01 ~]# yum -y install katello-host-tools-tracer
[root@client01 ~]# yum -y install katello-agent
```
Instalar paquetes básicos de administración para validar el funcionamiento de los repositorios de sistema operativo

```
yum install -y net-tools bind-utils sos git vim bash-completion
```
Finalmente en la vista de host de contenido podrán verificar que ahora pueden ver tanto: erratas, bugfix y mejoras, así como la cantidad de paquetes disponibles involucrados.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat708.png?raw=true"width="800" height="400"></p>

Para borrar el registro ejecutar la opción Delete Hosts como se muestra en la imagen

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat709.png?raw=true"width="800" height="400"></p>

A nivel de sistema operativo se debe ejecutar los siguientes comandos:
```
[root@client01 ~]# subscription-manager unregister
[root@client01 ~]# subscription-manager clean
[root@client01 ~]# yum clean all
```


# Crear una llave de activación por la GUI . (Demostrativo)

Autenticarse utilizando la herramienta hammer
```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
Crear la organización **Aplicaciones** con etiqueta **apps** y descripción **'Servidores del área de aplicaciones'**
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
12 | Aplicaciones         | Aplicaciones         | Servidores del área de aplicaciones | apps
1  | Default Organization | Default Organization |                                     | Default_Organization
4  | Global Bank          | Global Bank          | Organización Principal              | principal
3  | Opennova             | Opennova             |                                     | ON
---|----------------------|----------------------|-------------------------------------|---------------------
```

Borrar la organización **Aplicaciones**
```
[root@satellite ~]# hammer organization delete --name Aplicaciones
[....................................................................................................................................................] [100%]
```
Listar las organizaciones para validar
```
[root@satellite ~]# hammer organization list
---|----------------------|----------------------|------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION            | LABEL
---|----------------------|----------------------|------------------------|---------------------
1  | Default Organization | Default Organization |                        | Default_Organization
4  | Global Bank          | Global Bank          | Organización Principal | principal
3  | Opennova             | Opennova             |                        | ON
---|----------------------|----------------------|------------------------|---------------------
```

# Crear Ubicaciones en Satellite por GUI. (Demostrativo)
**Administrar > Ubicaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat504.png?raw=true"width="800" height="400"></p>

En la pagina de Ubicaciones darle click al boton **Nueva ubicacion**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat505.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat506.png?raw=true"width="800" height="400"></p>

Verificar que la nueva ubicacion se haya creado de manera satisfactoria en la pagina **Ubicaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat507.png?raw=true"width="800" height="400"></p>

Asociar la nueva ubicación Panamá a la organización Global Bank

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat508.png?raw=true"width="800" height="400"></p>

En la pagina de Organizaciones darle click al boton **Editar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat512.png?raw=true"width="800" height="400"></p>

**Ubicaciones > Panamá y darle click al símbolo de las flechas**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat509.png?raw=true"width="800" height="400"></p>

Luego darle click al botón **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat510.png?raw=true"width="800" height="400"></p>

En la parte superior izquierda en la parte oscura validar que exista la **organización Global Bank** y **la ubicación Panamá**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat511.png?raw=true"width="800" height="400"></p>

# Crear Ubicaciones en Satellite por CLI hammer. (Demostrativo)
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
