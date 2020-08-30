<h1>Visualización de despliegue de capsula</h1>

<p>
<strong>Meta:</strong>
<br>Conocer la capsula de Red Hat Satellite
</p>
<p>
<strong>Objetivos:</strong>
<br>- Visualizar el despliegue de la capsula
</p>


<h3><br><strong>## Conociendo la capsula de Satellite</strong></h3>

Red Satellite Capsule Server es un componente de Satellite que proporciona servicios federados para descubrir, aprovisionar y configurar hosts fuera del Satellite Server primario. Un Satellite Capsule Server ofrece las siguientes funcionalidades:

<br>Las funcionalidades de Pulp Server y Nodo de contenido, incluyen:
<br>- Sincronización de repositorio
<br>- Entrega de contenido
<br>Las funcionalidades de Red Hat Satellite Provisioning Smart Proxy, incluyen:
<br>- DHCP, incluidos los servidores ISC DHCP y MS DHCP
<br>- DNS, incluidos los servidores Bind y MS DNS
<br>- Cualquier servidor TFTP basado en UNIX
<br>- Servidores Puppet Master a partir de 0.24
<br>- Puppet CA administra firma y limpieza de certificado
<br>- Baseboard Management Controller (BMC) para administración de energía

Satellite Capsule Server es un medio para escalar la instalación de Satellite. Las organizaciones pueden crear varias Capsule en diferentes sitios geográficos en donde se localicen los centros de datos. Su administración se centraliza a través de Satellite Server. Cuando un usuario de Satellite promueve contenido a un entorno de producción, Satellite Server enviará el contenido desde el Satellite Server a cada uno de los Satellite Capsule Server. Los sistemas host extraen el contenido y la configuración de los Satellite Capsule Server en su sitio y no desde el Satellite Server central.

Al crear varios Satellite Capsule Server: disminuirá la carga en el servidor central, aumentará la redundancia y reducirá el uso de ancho de banda.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1201.png?raw=true"></p>

A continuación el instructor demostrara la instalación de una capsula desde certo en un sistema operativo nuevo





<p><br><a href="sat">volver</a></p>
