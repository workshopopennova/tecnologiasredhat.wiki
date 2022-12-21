<h1>Día 01: Introducción a Red Hat JBoss</h1>

<p>
<strong>Meta:</strong>
<br>Entender el sistema Red Hat Jboss.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Conocer la solución Red Hat JBoss
</p>

<h3><strong>Productos Red Hat JBoss</strong></h3>
Teoria de los productos JBoss

<h3><strong>JBoss Enterprise Application Platform</strong></h3>
Teoria de Jboss EAP

<h3><strong>Instalacion basica de instancias de JBoss EAP</strong></h3>
<p>JBoss EAP se puede ejecutar en varios modos, pero el modo de servidor independiente (standalone) es solo eso: una única instancia de JBoss que se puede usar para implementar y administrar aplicaciones Java a través de la consola proporcionada o la CLI o GUI. En su mayor parte, JBoss EAP puede ejecutarse correctamente desde el primer momento, pero podemos configurar aún más el acceso modificando cualquiera de los archivos de configuración del servidor independiente proporcionados.</p>


<h3><strong>Instalación de Jboss EAP 6.4 con .jar </strong></h3>
Para instalar la primera instancia de JBoss usaremos el instalador dentro de un recurso ftp, para descargar desde el terminal de Linux cualquier archivo usamos el comando de preferencia desde la carpeta tmp
   
```
# cd /tmp
# wget ftp://192.168.10.120/jboss/<archivo>
```

Como requisito de instalacion debemos validar que estemos logueados como jboss-eap
```
# whoami
```

En caso no contar con la JVM, debemos instalarla con los comandos
```
# java -version
# sudo yum search jdk
# sudo yum install <paquete>
# java -version
```

Por documentacion de JBoss en https://access.redhat.com/articles/111663 la instancia en version 6.4 utiliza jdk version 1.7. procedemos a instalarla y verificar su disponibilidad
```
# sudo yum install java-1.7.0-openjdk.x86_64
# java -version
```

En caso de contar con mas de una version de java, seleccionar la version default a 1.7 con el comando
```
# sudo /usr/sbin/alternatives --config java
```

Descargamos el instalador de jboss 6.4 en formato .jar
```
# cd /tmp
# wget ftp://192.168.10.120/jboss/jboss-eap-6.4.0-installer.jar
```

Ejecutamos la instalación con parámetros default con excepción del password de admin por Passw0rd$
```
# java -jar jboss-eap-6.4.0-installer.jar
```

En un terminal iniciar el servicio con el script
```
# /opt/jboss-eap/EAP-6.4.0/bin/standalone.sh
```
Mientras el terminal este abierto, la instancia estará activa

En otro terminal validar los procesos java en LISTEN y los puertos que abren
```
# netstat -antup | grep LISTEN
```

Abrir los puertos 9990 9999 y 8080
```
# sudo firewall-cmd --permanent --add-port=9990/tcp
# sudo firewall-cmd --permanent --add-port=9999/tcp
# sudo firewall-cmd --permanent --add-port=8080/tcp
# sudo firewall-cmd --reload
```

Abrir el navegador web e ingresar a la url http://localhost:8080

Abrir el navegador web e ingresar a la consola con el usuario admin a http://localhost:9990 
En la pestaña RUNTINE, buscar la sección JVM

Regresar al terminal donde se ejecutó el inicio de la instancia y cancelarla con CTRL+C

<h3><strong>Laboratorio 01</strong></h3>
Con lo aprendido en clase, despliegue, inicie, valide y detenga una instancia de JBoss EAP 6.4

<h3><strong>Instalación de Jboss EAP 7.4 con .jar </strong></h3>
Con la instancia de JBoss 6.4 cancelada, intente instalar una instancia de JBoss 7.4 en el mismo servidor

Descargar en /tmp el instalador de Jboss 7.4 en formato .jar
```
# cd /tmp
# wget ftp://192.168.10.120/jboss/jboss-eap-7.4.0-installer.jar
```

Ejecutamos la instalación con parámetros default con excepción del password de admin por Passw0rd$
```
# java -jar jboss-eap-7.4.0-installer.jar
```

Es probable que la instalación no inicie por errores en la JVM, la documentación en https://access.redhat.com/articles/2026253 indica que la versión de EAP 7.4 requiere el JDK 1.8, procedemos a instalarlo
```
# java -version
# sudo sudo yum install java-1.8.0-openjdk.x86_64
# sudo /usr/sbin/alternatives --config java
# java -version
```

Ejecutar la instalacion con parametros default con excepcion del password de admin por Passw0rd$
```
# java -jar jboss-eap-7.4.0-installer.jar
```

Para iniciar la instancia de JBoss 7.4 ejecutamos en un terminal
```
# /opt/jboss-eap/EAP-7.4.0/bin/standalone.sh
```

Ingresar al navegador http://localhost:8080

Ingresar al navegador http://localhost:9990

Ingresar a la seccion RUNTINE > Desktop > status y validar el JVM

Regresar al terminal donde se ejecutó el inicio de la instancia y cancelarla con CTRL+C

<h3><strong>Laboratorio 02</strong></h3>
Con lo aprendido en clase, despliegue, inicie, valide y detenga una instancia de JBoss EAP 7.4



<h3><strong>Laboratorio 03</strong></h3>
<br>Con lo aprendido en clase descarge desde el servidor ftp el paquete java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64.rpm
<br>Instale el paquete java-1.8.0-ibm-1.8.0.7.20-1jpp.1.el7.x86_64.rpm
<br>Configure el java de IBM como java default
<br>Inicie, valide y detenga una instancia de JBoss EAP 6.4
<br>Inicie, valide y detenga una instancia de JBoss EAP 7.4
<br>Modifique su script de inicio para ambas instancias de *****/bin/standalone.sh a *****/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0 para que acepte conexiones desde cualquier interface, no solo localhost



<p><br><a href="idm">volver</a></p>
