# 2. Creación y edición de archivos
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel003.png)

**Meta:**
  * Entender los conceptos necesarios para el manejo de archivos en linux.

**Objetivos:** 
  * Aprender a utilizar los programas de edición por línea de comando y atajos.

**Secciones:**
  * Utilizando editores de texto y atajos. (Teoría - practica)

**Laboratorio:**
  * Editando archivos de configuración utilizando atajos.

# Utilizando editores de texto y atajos ( Teoría – Practica)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Manejo de vi,vim,nano para edición de archivos de configuración y conocer atajos para trabajar de forma eficiente.


# Utilizando editores de texto y atajos. (Teoría - practica)

![Vi-Vim](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel004.png)

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Editores | Descripción |
| --- | --- |
| vi | Significa Visual. Es un editor de texto que es un primer intento de un editor de texto visual. |
| vim | Son las siglas de Vi IMproved. Es una implementación del estándar Vi con muchas adiciones. Es la implementación del estándar más utilizada. |
| nano | Es un editor de texto para sistemas Unix basado en curses. |


# Editando archivos con Vi-Vim (Teoria)
Para poder utilizar el editor vi o vim debemos entender el siguiente flujo basico:
![Vi-Vim2](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel005.png)

**Modo normal**
  * Es el modo predeterminado.
  * Permite un movimiento rápido por el texto.
  * Modificación rápida de texto.
  * Cambiar a otros modos.

**Modo de inserción**
  * Modificar el archivo insertando nuevo texto

**Modo visual**
  * Seleccionar parte del texto para operar sobre él.

**Modo de comando o ejecución de comando**
  * Operación básica del editor (abrir, cerrar, escribir ...)
  * Edición masiva a través de `comandos ex`

# Atajos para Vim (Teoria)

**Atajos de Edición**
| Key | Descripción |
| --- | --- |
| i | Cambie al modo de inserción y comience a insertar antes de la posición actual del cursor.|
| I | Mueva el cursor al inicio de la línea actual y cambie al modo de inserción.|
| a | Cambie al modo de inserción y comience a insertar después de la posición actual del cursor.|
| A | Mueva el cursor al final de la línea actual y cambie al modo de inserción.|
| o | Abra una nueva línea debajo de la actual y cambie al modo de inserción.|
| O | Abra una nueva línea sobre la actual y cambie al modo de inserción.|
| R | Cambie al modo de reemplazo, comenzando en el carácter debajo del cursor.|

**Atajos de Movimiento**
| Key | Descripción |
| --- | --- |
| h | Mover el cursor hacia la izquierda.|
| j | Mover el cursor hacia abajo.|
| k | Mover el cursor hacia arriba.|
| l | Mover el cursor hacia la derecha.|
| H | Mover el cursor al inicio.|
| M | Mover el cursor al medio.|
| L | Mover el cursor al final.|
| gg | Mover el cursor al inicio.|
| G | Mover el cursor al final.|
| ^ | Mover el cursor al inicio de la linea.|
| $ | Mover el cursor al final de la linea.|

**Atajos para guardar**
| Key | Descripción |
| --- | --- |
| :wq | Guarde y salga del archivo actual.|
| :x | Guarde el archivo actual si hay cambios sin guardar, luego salga.|
| :w | Guarde el archivo actual y permanezca en el editor.|
| :w <filename> | Guarde el archivo actual con un nombre de archivo diferente.|
| :q | Salga del archivo actual (solo si no hay cambios sin guardar).|
| :q! | Salga del archivo actual, ignorando los cambios no guardados.|

**Atajos Varios**
| Key | Descripción |
| --- | --- |
| ciw, caw | Guarde y salga del archivo actual.|
| cc,c$,C | Guarde el archivo actual si hay cambios sin guardar, luego salga.|
| r | Guarde el archivo actual y permanezca en el editor.|
| ~ | Guarde el archivo actual con un nombre de archivo diferente.|
| dd,D | Salga del archivo actual (solo si no hay cambios sin guardar).|
| x | Salga del archivo actual, ignorando los cambios no guardados.|
| yy | Salga del archivo actual, ignorando los cambios no guardados.|
| yiw,yaw | Salga del archivo actual, ignorando los cambios no guardados.|
| p | Salga del archivo actual, ignorando los cambios no guardados.|
| u | Salga del archivo actual, ignorando los cambios no guardados.|
| Ctrl + r | Salga del archivo actual, ignorando los cambios no guardados.|
|:%s/<old>/<new>/g|asd|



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