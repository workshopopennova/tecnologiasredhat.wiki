# 1. Sistema de archivos linux
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel002.png)

**Meta:**
  * Entender los conceptos necesarios para la administración del sistema de archivos linux.

**Objetivos:** 
  * Describir como se organizan los archivos en Linux, y cual es el propósito de cada directorio en la jerarquía del sistema de archivos.

**Secciones:**
  * Describiendo el sistema de archivos linux conceptos. (Teoría - Quiz)

**Laboratorio:**
  * Explorando el sistema de archivos linux.

# Describiendo el sistema de archivos linux conceptos (Teoría)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Describir la jerarquía de sistema de archivos linux.
* Desplazarse e interactuar sobre el sistema de archivos linux.

# Sistema de archivos linux conceptos (Teoría - Quiz)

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

# Describiendo el sistema de archivos linux conceptos (Test)
1. ¿Que directorio contiene información sobre dispositivos lógicos?
<br> a) /tmp
<br> b) /boot
<br> c) /devs
<br> d) /dev

2. ¿Que directorio contiene archivos de configuración persistentes?
<br> a) /root
<br> b) /etc
<br> c) /mnt
<br> d) /sbin

3. ¿Que directorio contiene la información de logs del sistema?
<br> a) /tmp
<br> b) /srv
<br> c) /var/cache
<br> d) /var/log

4. ¿Que directorio contiene información de procesos en ejecución?
<br> a) /root
<br> b) /opt
<br> c) /ran
<br> d) /run

5. ¿Que directorio es utilizado para la instalación de software de terceros?
<br> a) /bin
<br> b) /opt
<br> c) /media
<br> d) /usr

6. ¿Cuales de los siguientes directorios son temporales?
<br> a) /tmp ; /var/tmp
<br> b) /var/cache ; /var
<br> c) /proc ; /sys
<br> d) /mnt ; /srv

7. ¿Que directorio contiene información de arranque del sistema?
<br> a) /proc
<br> b) /boot
<br> c) /etc
<br> d) /usr/local

8. ¿Que directorio contiene los binarios del super usuario?
<br> a) /var
<br> b) /bin
<br> c) /sbin
<br> d) /dev

9. ¿Que directorio es considerado la raíz del sistema?
<br> a) /
<br> b) /root
<br> c) /home
<br> d) /boot

10. ¿Que directorio es utilizado como sugerencia para publicar recursos de servicios?
<br> a) /srv
<br> b) /mnt
<br> c) /opt
<br> d) /media

Solucionario:
| Pregunta| Alternativa |
| --- | --- |
| 1 | d |
| 2 | b |
| 3 | d |
| 4 | d |
| 5 | b |
| 6 | a |
| 7 | b |
| 8 | c |
| 9 | a |
| 10 | a |

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. 








# Crear y remover particiones de disco de tipo MBR con la herramienta fdisk
En esta seccion aprenderemos el uso de la herramienta fdisk, que es un comando utilitario que nos va permitir poder administrar las particiones de un disco especifico dentro del sistema operativo linux.

Estas son algunas de las opciones que tendremos disponibles con la herramienta fdisk.

## Opciones de uso fdisk

```
[root@nova ~]# fdisk /dev/nvme0n2 

Welcome to fdisk (util-linux 2.32.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xf24ffde4.

Command (m for help): m

Help:

  DOS (MBR)
   a   toggle a bootable flag
   b   edit nested BSD disklabel
   c   toggle the dos compatibility flag

  Generic
   d   delete a partition
   F   list free unpartitioned space
   l   list known partition types
   n   add a new partition
   p   print the partition table
   t   change a partition type
   v   verify the partition table
   i   print information about a partition

  Misc
   m   print this menu
   u   change display/entry units
   x   extra functionality (experts only)

  Script
   I   load disk layout from sfdisk script file
   O   dump disk layout to sfdisk script file

  Save & Exit
   w   write table to disk and exit
   q   quit without saving changes

  Create a new label
   g   create a new empty GPT partition table
   G   create a new empty SGI (IRIX) partition table
   o   create a new empty DOS partition table
   s   create a new empty Sun partition table


Command (m for help): 
```

## Listar particiones 
Para listar las particiones utilizaremos el comando `fdisk -l <device>` donde device es el disco que tengamos asignados, este puede ser de tipo: SATA, SCSI, NVMe.

Tambien podemos ejecutar el comando `fdisk -l` de forma directa, el cual nos listara todos los discos y particiones visibles por el sistema operativo.

```
[root@nova ~]# fdisk -l /dev/nvme0n1
Disk /dev/nvme0n1: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x5b4152d0

Device         Boot   Start      End  Sectors Size Id Type
/dev/nvme0n1p1 *       2048  2099199  2097152   1G 83 Linux
/dev/nvme0n1p2      2099200 41943039 39843840  19G 8e Linux LVM
```

## Crear particiones de disco tipo MBR

Para poder crear una particion debemos realizar los siguientes pasos:

1. Ejecutar el comando `fdisk /dev/<device>`. Por ejemplo: `fdisk /dev/vda`
2. Dentro de la herramienta fdisk presionar la opcion `n` de **nueva particion**
3. Luego nos apareceran 2 opciones o particion primaria o particion extendida, seleccionamos por ejemplo la opcion `p` de particion **primaria** si tenemos disponible.
4. En la opcion de **First sector**, presionamos `Enter` y dejamos que la herramienta calcule de manera automatica el primer sector disponible correlativo.
5. En la opcion de **Last sector**, le indicamos en +size{K,M,G,T,P} la cantidad final, el se encargara de ajustar en sectores la cantidad de espacio equivalente. Por ejemplo: `+2G`
6. Validamos consultando la tabla de particiones dentro de la herramienta fdisk con la opciones `p` de *print*.
7. Si todo esta correcto procedemos a **grabar** con la opciones `w`.
8. Dependiendo de la version del sistema operativo que estemos trabajando podremos utlizar estas opciones: `partprobe`, `kpartx`, `udevadm settle`, o en algunos casos puntuales nos pedira reiniciar con `init 6` si estamos utilizando un sistema operativo linux basado en init (kernel 2.4, 2.6), o `systemctl reboot` si estamos en un sistema operativo linux basado en systemd(kernel 3.0, 4.0, 5.0).
9. Una vez escogida la opcion adecuada procedemos a validar la tabla de particionamiento directamente del kernel, con el comando `cat /proc/partitions`, si podemos visualizar nuestra particion, podemos continuar.

```
[root@nova ~]# fdisk /dev/nvme0n2 

Welcome to fdisk (util-linux 2.32.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0x8e82e358.

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 
First sector (2048-41943039, default 2048): 
Last sector, +sectors or +size{K,M,G,T,P} (2048-41943039, default 41943039): +2G

Created a new partition 1 of type 'Linux' and of size 2 GiB.

Command (m for help): p
Disk /dev/nvme0n2: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x8e82e358

Device         Boot Start     End Sectors Size Id Type
/dev/nvme0n2p1       2048 4196351 4194304   2G 83 Linux

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

[root@nova ~]# udevadm settle 

[root@nova ~]# cat /proc/partitions 
major minor  #blocks  name

 259        0   20971520 nvme0n1
 259        1    1048576 nvme0n1p1
 259        2   19921920 nvme0n1p2
 259        3   20971520 nvme0n2
 259        5    2097152 nvme0n2p1
  11        0    7667712 sr0
 253        0   17821696 dm-0
 253        1    2097152 dm-1

```
En este ejemplo podemos observar que hemos creado la particion /dev/nvme0n2p1 de tipo linux con codigo 83, este codigo se asigna automaticamente ya que se trata de una particion simple de tipo linux.

Si estamos seguros de la operacion podremos grabar dentro de la herramienta fdisk con la opcion **w**.

Una vez nos encontremos en el shell desde el cual estamos operando el sistema operativo linux ejecutamos el comando **udevadm settle**, y por ultimo validamos con la consulta al registro **/proc/partitions** que efectivamente se encuentre la particion creada.

## Borrar particiones de disco tipo MBR

Para poder borrar una particion debemos realizar los siguientes pasos:

1. Ejecutar el comando `fdisk /dev/<device>`. Por ejemplo: `fdisk /dev/vda`
2. Dentro de la herramienta fdisk presionar la opcion `p` para **listar particiones**
3. Luego presionar la opcion `d` para **Borrar**, seguidamente nos indicara darle el numero de orden de la particion a eliminar, si solo existe una particion esta se seleccionara por defecto.
4. Si todo esta correcto procedemos a **Grabar** con la opciones `w`.
**Nota: Sino estamos seguros de esta operacion salir presionando la opcion `q` de **Salir**
5. Dependiendo de la version del sistema operativo que estemos trabajando podremos utlizar estas opciones: `partprobe`, `kpartx`, `udevadm settle`, o en algunos casos puntuales nos pedira reiniciar con `init 6` si estamos utilizando un sistema operativo linux basado en init (kernel 2.4, 2.6), o `systemctl reboot` si estamos en un sistema operativo linux basado en systemd(kernel 3.0, 4.0, 5.0). En nuestro caso utilizaremos `udevadm settle` por tener un kernel >= 4.0.
6. Una vez escogida la opcion adecuada procedemos a validar la tabla de particionamiento directamente del kernel, con el comando `cat /proc/partitions`, en este caso ya no deberiamos poder visualizar la particion eliminada.
```
[root@nova ~]# fdisk /dev/nvme0n2

Welcome to fdisk (util-linux 2.32.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): p
Disk /dev/nvme0n2: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x8e82e358

Device         Boot Start     End Sectors Size Id Type
/dev/nvme0n2p1       2048 4196351 4194304   2G 83 Linux

Command (m for help): d
Selected partition 1
Partition 1 has been deleted.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.

[root@nova ~]# udevadm settle 
[root@nova ~]# cat /proc/partitions 
major minor  #blocks  name

 259        0   20971520 nvme0n1
 259        1    1048576 nvme0n1p1
 259        2   19921920 nvme0n1p2
 259        3   20971520 nvme0n2
  11        0    7667712 sr0
 253        0   17821696 dm-0
 253        1    2097152 dm-1

```
# Crear y remover particiones de disco de tipo GPT con la herramienta gdisk.
 



