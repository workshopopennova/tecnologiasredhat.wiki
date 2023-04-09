<h1>Despliegue de aplicaciones</h1>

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

<strong><h3>## Implementar aplicaciones via CLI</h3></strong>

Para desplegar aplicaciones aplicaciones via cli, primero descargamos un proyecto en formato WAR a nuestro servidor jbossX2

[jboss-eap@jboss82 ~]$ cd /tmp
[jboss-eap@jboss82 tmp]$ wget ftp://192.168.100.203/jboss/sample.war
100%[===========================================>] 4,606       --.-K/s   in 0s
[jboss-eap@jboss82 tmp]$ cd



La documentación de Red Hat sobre los productos JBoss, sugiere cumplir los siguientes requisitos alineado a las buenas practicas de implementación

<br>- Servidor RHEL con una instalación orientada a servicios
<br>- Descargar el ultimo instalador de JBoss disponible con sus respectivos parches acumulativos
<br>- Implementar la versión de Java compatible con la version de JBoss EAP disponible
<br>- Reservar un usuario no-root dedicado al servicio jboss
<br>- Mantener las buenas practicas de seguridad(no desactivar firewall o selinux, no usar chmod 777, etc)


<h3><strong>Laboratorio 03</strong></h3>
<br>En su sistema jbossX2 donde X es su numero de alumno:
<br>- Actualice los parametros Xms y Xmx manipulando el archivo .CONF respectivo
<br>- Agrege 3 parametros en el system properties via GUI
<br>- Agrege 3 parametros en el system properties via CLI
<br>- Reinicie su sistema y verifique que todas sus configuraciones son persistentes
<br>


<p><br><a href="idm">volver</a></p>