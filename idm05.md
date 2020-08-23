<h1>Creación de registros en el DNS de IDM</h1>

<p>
<strong>Meta:</strong>
<br>Administrar el servicio DNS en el IDM.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Crear registros DNS
<br>- Integrar la plataforma a un DNS externo
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Configurar forwarders</strong>
<br><strong>- Creación de un usuario vía CLI</strong>
<br><strong>- Creación de un grupo de usuarios vía GUI</strong>
<br><strong>- Creación de un grupo de usuarios vía CLI</strong>
<br><strong>- Gestión por Rest APIs</strong>


</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema IDM instalado</strong>

<h3><br><strong>## Configurar forwarders</strong></h3>

La resolución de DNS se realiza a través del servidor IDM pero solo dentro de nuestro dominio registrado, existen registros DNS de acceso externo publico que deben ser resueltos, en este caso se requiere enviar estas peticiones a un servidor externo, aquí es importante la configuración de forwarders, para iniciar este procedimiento nos logueamos en la plataforma
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm501.png?raw=true"></p>

Ingresamos a la sección de Servicios de Red y la configuración DNS
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm502.png?raw=true"></p>

Seleccionamos el único servidor DNS configurado
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm503.png?raw=true"></p>

Con el botón AGREGAR, ingresamos un nuevo registro de forwarder para la resolución de registros externos a nuestro dominio
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm504.png?raw=true"></p>

Finalizamos la configuración con el botón GUARDAR
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm505.png?raw=true"></p>

<h3><br><strong>## Creación de registros DNS</strong></h3>
Para crear registros nuevos en la zona DNS que se implemento durante el proceso de instalación ingresamos a la sección de Servicios de Red y Zonas DNS
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm506.png?raw=true"></p>

Seleccionamos la zona DNS creada en el proceso de instalación
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm507.png?raw=true"></p>

Le damos click al botón AGREGAR
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm508.png?raw=true"></p>

Ingresamos los datos del nuevo registro, es importante seleccionar el check de registro inverso para que se cree el registro de IP a Nombre adicional al de Nombre a IP
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm509.png?raw=true"></p>

Para validar la resolución del registro DNS ingresamos al servidor con el DNS server configurado, primero nos aseguramos que el archivo de configuración `/etc/sysconfig/network-scripts/ifcfg-ens***` tenga el DNS con nuestro servidor. Luego usamos el comando DIG o NSLOOKUP para validar la resolución
<br>`# dig +short satellite.domain01.net`
<br>`# nslookup satellite.domain01.net`

Este procedimiento puede realizarse tambien con la linea de comandos:
<br>`# kinit admin@DOMAIN01.NET`
<br>`# ipa dnsrecord-add domain01.net client --a-rec 192.168.0.181`
<br>`# ipa dnsrecord-add 0.168.192.in-addr.arpa. 181 --ptr-rec client.domain01.net.`
<br>`# dig +short client.domain01.net`
<br>`# nslookup client.domain01.net`

<strong>Con lo aprendido cree un registro DNS `mail` que redireccione a la IP `192.168.0.120`</strong>

<h3><br><strong>## Configurar registros especiales</strong></h3>

Algunos registros DNS son de tipo especial, estos permiten publicar servicios especificos, en el siguiente ejemplo crearemos un registro de dominio de correo que redireccione los correos a un servidor SMTP

Le damos click al botón AGREGAR
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm508.png?raw=true"></p>

Ingresamos los datos del registro MX
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm510.png?raw=true"></p>

Para validar la resolución del registro de correo usamos
<br>`# nslookup`
<br>`# > set q=mx`
<br>`# > domain01.net`

También podemos usar
<br>`# dig domain01.net MX`



















`# kinit admin@DOMAIN01.NET`

Luego podemos crear un usuario con el domando

`# ipa user-add juan.reyes --first=Juan --last=Reyes`

Para setear la contraseña usamos

`# ipa passwd juan.reyes`

Otra opción de creación es la contraseña aleatoria con el comando

`# ipa user-add jamie.zamudio --first=Jaime --last=Zamudio --random`

<br><strong>Reto: con lo aprendido en esta sección y sus conocimientos de sistemas Linux, intente crear los siguientes usuarios en un procedimiento automatizado</strong>
<br>Juan,Perez
<br>Pedro,Rodriguez
<br>Maria,Gomez
<br>Luis,Fernandez
<br>Andy,Lopez
<br>Jorge,Diaz
<br>Mario,Martinez
<br>Esteban,Perez
<br>Jose,Garcia
<br>Jorge,Sanchez
<br>Jaime,Romero
<br>Edgar,Sosa
<br>Julio,Torres
<br>Victor,Alvarez
<br>Paul,Ruiz
<br>Renzo,Ramirez
<br>Carlos,Flores
<br>Pedro,Benitez
<br>Rosa,Acosta
<br>

<h3><br><strong>## Creación de un grupo de usuarios vía GUI</strong></h3>

El proceso de creación de un grupo y asignación de usuarios en ese grupo inicia con la creación de un usuario ingresando a la sección IDENTIDAD > GRUPOS y el botón de AGREGAR
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm405.png?raw=true"></p>

Ingresamos un nombre para el grupo y una descripcion
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm406.png?raw=true"></p>

Verificamos la creación del grupo y hacemos click sobre el nombre para editar sus integrantes
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm407.png?raw=true"></p>

Con el botón AGREGAR modificamos la lista de integrantes
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm408.png?raw=true"></p>

En la lista de usuarios, desplazamos algunos usuarios a la zona derecha para integrarlo al grupo
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm409.png?raw=true"></p>

Finalmente aceptamos los cambios
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm410.png?raw=true"></p>

<h3><br><strong>## Creación de un grupo de usuarios vía CLI</strong></h3>

El proceso de creación de un grupo se realiza con los siguientes comandos

`# ipa group-add redes --desc="Administradores de Red"`

Para agregar uno o mas usuarios al grupo usamos

`# ipa group-add-member redes --users=luis.fernandez --users=pedro.benitez`

Para remover uno o mas usuarios al grupo usamos

`# ipa group-remove-member redes --users=luis.fernandez --users=pedro.benitez`
