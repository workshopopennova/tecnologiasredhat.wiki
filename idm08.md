<h1>Lineamientos de aseguramiento</h1>

<p>
<strong>Meta:</strong>
<br>Establecer lineamientos de seguridad.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar políticas de contraseñas
<br>- Aplicar políticas de acceso al cliente IDM
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Establecer políticas de contraseñas</strong>
<br><strong>- Configuración del cliente Red Hat IDM</strong>
<br><strong>- Validación de la regla SUDO</strong>
<br><strong>- Gestión de equipos</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Servidor IDM</strong>
<br><strong>- Cliente IDM</strong><br>
</p>

<h3><strong>## Establecer políticas de contraseñas</strong></h3>

A fin de asegurar la autenticacion de los usuarios, se requieren definir politicas de asignacion de contraseñas a la plataforma actualmente implementada, en caso la organizacion requiera un lineamiento al siguiente

<br>Vida máxima (días): 90
<br>Vida mínima (horas): 1
<br>Tamaño del historial (number of passwords): 0
<br>Clases de caracteres: 0
<br>Longitud mínima: 8
<br>Número máximo de fallas: 6
<br>Falló reajuste de intervalo (seconds): 60
<br>Duración de bloqueo (seconds): 600

`#`
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm601.png?raw=true"></p>
