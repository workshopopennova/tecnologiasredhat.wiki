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

# Red Hat Subscription Management y Red Hat Subscription Manager (Teórico - Demostración)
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
**Verificar los repositorios habilitados por defecto**
```
[root@nova ~]# subscription-manager repos --list | grep -B 2 Enabled.*1
Repo Name: Red Hat Enterprise Linux 7 Server (RPMs)
Repo URL:  https://cdn.redhat.com/content/dist/rhel/server/7/$releasever/$basearch/os
Enabled:   1
```
**Validar el registro automático vía yum**
```
[root@nova ~]# yum clean all
[root@nova ~]# yum repolist
[root@satellite ~]# yum repolist
repo id                                          repo name                                                                            status
rhel-7-server-rpms/7Server/x86_64                Red Hat Enterprise Linux 7 Server (RPMs)                                             172+29,253
```

**Quitar registros de un sistema**
```
[root@nova ~]# subscription-manager remove --all
[root@nova ~]# subscription-manager unregister
[root@nova ~]# subscription-manager clean
[root@nova ~]# yum clean all
```
# Utilizando el gestor de paqueteria yum (Teórico - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Administrar la paqueteria de software mediante el uso de yum.

# Administrando paqueteria de software con yum (Teórico - Demostración)
![Linux FS](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel009.png)
<br>
<br>**Encontrar software con Yum**
**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Directorio | Descripción |
| --- | --- |
| yum list '\<packagename\>'| Muestra los paquetes instalados y disponibles.|
| yum search '\<packagename>\'|Enumera los paquetes por palabras clave que se encuentran solo en los campos de nombre y resume.|
| yum info '\<packagename>\'| Muestra información detallada sobre le paquete en consulta.|
| yum provides '\<pathname>\' | Muestra paquetes que coinciden con el nombre de ruta especificada. |
| yum install '\<packagename>\'| Instala el paquete y sus dependencias de software. |
| yum update '\<packagename>\' | Actualiza el paquete de software y sus dependencias relacionadas.|
| yum remove '\<packagename>\' | Remueve el paquete de software instalado.|
| yum history | Muestra el listado de paquetes instalados y removidos.|
| yum history undo '\<num>\' | Retorna al estando anterior antes de instalar o remover un paquete, esta opción borra incluso las dependencias.|
| yum group list |Lista grupo de paquetes. Si se le agrega la palabra 'hidden' mostrara la lista completa incluida ocultos.|
| yum group info '\<groupname>\'| Muestra la información del grupo de paquetes a instalar.|
| yum group install '\<groupname>\'| Instala el grupo de paquetes indicado.|

# Configurando repositorios locales con yum (Demostrativo)
**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Gestionar repositorios locales

# Creando repositorios locales mediante la ISO (Demostrativo)
<br>**Creación de repositorios locales editando archivos**
<br>**A continuación se indicaran los pasos necesario para la creación de repositorios locales mediante el uso de la ISO**
<br>**1. Descargar la iso de la version de sistema operativo a utilizar 
<br> Descargar la iso necesario de la pagina de Red Hat [Descargar ISO](https://access.redhat.com/downloads/)
<br> Deberán autenticarse utilizando sus credenciales Red Hat.

<br>**1. Crear una carpeta en el sistema y montar la iso 
```
[root@nova ~]# mkdir /mnt/rhel82 ; mount -o loop /root/rhel82.iso /mnt/rhel82
```

# Administrando paqueteria de software con yum (Teórico - Demostración)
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
