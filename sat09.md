<h1>Validación de los reportes sacados por RH Satellite</h1>

<p>
<strong>Meta:</strong>
<br>Conocer los reportes de Satellite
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




Una de las características interesantes de la versión Red Hat Satellite 6.5 es el nuevo motor de informes. El servidor satélite suele ser un punto focal del entorno de Red Hat de una organización, y el motor de informes permite a los usuarios de satélite crear informes que se pueden exportar. Estos informes pueden incluir detalles sobre los hosts del cliente Satellite, suscripciones, erratas aplicables, etc. El motor de informes utiliza el lenguaje Ruby (ERB) incorporado.

Satellite 6.5 incluye varios informes predefinidos proporcionados por Red Hat, a la vez que proporciona un motor de informes que los usuarios de Satellite pueden utilizar para personalizar los informes incluidos o para crear sus propios informes personalizados.

Los informes incluidos en Satellite 6.5 utilizan el formato de valores separados por comas (CSV); sin embargo, en esta publicación también exploraremos la creación de un informe personalizado que utilice formato HTML.

<h3><strong>Descripción general de los informes incluidos con Satellite 6.5</strong></h3>





<p><br><a href="sat">volver</a></p>
