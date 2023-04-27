<h1>Control de acceso basado en roles</h1>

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


<strong><h3>## Activando RBAC</h3></strong>

Antes de realizar cualquier operación, hacemos un respaldo temporal de nuestra instancia de jboss
```
[jboss-eap@server02 ~]$ tar -czvf standalone_bk01.tar.gz standalone/
```

De forma predeterminada, JBoss trabajo con el método de acceso SIMPLE y no RBAC, incluso podemos ingresar con el usuario admin y vemos que por default el usuario admin o cualquier otro usuario tiene el rol de super user, validamos el rol del usuario admin
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss75.png?raw=true"></p>

Creamos un usuario personal desde el terminal del servidor jbossX2
```
[jboss-eap@server02 ~]$ bin/add-user.sh

What type of user do you wish to add?
 a) Management User (mgmt-users.properties)
 b) Application User (application-users.properties)
(a): a

Enter the details of the new user to add.
Using realm 'ManagementRealm' as discovered from the existing property files.
Username : andy
Password recommendations are listed below. To modify these restrictions edit the add-user.properties configuration file.
 - The password should be different from the username
 - The password should not be one of the following restricted values {root, admin, administrator}
 - The password should contain at least 8 characters, 1 alphabetic character(s), 1 digit(s), 1 non-alphanumeric symbol(s)
Password :
Re-enter Password :
What groups do you want this user to belong to? (Please enter a comma separated list, or leave blank for none)[  ]:
About to add user 'andy' for realm 'ManagementRealm'
Is this correct yes/no? yes
Added user 'andy' to file '/opt/jboss-eap/standalone/configuration/mgmt-users.properties'
Added user 'andy' to file '/opt/jboss-eap/domain/configuration/mgmt-users.properties'
Added user 'andy' with groups  to file '/opt/jboss-eap/standalone/configuration/mgmt-groups.properties'
Added user 'andy' with groups  to file '/opt/jboss-eap/domain/configuration/mgmt-groups.properties'
Is this new user going to be used for one AS process to connect to another AS process?
e.g. for a slave host controller connecting to the master or for a Remoting connection for server to server Jakarta Enterprise Beans calls.
yes/no? yes
To represent the user add the following to the server-identities definition <secret value="WWFjaGF5MTIzJA==" />
```

Abrimos un nuevo navegador, de preferencia en modo incognito o privado con el usuario nuevo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss76.png?raw=true"></p>

Observamos que tanto el usuario admin como el personal cuentan con el rol de superadmin, no es posible establecer permisos o roles especificos en este modo SIMPLE, para ello podemos activar o desactivar el modo RBAC que permita especificar estos usuarios y los roles asociados, para ello primero definimos la tabla de roles

<br><strong>Monitor</strong>
<br>Los usuarios del rol de Monitor tienen la menor cantidad de permisos y solo pueden leer la configuración actual y el estado del servidor. Este rol está destinado a usuarios que necesitan realizar un seguimiento e informar sobre el rendimiento del servidor.
Los monitores no pueden modificar la configuración del servidor ni acceder a operaciones o datos confidenciales.
<br>
<br><strong>Operador</strong>
<br>El rol de Operador amplía el rol de Monitor al agregar la capacidad de modificar el estado de tiempo de ejecución del servidor. Esto significa que los operadores pueden volver a cargar y apagar el servidor, así como pausar y reanudar los destinos JMS. El rol de Operador es ideal para los usuarios que son responsables de los hosts físicos o virtuales del servidor de aplicaciones para que puedan asegurarse de que los servidores se puedan apagar y reiniciar correctamente cuando sea necesario.
Los operadores no pueden modificar la configuración del servidor ni acceder a operaciones o datos confidenciales.
<br>
<br><strong>mantenedor</strong>
<br>El rol de Mantenedor tiene acceso para ver y modificar el estado del tiempo de ejecución y toda la configuración, excepto las operaciones y los datos confidenciales. El rol de Mantenedor es el rol de propósito general que no tiene acceso a datos confidenciales y operaciones. El rol de Mantenedor permite otorgar a los usuarios acceso casi completo para administrar el servidor sin darles acceso a contraseñas y otra información confidencial.
Los mantenedores no pueden acceder a datos u operaciones confidenciales.
<br>
<br><strong>Administrador</strong>
<br>El rol de administrador tiene acceso sin restricciones a todos los recursos y operaciones en el servidor excepto el sistema de registro de auditoría. El administrador es el único rol (excepto Superusuario) que tiene acceso a operaciones y datos confidenciales. Este rol también puede configurar el sistema de control de acceso. La función de administrador solo se requiere cuando se manejan datos confidenciales o se configuran usuarios y funciones.
Los administradores no pueden acceder al sistema de registro de auditoría y no pueden cambiar ellos mismos al rol de Auditor o Superusuario.
<br>
<br><strong>superusuario</strong>
<br>El rol de superusuario no tiene restricciones y tiene acceso completo a todos los recursos y operaciones del servidor, incluido el sistema de registro de auditoría. Este rol es equivalente a los usuarios administradores de versiones anteriores de JBoss EAP 6 (6.0 y 6.1). Si RBAC está deshabilitado, todos los usuarios de administración tienen permisos equivalentes a la función de superusuario.
<br>
<br><strong>Implementador</strong>
<br>La función Implementador tiene los mismos permisos que el Monitor, pero puede modificar la configuración y el estado de las implementaciones y cualquier otro tipo de recurso habilitado como recurso de aplicación.
<br>
<br><strong>Auditor</strong>
<br>El rol de Auditor tiene todos los permisos del rol de Monitor y también puede ver (pero no modificar) datos confidenciales y tiene acceso total al sistema de registro de auditoría. El rol de Auditor es el único rol además de SuperUser que puede acceder al sistema de registro de auditoría.

Utilizando el jboss-cli activamos el modo RBAC
```
[standalone@192.168.10.142:9990 /] /core-service=management/access=authorization:write-attribute(name=provider, value=rbac)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.10.142:9990 /] reload
```

Si regresamos al GUI vemos que perdimos administrabilidad, eso es porque el usuario admin en el modo RBAC no tiene un rol definido
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss77.png?raw=true"></p>

Regresamos al jboss-cli y regresamos el modo a SIMPLE
```
[standalone@192.168.10.142:9990 /] /core-service=management/access=authorization:write-attribute(name=provider, value=simple)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.10.142:9990 /] reload
```

Ahora que recuperamos administrabilidad, vamos a la sección ACCESS CONTROL
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss78.png?raw=true"></p>

Creamos el usuario admin con el rol de superuser
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss79.png?raw=true"></p>

Cambien podemos crear el usuario personal con un rol diferente
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss80.png?raw=true"></p>

Con al menos el usuario admin definido como RBAC, volvemos a activar el RBAC con el jboss-cli
```
[standalone@192.168.10.142:9990 /] /core-service=management/access=authorization:write-attribute(name=provider, value=rbac)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.10.142:9990 /] reload
```

Abrimos un nuevo navegador, de preferencia en modo incógnito para el usuario admin, vemos la diferencia del usuario admin
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss81.png?raw=true"></p>

De la misma manera vemos el detalle del usuario personal, por su rol de monitor, tiene menos opciones que el superuser admin
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss82.png?raw=true"></p>

Desde este punto el comando add-user.sh solo servira para crear usuarios que no son utilizables por la GUI, por ejemplo, creamos un usuario personal nuevo
```
[jboss-eap@server02 ~]$ bin/add-user.sh

What type of user do you wish to add?
 a) Management User (mgmt-users.properties)
 b) Application User (application-users.properties)
(a): a

Enter the details of the new user to add.
Using realm 'ManagementRealm' as discovered from the existing property files.
Username : juan
Password recommendations are listed below. To modify these restrictions edit the add-user.properties configuration file.
 - The password should be different from the username
 - The password should not be one of the following restricted values {root, admin, administrator}
 - The password should contain at least 8 characters, 1 alphabetic character(s), 1 digit(s), 1 non-alphanumeric symbol(s)
Password :
Re-enter Password :
What groups do you want this user to belong to? (Please enter a comma separated list, or leave blank for none)[  ]:
About to add user 'juan' for realm 'ManagementRealm'
Is this correct yes/no? yes
Added user 'juan' to file '/opt/jboss-eap/standalone/configuration/mgmt-users.properties'
Added user 'juan' to file '/opt/jboss-eap/domain/configuration/mgmt-users.properties'
Added user 'juan' with groups  to file '/opt/jboss-eap/standalone/configuration/mgmt-groups.properties'
Added user 'juan' with groups  to file '/opt/jboss-eap/domain/configuration/mgmt-groups.properties'
Is this new user going to be used for one AS process to connect to another AS process?
e.g. for a slave host controller connecting to the master or for a Remoting connection for server to server Jakarta Enterprise Beans calls.
yes/no? yes
To represent the user add the following to the server-identities definition <secret value="WWFjaGF5MTIzJA==" />
```

Luego vamos al gui e intentamos loguearnos con el usuario personal nuevo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss77.png?raw=true"></p>

Necesariamente debemos loguearnos con un usuario con el rol permitido que pueda asignar un nuevo rol al usuario personal nuevo.
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss83.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss84.png?raw=true"></p>

<strong><h3>## Ingreación con LDAP</h3></strong>
Antes de realizar la integracion con ldap, nos aseguramos de desactivar la funcionalidad de RBAC
```
[standalone@192.168.10.142:9990 /] /core-service=management/access=authorization:write-attribute(name=provider, value=simple)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@192.168.10.142:9990 /] reload
```

Como accion de respaldo, copiamos el archivo standalone.xml en un carchivo de respaldo
```
[jboss-eap@jboss82 configuration]$ cp standalone.xml standalone.xml.bk001
```

Ahora procedemos a integrar su servidor jbossX2 en la plataforma IDM del curso, para ello apoyese en la siguiente tabla de contraseñas de un solo uso
| server| clave | 
| --- | --- |
| jboss11| clave | 
| jboss12| clave | 
| jboss13| clave | 
| jboss14| clave | 
| jboss15| clave | 
| jboss16| clave | 
| jboss17| clave | 
| jboss18| 8OrdCoGezKQwelui6JE6edQ | 






