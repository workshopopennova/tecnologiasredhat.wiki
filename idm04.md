<h1>Creación de usuarios y políticas de usuario</h1>

<p>
<strong>Meta:</strong>
<br>Administrar los usuarios del sistema IDM.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Crear usuarios
<br>- Gestionar grupos
<br>- Definir políticas de usuarios

</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Creación de un usuario vía GUI</strong>
<br><strong>- Instalación de Red Hat IDM</strong>
<br><strong>- Desinstalación de Red Hat IDM</strong>
<br><strong>- Instalación de Red Hat IDM avanzada</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema IDM instalado</strong>

<h3><br><strong>## Creación de un usuario vía GUI</strong></h3>

El proceso de creación de un usuario inicia con el logueo a la pagina de gestión `https://idm.domain01.net`
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm401.png?raw=true"></p>


En la sección de USUARIOS seleccionamos el botón AGREGAR para crear un nuevo usuario
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm402.png?raw=true"></p>


Ingresamos los datos del nuevo usuario
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm403.png?raw=true"></p>

Verificamos que el usuario este creado
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm404.png?raw=true"></p>

<h3><br><strong>## Creación de un usuario vía CLI</strong></h3>

Desde el terminal Linux, podemos crear los usuarios del IDM, como primero paso debemos autenticarnos como administrador con el comando

`# kinit admin@DOMAIN01.NET`

Luego podemos crear un usuario con el domando

`# ipa user-add juan.reyes --first=Juan --last=Reyes`

Para setear la contraseña usamos

`# ipa passwd juan.reyes`






El proceso de creación de un usuario inicia con el logueo a la pagina de gestión `https://idm.domain01.net`
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm401.png?raw=true"></p>


En la sección de USUARIOS seleccionamos el botón AGREGAR para crear un nuevo usuario
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/idm402.png?raw=true"></p>




