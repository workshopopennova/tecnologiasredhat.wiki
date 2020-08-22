<h1>Entendimiento y visualización del proceso de instalación</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de instalación de la solución Red Hat Identity Management así como el diseño básico para una correcta implementación.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar Red Hat Identity Management
<br>- Actualizar la instalación de Red Hat Identity Management
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Instalación del servidor Red Hat IDM</strong>
<br><strong>- Instalación de Red Hat IDM</strong>
<br><strong>- Desinstalación de Red Hat IDM</strong>
<br><strong>- Instalación de Red Hat IDM avanzada</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema Operativo RHEL 8.2</strong>
<br><strong>- Alumno 01:</strong><br>  - idm: 192.168.0.171 client: 192.168.0.181
<br><strong>- Alumno 02:</strong><br>  - idm: 192.168.0.172 client: 192.168.0.182
<br><strong>- Alumno 03:</strong><br>  - idm: 192.168.0.173 client: 192.168.0.183
<br><strong>- Alumno 04:</strong><br>  - idm: 192.168.0.174 client: 192.168.0.184
<br><strong>- Alumno 05:</strong><br>  - idm: 192.168.0.175 client: 192.168.0.185
</p>

<strong>## Instalación del servidor Red Hat IDM</strong>

El proceso de instalación inicia con la habilitación de los repositorios de sistema operativo `rhel-8-for-x86_64-baseos-rpms` y `rhel-8-for-x86_64-appstream-rpms` con los comandos:

`# subscription-manager repos --enable=rhel-8-for-x86_64-baseos-rpms`

`# subscription-manager repos --enable=rhel-8-for-x86_64-appstream-rpms`


En caso de no contar con una suscripción activa, se puede utilizar un repositorio creado a partir del ISO de RHEL 8.2 editando el archivo de configuración de repositorio en la ruta `/etc/yum.repos.d/rhel.repo` con el siguiente contenido:
```text
[BaseOS]
name=BaseOS
enabled=1
baseurl=<ruta de la ISO montada>/BaseOS
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
[AppStream]
name=AppStream
enabled=1
baseurl=<ruta de la ISO montada>/AppStream
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
```


El comando `dnf repolist` nos permitirá validar la disponibilidad de los repositorios ya sean por suscripción o por ISO

`# dnf repolist`

Al validar la disponibilidad de los repositorios se podrá activar el módulo de IDM con:

`# dnf module enable idm:DL1`

`# dnf distro-sync`

Finalmente, el proceso de instalación se podrá iniciar con el comando:
