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






















STANDALONE :EAP_HOME/standalone/log/server.log
DOMAIN :EAP_HOME/domain/servers/SERVER_NAME/log/server.log


Se pueden ver los logs del sistema usando el CLI con el comando /subsystem=logging/log-file=LOG_FILE_NAME:read-log-file

Por ejemplo, para el caso de nuestro servidor jbossX2
```
[jboss-eap@server02 ~]$ bin/jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 192.168.10.142
[standalone@192.168.10.142:9990 /] /subsystem=logging/log-file=server.log:read-log-file
```

De igual manera, los logs pueden explorarse desde la GUI en la sección RUNTIME > SERVER > LOG FILES > server.log










Se pueden aplicar filtros, como por ejemplo, si deseamos ver las primeras 4 lineas del server.log
/subsystem=logging/log-file=server.log:read-log-file(lines=5,tail=false)

El registro de recolección de basura registra toda la actividad de recolección de basura en archivos de registro de texto sin formato. Estos archivos de registro pueden ser útiles para fines de diagnóstico. El registro de recolección de elementos no utilizados está habilitado de forma predeterminada para un servidor independiente JBoss EAP en todas las configuraciones admitidas, excepto el kit de desarrollo IBM Java.

La ubicación del registro de recolección de elementos no utilizados es EAP_HOME/standalone/log/gc.log.DIGIT.current. Los registros de recolección de basura están limitados a 3 MB cada uno y se rotan hasta cinco archivos.


<br><strong>Log Handlers</strong>
<br>Los controladores de registro (Log Handlers) definen cómo se registran los mensajes de registro capturados. Los tipos de controladores de registro disponibles son consola, archivo, periódico, tamaño, tamaño periódico, syslog, personalizado y asíncrono.

<br><strong>Console</strong>
<br>Un controlador de registro de la consola escribe mensajes de registro en el flujo de salida estándar o error estándar del sistema operativo. Estos mensajes se muestran cuando JBoss EAP se ejecuta desde una línea de comandos. Los mensajes de un controlador de registro de la consola no se guardan a menos que el sistema operativo esté configurado para capturar la salida estándar o el flujo de error estándar.

<br><strong>File</strong>
<br>Un controlador de registro de archivos escribe mensajes de registro en un archivo especificado.

<br><strong>Periodic</strong>
<br>Un controlador de registro periódico escribe mensajes de registro en un archivo con nombre hasta que transcurre un período de tiempo específico. Una vez que ha transcurrido el período de tiempo, se cambia el nombre del archivo agregando la marca de tiempo especificada y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original.

<br><strong>Size</strong>
<br>Un controlador de registro de tamaño escribe mensajes de registro en un archivo con nombre hasta que el archivo alcanza un tamaño especificado. Cuando el archivo alcanza un tamaño específico, se le cambia el nombre con un sufijo numérico y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original. Cada controlador de registro de tamaño debe especificar el número máximo de archivos que se mantendrán de esta manera.

<br><strong>Periodic Size</strong>
<br>Un controlador de registro de tamaño periódico escribe mensajes de registro en un archivo con nombre hasta que el archivo alcanza el tamaño especificado o ha transcurrido el período de tiempo especificado. Luego, se cambia el nombre del archivo y el controlador continúa escribiendo en un archivo de registro recién creado con el nombre original.

Esta es una combinación de los controladores de registro periódicos y de tamaño y admite sus atributos combinados.

<br><strong>Syslog</strong>
<br>Se puede usar un controlador de syslog para enviar mensajes a un servidor de registro remoto. Esto permite que múltiples aplicaciones envíen sus mensajes de registro al mismo servidor, donde todos pueden analizarse juntos.

<br><strong>Custom</strong>
<br>Un controlador de registro personalizado le permite configurar nuevos tipos de controladores de registro que se han implementado. Un controlador personalizado debe implementarse como una clase de Java que se extiende java.util.logging.Handlery está contenida en un módulo. También puede usar un agregador Log4J como controlador de registro personalizado.

<br><strong>Async</strong>
<br>Un controlador de registro asíncrono es un controlador de registro contenedor que proporciona un comportamiento asíncrono para uno o más controladores de registro. Esto es útil para los controladores de registro que pueden tener una latencia alta u otros problemas de rendimiento, como escribir un archivo de registro en un sistema de archivos de red.


Podemos revisar los handlers disponibles en la sección CONFIGURATION > SUBSYSTEMS > LOGGING > CONFIGURATION > VIEW

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss29.png?raw=true"></p>

Luego ingresar a la sección de HANDLER

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss30.png?raw=true"></p>

Vemos los detalles del console-handler que es un handler activado por default en el sistema

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss31.png?raw=true"></p>

```
[standalone@192.168.10.142:9990 /] /subsystem=logging/console-handler=CONSOLE:read-resource
{
    "outcome" => "success",
    "result" => {
        "autoflush" => true,
        "enabled" => true,
        "encoding" => undefined,
        "filter" => undefined,
        "filter-spec" => undefined,
        "formatter" => "%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n",
        "level" => "INFO",
        "name" => "CONSOLE",
        "named-formatter" => "COLOR-PATTERN",
        "target" => "System.out"
    }
}
```

Vamos a crear un SIZE HANDLER ingresando a la seccion CONFIGURATION > SUBSYSTEMS > LOGGING > CONFIGURATION > VIEW --> HANDLER > SIZE HANDLER

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss32.png?raw=true"></p>

Agregamos un nuevo handler

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss33.png?raw=true"></p>

Ingresamos los siguientes datos

<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss34.png?raw=true"></p>

Verificamos la creación del log en el sistema operativo
```
[jboss-eap@server02 ~]$ ll /opt/jboss-eap/standalone/log/
total 240
-rw-r--r--. 1 jboss-eap jboss-eap      0 Apr 10 14:41 audit.log
-rw-r--r--. 1 jboss-eap jboss-eap   3131 Apr 11 18:22 backupgc.log.current
-rw-r--r--. 1 jboss-eap jboss-eap   2103 Apr 21 21:25 gc.log.0.current
-rw-r--r--. 1 jboss-eap jboss-eap      0 Apr 21 22:12 production-server.log
-rw-r--r--. 1 jboss-eap jboss-eap  49033 Apr 21 21:02 server.log
-rw-r--r--. 1 jboss-eap jboss-eap 166445 Apr 10 23:08 server.log.2023-04-10
-rw-r--r--. 1 jboss-eap jboss-eap  18028 Apr 11 18:22 server.log.2023-04-11
```

Verificamos los detalles del handler con
```
[standalone@192.168.10.142:9990 /] /subsystem=logging/size-rotating-file-handler=FILE_BY_SIZE:read-resource
{
    "outcome" => "success",
    "result" => {
        "append" => true,
        "autoflush" => true,
        "enabled" => true,
        "encoding" => undefined,
        "file" => {
            "relative-to" => "jboss.server.log.dir",
            "path" => "production-server.log"
        },
        "filter" => undefined,
        "filter-spec" => undefined,
        "formatter" => "%d{HH:mm:ss,SSS} %-5p [%c] (%t) %s%e%n",
        "level" => "INFO",
        "max-backup-index" => 1,
        "name" => "FILE_BY_SIZE",
        "named-formatter" => undefined,
        "rotate-on-boot" => false,
        "rotate-size" => "2m",
        "suffix" => undefined
    }
}
```

Desde el CLI creamos un ASYNC HANDLER como sub-handler del FILE_BY_SIZE
```