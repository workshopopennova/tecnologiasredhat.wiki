# 3. Instalación de paquetes de software
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel006.png)

**Meta:**
  * Descargar, instalar, actualizar y administrar paqueteria de software Red Hat.

**Objetivos:** 
  * Entender el proceso de registro de suscripción utilizando Red Hat Subscription Management (RHSM).
  * Aprender a utilizar el utilitario yum para la gestión de paqueteria de software.
  * Habilitar y des-habilitar repositorios locales de software.

**Secciones:**
  * Registrando sistemas vía Red Hat Subscription Manager (Teórico - Demostrativo)
  * Utilizando el gestor de paqueteria yum (Teórico - Demostrativo)
  * Configurando repositorios locales con yum (Demostrativo)

**Laboratorio:**
  * Configurando repositorio local e instalando software.

# Registrando sistemas vía Red Hat Subscription Management (Teórico - Demostrativo)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Realizar el registro de suscripciones en el portal de Red Hat.

# Red Hat Subscription Management y Red Hat Subscription Manager (Demostración)
![RHSM01](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel007.png)
Red Hat Subscription Management le permite a los usuarios realizar un seguimiento de la calidad y consumo de sus suscripciones.

![RHSM02](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel008.png)
Red Hat Subscription-Manager el registro y uso de una suscripción es un proceso que consta de dos partes. Primero, registre el sistema, luego aplique la suscripción.

**1. Registro de suscripción**
```
[root@nova ~]# subscription-manager register
Registering to: subscription.rhsm.redhat.com:443/subscription
Username: <username>
Password: ********
```
**2. Adjuntar la suscripción**
<br>Listar suscripciones disponibles, si se tienen mas de un tipo de suscripciones se puede utilizar el dato del Pool ID, para asociar una suscripciones en particular.
```
[root@nova ~]# subscription-manager list --available
+-------------------------------------------+
    Available Subscriptions
+-------------------------------------------+
...
Subscription Name:   Red Hat Cloud Infrastructure, Premium (4 Sockets)
...
Pool ID: 123asdzxc123asdzxc123asdzxccvbnh
```
**Ajuntar suscripción automática**
```
[root@nova ~]# subscription-manager attach --auto
```
**Ajuntar suscripción indicando el Pool ID especifico**
```
[root@nova ~]# subscription-manager attach --pool=<POOL_ID>
```

# Utilizando el gestor de paqueteria yum (Teórico - Demostrativo)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Administrar la paqueteria de software mediante el uso de yum.
![Linux FS](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel001.png)

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Directorio | Descripción |
| --- | --- |
| / | Jerarquía Principal, conocida como raíz |
| /bin | Binarios y/o programas y/o ejecutables de usuarios regulares |
| /boot | Ejecutables, drivers, archivos de configuración de arranque |
| /dev | Dispositivos físicos y lógicos |
| /etc | Archivos de configuración del sistema operativo |
| /home | Espacio de trabajo de usuarios regulares |
| /lib | Librerías 32 bits |
| /lib64 | Librerías 64 bits |
| /mnt | Directorio sugerido para montar recursos de tipo NAS como cliente |
| /opt | Directorio sugerido para instalación de software de terceros |
| /run | Directorio de datos relevantes de procesos en ejecución (se destruye y recrea al reinicio) |
| /usr | Jerarquía secundaria, destinada a usuarios |
| /root | Espacio de trabajo del usuario root |
| /sbin | Binarios y/o programas y/o ejecutables de super usuario |
| /srv | Data para servicios provistas por el sistema |
| /media | Montaje para dispositivos como usb, cdrom, dvd |
| /sys | Directorio de archivos virtual, exporta información sobre dispositivos y sus controladoras |
| /tmp | Archivos temporales |
| /proc | Directorio de archivos virtual, documenta el kernel y estado de procesos como archivos de texto |
| /var | Archivos Variables |

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH.
3. Identificar la ruta donde se encuentran los archivos de log: messages y secure.
4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.

Solución:

1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
```
[root@nova ~]# fdisk /dev/nvme0n2 
```

2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH.
```
[root@nova ~]# fdisk /dev/nvme0n2 
```
3. Identificar la ruta donde se encuentran los archivos de log: messages y secure.
```
[root@nova ~]# fdisk /dev/nvme0n2 
```
4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
```
[root@nova ~]# fdisk /dev/nvme0n2 
```
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.
```
[root@nova ~]# fdisk /dev/nvme0n2 
```
