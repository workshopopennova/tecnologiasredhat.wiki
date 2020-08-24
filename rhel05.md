# 4. Compresión de archivos y búsquedas.
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel010.png)

**Meta:**
  * Entender los conceptos necesarios para la compresión de archivos y búsquedas 

**Objetivos:** 
  * Describir como se realizan las compresiones y búsquedas dentro del sistema operativo linux.

**Secciones:**
  * Describiendo la herramienta de compresión tar. (Teoría - Demostración)
  * Describiendo las opciones de búsqueda de archivos. (Teoría - Demostración)

**Laboratorio:**
  * Respaldo de directorios y búsqueda de archivos.
  * Generación de SOS Report.

# Describiendo la herramienta de compresión tar. (Teoría - Demostración)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Gestionar la compresión de archivos con tar en sus diferentes formatos mas utilizados.

# Compresión de archivos TAR (Teoría - Demostración).
![tar1](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel011.png)
<br>
**Tar** es una herramienta de línea de comando utilizada para crear y manipular archivos de almacenamiento en sistemas Linux y Unix.

**El siguiente cuadro referencial indica en resumen de las opciones y funciones de **tar**.**

| Opción | Descripción |
| --- | --- |
| -c, --create | Crea un nuevo archivo.|
| -x, --extract | Extrae de un archivo existente.|
| -t, --list | Lista la tabla de contenido de un archivo.|
| -v, --verbose | Muestra que archivos son archivados o extraidos|
| -f, --file= | Nombre del archivo.|
| -p, --preserve-permissions | Preserva los permisos de los archivos cuando estos son extraidos.|
| -z, --gzip | Usa gzip para compresion (.tar.gz).|
| -j, --bzip2 | Usa bzip2 para compresion (.tar.bz2). |
| -J, --xz | Usa xz para compresion (.tar.xz).|

**Ejemplos .tar**
<br>
<br>
**Crear archivo .tar**
```
[root@nova ~]# tar -cvf etc.tar /etc
[root@nova ~]# ls -l /root/etc.tar
```
**Listar archivo .tar**
```
[root@nova ~]# tar -tvf /root/etc.tar
```
**Extraer archivo .tar**
```
[root@nova ~]# tar -xvf etc.tar
```
**Ejemplo .tar.gz**
<br>
<br>
**Crear archivo .tar.gz**
```
[root@nova ~]# tar -zcvf etc.tar.gz /etc
[root@nova ~]# ls -l /root/etc.tar.gz
```
**Listar archivo .tar.gz**
```
[root@nova ~]# tar -tvf /root/etc.tar.gz
```
**Extraer archivo .tar.gz**
```
[root@nova ~]# tar -zxvf etc.tar.gz
```
**Ejemplos .tar.bz2**
**NOTA:Validar que el paquete bzip2 este instalado**
<br>
<br>
**Crear archivo .tar.bz2**
```
[root@nova ~]# tar -jcvf etc.tar.bz2 /etc
[root@nova ~]# ls -l /root/etc.tar.bz2
```
**Listar archivo .tar.gz**
```
[root@nova ~]# tar -tvf /root/etc.tar.bz2
```
**Extraer archivo .tar.bz2**
```
[root@nova ~]# tar -jxvf etc.tar.gz
```

**Ejemplos .tar.xz**
<br>
<br>
**Crear archivo .tar.xz**
```
[root@nova ~]# tar -Jcvf etc.tar.xz /etc
[root@nova ~]# ls -l /root/etc.tar.xz
```
**Listar archivo .tar.xz**
```
[root@nova ~]# tar -tvf /root/etc.tar.xz
```
**Extraer archivo .tar.xz**
```
[root@nova ~]# tar -Jxvf etc.tar.xz
```
<br>
**Verificar los pesos para determinar cual tiene mejor compresion**
```
[root@nova ~]# du -sh etc.*
21M     etc.tar
3.6M    etc.tar.bz2
5.0M    etc.tar.gz
3.1M    etc.tar.xz
```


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
