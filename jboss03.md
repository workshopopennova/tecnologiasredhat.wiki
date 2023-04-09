<h1>Instalación de instancias standalone</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de implementación de instancias de JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar Red Hat JBoss EAP
<br>- Configurar instancias de JBoss EAP con diferentes metodos
</p>
<p>
<strong>Secciones:</strong>
<br>- Instalación de Jboss a traves del JAR
<br>- Instalación de Red Hat IDM avanzada
</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema Operativo RHEL 7.9</strong>
</p>

<strong><h3>## Requisitos de instalación del servidor Red Hat JBoss</h3></strong>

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