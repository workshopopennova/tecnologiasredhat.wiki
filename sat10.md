<h1>Gestión de Vistas</h1>

<p>
<strong>Meta:</strong>
<br>Conocer las vistas de recursos de Satellite
</p>
<p>
<strong>Objetivos:</strong>
<br>- Registrar una vista nueva dentro de un entorno customizado

</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de vistas
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Crear un nuevo entorno</strong>
<br><strong>- Crear y publicar una vista en el entorno</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>

<h3><br><strong>## Crear un nuevo entorno</strong></h3>
Para crear un nuevo entorno, nos dirigimos a la seccion Content > Lifecycle Environments  y le damos crear un nuevo entorno
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1001.png?raw=true"></p>

Nombremos el entorno nuevo entorno personal
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1002.png?raw=true"></p>

<br><h3><strong>## Crear y publicar una vista en el entorno</strong></h3>

Ahora que tenemos un nuevo entorno, podemos crear una nueva vista en la seccion Content > Content Views 
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1003.png?raw=true"></p>

Nombramos la vista nueva
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1004.png?raw=true"></p>

En el vista nueva, seleccionamos el repositorio Base del canal de RHEL8 para incluirlo
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1005.png?raw=true"></p>

Ahora podemos publicar la vista
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1006.png?raw=true"></p>

Guardamos la version 1 de nuestra vista
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1007.png?raw=true"></p>

Cuando termine de publicar, con le damos click al boton promover
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1008.png?raw=true"></p>

Ahora le damos check a nuestro entorno para que la vista sea promovida en ella
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1009.png?raw=true"></p>

Podemos ingresar a la seccion de Hosts > Todos los hosts y editar las propiedades del host
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1010.png?raw=true"></p>

Editamos las propiedades para que este host pertenesca a nuestro entorno y vista customizada
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1011.png?raw=true"></p>

Ahora regresamos a la vista de contenidos y los recursos empezaran a registrarse en el entorno a medida que sean registrados y puedas ser enviados a futuros reportes

<h3><strong>## Ejercicio propuesto 01</strong></h3>
Cree un nuevo entorno y vista que permita registrar el repositorio AppStream, Base y el Tools de Satellite y su cliente personal de Satellite


<p><br><a href="sat">volver</a></p>
