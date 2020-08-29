<h1>Ejemplo de casos de soporte y acceso a la documentación oficial</h1>

<p>
<strong>Meta:</strong>
<br>Conocer el flujo de creación de un caso de soporte
</p>
<p>
<strong>Objetivos:</strong>
<br>- Generar sosreport
<br>- Utilizar el tool de soporte
</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de incidentes
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Registrar un sistema RHEL a la plataforma Satellite</strong>
<br><strong>- Gestión de actualizaciones de un sistema cliente</strong>
<br><strong>- Ejercicio propuesto 01</strong>
<br><strong>- Ejercicio propuesto 02</strong>
<br><strong>- Ejercicio propuesto 03</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>
<br><strong>- RHEL client</strong>

<h3><br><strong>## Instalar el sosreport</strong></h3>

El comando sosreport es una herramienta que recoge información sobre la configuración, información del sistema e información diagnóstica de un sistema Red Hat Enterprise Linux system. Por ejemplo: la versión de kernel que está corriendo, los módulos cargados y los archivos de configuración del sistema y de los servicios. El comando también corre programas externos para recoger más información y almacena el resultado en un archivo.

El resultado del comando sosreport es el punto de partida común para los ingenieros de soporte de Red Hat support cuando realizan el análisis inicial de un caso referido a un sistema Red Hat Enterprise Linux.

Para instalar el comando sosreport instalamos el paquete 
<br>`# yum install sos`

Una vez instalado ejecutamos el comando
<br>`# sosreport`

