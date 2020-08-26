<h1>Entendimiento y visualización del proceso de instalación</h1>
<p>
<strong>Meta:</strong>
<br>- Entender el proceso de instalación de la solución Red Hat Satellite así como el diseño sugerido para una correcta implementación.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Instalación de Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Validación de pre-requisitos para la instalación de Red Hat Satellite.(Teórico)
<br>- Instalación de Red Hat Satellite. (Demostración)
</p>
<p>
<strong>Laboratorios:</strong>
<br>- Instalación de Red Hat Satellite
</p>

# Validación de pre-requisitos para la instalación de Red Hat Satellite

Los siguientes requisitos se aplican al sistema operativo base:
* arquitectura x86_64
* La última versión de Red Hat Enterprise Linux 7 Server
* CPU de 4 núcleos a 2,0 GHz como mínimo
* Se requiere un mínimo de 20 GB de RAM para que el servidor satélite funcione. Además, también se recomienda un mínimo de 4 GB de RAM para SWAP. Es posible que el satélite que se ejecuta con menos RAM que el valor mínimo no funcione correctamente
* Un nombre de host único, que puede contener letras minúsculas, números, puntos (.) Y guiones (-)
* Una suscripción actual a Red Hat Satellite
* Acceso de usuario administrativo (root)
* Una máscara de sistema de 0022 (umask 0022)
* Resolución DNS completa registro A y PTR usando un nombre de dominio completamente calificado

NOTA: El servidor en el cual se instalara satellite deberá ser dedicado para este servicio.

**Requerimientos de almacenamiento**

| Directorio | Tamaño en instalacion | Tamaño en ejecucion|
| --- | --- | --- |
| /var/cache/pulp/ | 1 MB | 20 GB |
| /var/lib/pulp/ | 1 MB | 300 GB |
|/var/lib/mongodb/ | 3.5 GB | 50 GB|
|/var/lib/qpidd/ | 25 MB | Not Applicable|
|/var/log/ |10 MB | 10 GB |
|/var/lib/pgsql/ | 100 MB | 10 GB |
|/var/spool/squid/ | 0 MB | 10 GB |
| /usr | 3 GB | Not Applicable |
| /opt | 3 GB | Not Applicable |
| /opt/puppetlabs | 500 MB | Not Applicable |

**Directrices para sistema de archivos**
* Utilice el sistema de archivos XFS para Red Hat Satellite 6 porque no tiene las limitaciones de inodo que tiene ext4. Debido a que Satellite Server usa muchos enlaces simbólicos, es probable que su sistema se quede sin inodos si usa ext4 con su configuracion por defecto.
* No use NFS con MongoDB porque MongoDB no usa I/O convencional para acceder a archivos de datos y ocurren problemas de rendimiento cuando tanto los archivos de datos como los archivos de diario están alojados en NFS. Si es necesario para usar NFS, monte el volumen con las siguientes opciones en el archivo /etc/fstab: bg, nolock y noatime.
* No utilice NFS para el almacenamiento de datos de Pulp. El uso de NFS para Pulp tiene un impacto negativo en el rendimiento de la sincronización de contenido.
* Do not use the GFS2 file system as the input-output latency is too high.

**Almacenamiento de archivos de log**
* Los archivos de log son escritos en `/var/log/messages/`, `/var/log/httpd/`, and `/var/lib/foreman-proxy/openscap/content/`

NOTA: La cantidad exacta de almacenamiento que necesita para los mensajes de registro depende de su instalación y configuración

**Navegadores soportados**
Satellite soporta versiones recientes de: Firefox y Google Chrome.


*El tamaño del tiempo de ejecución se midió con los repositorios de Red Hat Enterprise Linux 6, 7 y 8 sincronizados.

**Requerimientos de puertos y firewall**

Puertos para la comunicación de satélite a Red Hat CDN
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Servicios de administración de suscripción (access.redhat.com) y conexión a Red Hat CDN (cdn.redhat.com).|

Puertos para el acceso de la interfaz de usuario basada en navegador al satélite
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Acceso a la interfaz de usuario basada en navegador para Satellite.|
| 80 | TCP |HTTP|Redirección a HTTPS para acceder a la interfaz de usuario web a satélite (opcional).|

Puertos para la comunicación de cliente a satélite
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 80 | TCP |HTTP|Anaconda, yum, para obtener certificados, plantillas de Katello y para descargar el firmware de iPXE.|
| 443 | TCP |HTTPS|Servicios de administración de suscripción, yum, servicios de telemetría y para la conexión al agente de Katello.|
| 5646 | TCP |AMQP|El enrutador de despacho Capsule Qpid al enrutador de despacho Qpid en Satellite.|
| 5647 | TCP |AMQP|Agente de Katello para comunicarse con el enrutador de despacho Qpid de Satellite.|
| 8000 | TCP |HTTP|Anaconda para descargar plantillas kickstart a hosts y para descargar firmware iPXE.|
| 8140 | TCP |HTTPS|Conexiones de Puppet agent a Puppet master.|
| 9090 | TCP |HTTPS|Envío de informes SCAP a la cápsula integrada, para la imagen de descubrimiento durante el aprovisionamiento para comunicarse con Satellite Server y copiar las claves SSH para la configuración de ejecución remota (Rex).|
| 7 | TCP,UDP |ICMP|DHCP externo en una red de cliente a satélite, ICMP ECHO para verificar que la dirección IP esté libre (opcional).|
| 53 | TCP,UDP |DNS| Consultas de DNS del cliente al servicio de DNS cápsula integrado de un satélite (opcional).|
| 67 | UDP |DHCP| Transmisiones de cápsula integradas de cliente a satélite, transmisiones DHCP para aprovisionamiento de clientes desde una cápsula integrada de satélite (opcional).|
| 69 | UDP |TFTP| Clientes que descargan archivos de imagen de arranque PXE desde una cápsula integrada de satélites para aprovisionamiento (opcional).|
| 5000 | TCP|HTTPS| Connection to Katello for the Docker registry (Optional).|


Puertos para comunicación satélite a cápsula
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 443 | TCP |HTTPS|Conexiones al servidor Pulp en la cápsula.|
| 9090 | TCP |HTTPS|Conexiones al proxy en la cápsula.|
| 80| TCP |HTTP|Descarga de un disco de arranque (opcional)

Puertos de red opcionales
| Puerto | Protocolo | Servicio | Requerido para |
| --- | --- | --- | --- |
| 22 | TCP |SSH|Comunicaciones basadas en satélite y cápsula, para ejecución remota (Rex) y Ansible.|
| 443 | TCP |HTTPS|Comunicaciones basadas en satélites, para recursos informáticos de vCenter.|
| 5000| TCP |HTTP|Comunicaciones por satélite, para recursos informáticos en OpenStack o para ejecutar contenedores.|
|22,16514| TCP |SSH,SSL/TLS|Comunicaciones por satélite, para recursos informáticos en libvirt.|
|389,636|TCP|LDAP,LDAPS|Comunicaciones satellite, para LDAP y fuentes de autenticación LDAP seguras.|
|5900 to 5930|TCP|SSL/TLS|Comunicaciones satellite, para la consola NoVNC en la interfaz de usuario web a los hipervisores.|

# Instalación de Red Hat Satellite. (Demostración)
**Verificando conectividad y resolución DNS**
```
ping -c1 localhost
```
```
ping -c1 $(hostname -f)
```
```
ping -c1 $(hostname -s)
```
```
nslookup 192.168.0.140
```
```
nslookup satellite.opennova.pe
```

Es buena idea indicar el el archivo /etc/hosts
<br>**\<IP\> \<FQDN Satellite\> \<Short name Satellite\>**
```
192.168.0.140 satellite.opennova.pe satellite
```
**Habilitación de conexiones de un cliente a un servidor satélite**
```
firewall-cmd \
--add-port="80/tcp" --add-port="443/tcp" \
--add-port="5647/tcp" --add-port="8000/tcp" \
--add-port="8140/tcp" --add-port="9090/tcp" \
--add-port="53/udp" --add-port="53/tcp" \
--add-port="67/udp" --add-port="69/udp" \
--add-port="5000/tcp"
```
```
firewall-cmd --runtime-to-permanent
```
```
firewall-cmd --list-all
```

**Habilitación de los siguientes repositorios:**
```
subscription-manager repos --enable=rhel-7-server-rpms \
--enable=rhel-7-server-satellite-6.7-rpms \
--enable=rhel-7-server-satellite-maintenance-6-rpms \
--enable=rhel-server-rhscl-7-rpms \
--enable=rhel-7-server-ansible-2.8-rpms
```
**Borrar metadata yum**
```
yum clean all
```
**Verificar repositorios configurados**
``` 
yum repolist enabled
```

**Realizar una lista de paquetes necesarios para la administración de la maquina virtual.**
```
yum install chrony
systemctl start chronyd
systemctl enable chronyd
yum install sos
```
**NOTA: Si necesita instalar algún paquete adicional como bash-completion, dig, net-tools, git, vim, entre otros necesarios para su administración realizarlo antes de la instalación y configuración del producto**

**Actualizar el sistema en conjunto y reiniciar**
```
yum update
```
```
reboot
```
**Instalar paquetes de instalación para Red Hat Satellite**
``` 
yum install satellite
```
**Instalar Red Hat Satellite**
```
satellite-installer --scenario satellite \
--foreman-initial-organization "initial_organization_name" \
--foreman-initial-location "initial_location_name" \
--foreman-initial-admin-username admin_user_name \
--foreman-initial-admin-password admin_password
```
```
satellite-installer --scenario satellite \
--foreman-initial-admin-username admin\
--foreman-initial-admin-password redhat
```

Ingresar a la url `https://satellite.opennova.pe`
<br>usuario: **admin**
<br>password: **redhat**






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

`# dnf module install idm:DL1/server`

Considerar que el proceso de instalación puede realizarse con diferentes módulos además del servidor base, también existen otros módulos:
<br>- server
<br>- dns
<br>- adtrust
<br>- client

Ahora podemos instalar los modulos de dns y el cliente idm
<br>`# dnf module install idm:DL1/dns`
<br>`# dnf module install idm:DL1/client`

## Configuración del servidor Red Hat IDM

Una vez instalado los paquetes necesarios para el servidor Red Hat IDM procedemos a configurar el servicio, para ello primero debemos validar que el servidor cumpla una resolución de nombres básica con el comando `dig`

`# dig +short server.example.com`

En caso de no contar un registro DNS podemos utilizar el registro local en el archivo `/etc/hosts` para cumplir con el proceso de instalación hasta que el administrador de red cree el registro en el DNS corporativo

`# echo "<IP_LOCAL> idm.opennova.pe" >> /etc/hosts`

