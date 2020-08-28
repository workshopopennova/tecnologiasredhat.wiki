<h1>Entendimiento y gestión de organizaciones</h1>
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
<br>- Crear Organizaciones en Satellite por GUI. (Demostrativo)
<br>- Crear Organizaciones en Satellite por CLI hammer. (Demostrativo)
<br>- Crear Ubicaciones en Satellite por GUI. (Demostrativo)
<br>- Crear Ubicaciones en Satellite por CLI hammer. (Demostrativo)
<br>- Laboratorio: Creando Organizaciones y Ubicaciones en Red Hat Satellite por GUI y Hammer
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Crear Organizaciones en Satellite por GUI. (Demostrativo)
La siguiente demostración tiene como finalidad aprender a crear organizaciones por la herramienta gráfica.

**Administrar > Organizaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat500.png?raw=true"width="800" height="400"></p>

En la pagina de Organziaciones darle click al boton **Nueva organización**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat501.png?raw=true"width="800" height="400"></p>

Ingresar los datos como se muestra en la imagen y darle click al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat502.png?raw=true"width="800" height="400"></p>

Verificar que la nueva organización se haya creado de manera satisfactoria en la pagina **Organizaciones**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat503.png?raw=true"width="800" height="400"></p>

# Crear Organizaciones en Satellite por CLI hammer. (Demostrativo)

```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
```
[root@satellite ~]# hammer organization create  --name Aplicaciones --label apps --description 'Servidores del área de aplicaciones'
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
```
[root@satellite ~]# hammer organization delete --name Aplicaciones
[....................................................................................................................................................] [100%]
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

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat508.png?raw=true"width="800" height="400"></p>

# Crear Ubicaciones en Satellite por CLI hammer. (Demostrativo)

```
[root@satellite ~]# hammer auth login basic
[Foreman] Username: admin
[Foreman] Password for admin:
Successfully logged in as 'admin'.
```
```
[root@satellite ~]# hammer location create --name 'San Isidro' --description 'Data Center Level 3'
Location created.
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
```
[root@satellite ~]# hammer location delete --name 'San Isidro'
Location deleted.
[root@satellite ~]# hammer location list
---|------------------|------------------|---------------
ID | TITLE            | NAME             | DESCRIPTION
---|------------------|------------------|---------------
2  | Default Location | Default Location |
6  | Lima             | Lima             | Sede Sucursal
8  | Panamá           | Panamá           | Sede Principal
---|------------------|------------------|---------------
```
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


[root@satellite ~]# hammer organization list
---|----------------------|----------------------|-------------------------------------|---------------------
ID | TITLE                | NAME                 | DESCRIPTION                         | LABEL
---|----------------------|----------------------|-------------------------------------|---------------------
15 | Aplicaciones         | Aplicaciones         | Servidores del area de aplicaciones | apps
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

