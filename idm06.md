<h1>Definición de reglas de acceso</h1>

<p>
<strong>Meta:</strong>
<br>Administrar los permisos a los sistemas a través de reglas de acceso a recursos.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Crear reglas de acceso
<br>- Aplicar reglas de acceso
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Crear reglas sudo</strong>
<br><strong>- Crear grupos de reglas sudo</strong>
<br><strong>- Configurar registros especiales</strong>
<br><strong>- Configurar zonas DNS</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema IDM instalado</strong>

<h3><br><strong>## Crear reglas sudo</strong></h3>
En ambientes donde varios usuarios usan uno o más sistemas Linux, es necesario otorgar distintos permisos o privilegios para que estos puedan hacer uso de comandos propios del usuario administrador 'root'. Totalmente fuera de lugar e impensable es 'entregar' la contraseña de root para que los usuarios puedan hacer uso de los programas propios de sus funciones pero que son propiedad de 'root'. Por otro lado, hacer uso del comando su tampoco es práctico porque es lo mismo, necesitan la contraseña de root, asi que la mejor alternativa es hacer uso de sudo.

SUDO permite implementar un control de acceso altamente granulado de que usuarios ejecutan que comandos. Si un usuario normal desea ejecutar un comando de root (o de cualquier otro usuario), sudo verifica en su lista de permisos y si está permitido la ejecución de ese comando para ese usuario, entonces sudo se encarga de ejecutarlo. Es decir, sudo es un programa que basado en una lista de control (/etc/sudoers) permite (o no) la ejecución al usuario que lo invocó sobre un determinado programa propiedad de otro usuario, generalmente del administrador del sistema 'root'.

Para entender el concepto de SUDO con el usuario root creamos un usuario nuevo
<br>`# `
<br>`# useradd andy `
<br>`# passwd andy`

Cambiamos al usuario nuevo y creamos algunos archivos
<br>`# su - andy`
<br>`# touch a b`

Ahora intentamos cambiar el usuario de un archivo
<br>'# chown named a'

Ahora intentamos cambiar el grupo de un archivo
<br>'# chgrp named b'



<br>`# dig +short client.opennovalabs.net`


<strong>RETO: Usando lo aprendido cree un dominio `minombre.net` con registros reservados para 100 servidores, intente automatizar el proceso</strong>

<p><br><a href="idm">volver</a></p>


