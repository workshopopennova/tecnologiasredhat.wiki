Creación de usuarios y políticas de usuario
Meta:
Administrar los usuarios del sistema IDM.

Objetivos:
- Crear usuarios
- Gestionar grupos
- Definir políticas de usuarios

Secciones:
- .(Teórico - Practico)
- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)

Laboratorios:
- Creación de un usuario vía GUI
- Creación de un usuario vía CLI
- Creación de un grupo de usuarios vía GUI
- Creación de un grupo de usuarios vía CLI
- Gestión por Rest APIs

Requisitos:
- Sistema IDM instalado


## Creación de un usuario vía GUI
El proceso de creación de un usuario inicia con el logueo a la pagina de gestión https://idm.domain01.net



En la sección de USUARIOS seleccionamos el botón AGREGAR para crear un nuevo usuario



Ingresamos los datos del nuevo usuario



Verificamos que el usuario este creado




## Creación de un usuario vía CLI
Desde el terminal Linux, podemos crear los usuarios del IDM, como primero paso debemos autenticarnos como administrador con el comando

# kinit admin@DOMAIN01.NET

Luego podemos crear un usuario con el domando

# ipa user-add juan.reyes --first=Juan --last=Reyes

Para setear la contraseña usamos

# ipa passwd juan.reyes

Otra opción de creación es la contraseña aleatoria con el comando

# ipa user-add jamie.zamudio --first=Jaime --last=Zamudio --random