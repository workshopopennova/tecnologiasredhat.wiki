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


Una de las características interesantes de la versión Red Hat Satellite 6 es el nuevo motor de informes. El servidor satélite suele ser un punto focal del entorno de Red Hat de una organización, y el motor de informes permite a los usuarios de satélite crear informes que se pueden exportar. Estos informes pueden incluir detalles sobre los hosts del cliente Satellite, suscripciones, erratas aplicables, etc. El motor de informes utiliza el lenguaje Ruby (ERB) incorporado.

Satellite 6.5 incluye varios informes predefinidos proporcionados por Red Hat, a la vez que proporciona un motor de informes que los usuarios de Satellite pueden utilizar para personalizar los informes incluidos o para crear sus propios informes personalizados.

Los informes incluidos en Satellite 6 utilizan el formato de valores separados por comas (CSV); sin embargo, en esta publicación también exploraremos la creación de un informe personalizado que utilice formato HTML.

<h3><strong>Descripción general de los informes incluidos con Satellite 6</strong></h3>

Satellite 6 incluye cuatro informes:

<br>- El informe de erratas aplicables muestra una lista de erratas que se aplican a los hosts de contenido (opcionalmente se puede filtrar por hosts o erratas).

<br>- El informe de estados de host muestra el estado de sus hosts satélite (opcionalmente puede filtrar por hosts).

<br>- El informe de hosts registrados muestra información sobre sus hosts de satélite, como la dirección IP, la versión del sistema operativo y las suscripciones adjuntas (opcionalmente, puede filtrar por hosts).

<br>- El informe de suscripciones muestra información sobre las suscripciones, como la cantidad, el número disponible y el SKU (opcionalmente se puede filtrar por parámetros de suscripción).

Para generar un informe, vaya al menú Monitor y seleccione Plantillas de informes . En este punto, haga clic en el botón Generar a la derecha del informe que le gustaría generar. El informe solicitará la entrada del usuario para filtrar opcionalmente los resultados del informe. Deje el filtro en blanco para ver todos los resultados, o puede escribir un filtro para limitar los resultados del informe. Por ejemplo, si solo quisiera ver los hosts RHEL 8 en el informe Hosts registrados, podríamos usar un filtro de host de os = RedHat y os_major = 8 para limitar el informe a los hosts RHEL 8, como se muestra en esta captura de pantalla:







<p><br><a href="sat">volver</a></p>
