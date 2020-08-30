<h1>Visualización de despliegue automatizado</h1>

<p>
<strong>Meta:</strong>
<br>Conocer el flujo de aprovisionamiento
</p>
<p>
<strong>Objetivos:</strong>
<br>- Desplegar sistemas via Satellite
</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de aprovisionamiento
</p>

<h3><br><strong>## Aprovisionamiento</strong></h3>
El proceso de descubrimiento se basa en PXE: los sistemas deben arrancar desde la red utilizando una única conexión Ethernet a la LAN o VLAN. Todas las demás configuraciones de interfaz de red no son compatibles (vinculación, formación de equipos, puentes, DSL, Wi-Fi y otras).

Debe tener una LAN o VLAN separada para el descubrimiento y el aprovisionamiento de PXE. Puede configurar los sistemas para que utilicen troncales VLAN, pero también debe configurar la interfaz de aprovisionamiento con la etiqueta VLAN correcta para la VLAN de aprovisionamiento y luego cambiar la etiqueta a la VLAN de producción mediante un script posterior a la instalación.

Aunque el uso de configuraciones de red especiales es técnicamente posible en el modo sin PXE, donde los sistemas descubiertos usan kexec para cargar un nuevo kernel con Anaconda que evita el arranque PXE por completo, la imagen de descubrimiento actualmente no permite tal configuración. Si bien es posible usar extensiones de descubrimiento o un script para reconfigurar la red, el complemento de descubrimiento de Satellite 6 no puede funcionar con dicha configuración.

Debido a que el proceso de descubrimiento actualmente tiene posibilidades limitadas para configurar interfaces de red, y debido a que la interfaz de aprovisionamiento también es la interfaz principal, para simplificar la configuración, tenga una interfaz principal separada de la interfaz utilizada en producción. Las características de la plantilla de Satellite 6 se pueden utilizar para implementar scripts posteriores a la instalación para configurar interfaces si es necesario.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat1101.png?raw=true"></p>

A continuación el instructor demostrara del descubrimiento de equipos para el depliegue


<p><br><a href="sat">volver</a></p>
