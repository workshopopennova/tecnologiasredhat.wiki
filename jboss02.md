<h1>Instalación de instancias standalone</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de implementación de instancias de JBoss EAP.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar Red Hat JBoss EAP
<br>- Configurar instancias de JBoss EAP con diferentes metodos
</p>
<p>
<strong>Secciones:</strong>
<br>- Instalación de Jboss a traves del JAR
<br>- Instalación de Red Hat IDM avanzada
</p>

<strong>Requisitos:</strong>
<br><strong>- Sistema Operativo RHEL 7.9</strong>
<br><strong>- Alumno 01:</strong><br>  - idm: 192.168.100.11 client: 192.168.100.21 dominio: domain01.net
<br><strong>- Alumno 02:</strong><br>  - idm: 192.168.100.12 client: 192.168.100.22 dominio: domain02.net
<br><strong>- Alumno 03:</strong><br>  - idm: 192.168.100.13 client: 192.168.100.23 dominio: domain03.net
<br><strong>- Alumno 04:</strong><br>  - idm: 192.168.100.14 client: 192.168.100.24 dominio: domain04.net
<br><strong>- Alumno 05:</strong><br>  - idm: 192.168.100.15 client: 192.168.100.25 dominio: domain05.net
<br><strong>- Alumno 06:</strong><br>  - idm: 192.168.100.16 client: 192.168.100.26 dominio: domain05.net
<br><strong>- Alumno 07:</strong><br>  - idm: 192.168.100.17 client: 192.168.100.27 dominio: domain05.net
</p>

<strong>## Requisitos de instalación del servidor Red Hat JBoss</strong>

La documentación de Red Hat sobre los productos JBoss, sugiere cumplir los siguientes requisitos alineado a las buenas practicas de implementación

<br>Servidor RHEL con una instalación orientada a servicios
<br>Descargar el ultimo instalador de JBoss disponible con sus respectivos parches acumulativos
<br>Implementar la versión de Java compatible con la version de JBoss EAP disponible
<br>Reservar un usuario no-root dedicado al servicio jboss
<br>Mantener las buenas practicas de seguridad(no desactivar firewall o selinux, no usar chmod 777, etc)

<strong>## Implementar JBoss EAP con el instalador en JAR</strong>

Para resolver este ejercicio, vamos utilizar el servidor jbossX1 con IP 192.168.100.1X1 y cumplimos los requisitos descritos en secciones anteriores

En este caso vamos a instalar JBoss EAP 6.4 disponible en el servidor ftp://192.168.100.203/jboss/jboss-eap-6.4.0-installer.jar.

Nuestro sistema operativo ha sido implementado con un particionamiento sugerido para plataformas JBoss basicas, el primer paso es obtener el instalador de JBoss
```
[root@jboss81 ~]# yum install -y wget
[root@jboss81 ~]# cd /tmp
[root@jboss81 tmp]# wget ftp://192.168.100.203/jboss/jboss-eap-6.4.0-installer.jar
[root@jboss81 ~]# cd
```

La documentación de Red Hat Jboss indica que la versión 6.4 es compatible con java jdk 1.7, por ello buscamos e instalamos esta version
```
[root@jboss81 ~]# yum search java-1.7
[root@jboss81 ~]# yum install -y java-1.7.0-openjdk.x86_64
[root@jboss81 ~]# java -version
java version "1.7.0_261"
OpenJDK Runtime Environment (rhel-2.6.22.2.el7_8-x86_64 u261-b02)
OpenJDK 64-Bit Server VM (build 24.261-b02, mixed mode)
```

Ahora creamos un usuario jboss-eap reservado para las instancias de jboss
```
[root@jboss81 ~]# useradd -u 2048 -d /opt/jboss-eap jboss-eap
[root@jboss81 ~]# echo redhat |  passwd jboss-eap --stdin
```

Ahora podemos abrir otro terminal con el usuario jboss-eap e instalar la instancia
```
[root@jboss81 ~]# su - jboss-eap
[jboss-eap@jboss81 ~]$ java -jar /tmp/jboss-eap-6.4.0-installer.jar
```

La instalacion tendra casi todas las opciones default, excepto la clave de admin y la ruta de instalacion
```
Select language :
0: eng
1: chn
2: deu
3: fra
4: jpn
5: por
6: spa
Please choose [0] :
0
END USER LICENSE AGREEMENT
 RED HAT JBOSS(r) MIDDLEWARE(tm)
PLEASE READ THIS END USER LICENSE AGREEMENT CAREFULLY BEFORE USING SOFTWARE FROM RED HAT. BY USING RED HAT SOFTWARE, YOU SIGNIFY YOUR ASSENT TO AND ACCEPTANCE OF THIS END USER LICENSE AGREEMENT AND ACKNOWLEDGE YOU HAVE READ AND UNDERSTAND THE TERMS. AN INDIVIDUAL ACTING ON BEHALF OF AN ENTITY REPRESENTS THAT HE OR SHE HAS THE AUTHORITY TO ENTER INTO THIS END USER LICENSE AGREEMENT ON BEHALF OF THAT ENTITY. IF YOU DO NOT ACCEPT THE TERMS OF THIS AGREEMENT, THEN YOU MUST NOT USE THE RED HAT SOFTWARE. THIS END USER LICENSE AGREEMENT DOES NOT PROVIDE ANY RIGHTS TO RED HAT SERVICES SUCH AS SOFTWARE MAINTENANCE, UPGRADES OR SUPPORT. PLEASE REVIEW YOUR SERVICE OR SUBSCRIPTION AGREEMENT(S) THAT YOU MAY HAVE WITH RED HAT OR OTHER AUTHORIZED RED HAT SERVICE PROVIDERS REGARDING SERVICES AND ASSOCIATED PAYMENTS.
This end user license agreement (EULA) governs the use of the Red Hat JBoss Middleware and any related updates, source code, appearance, structure and organization (the Programs), regardless of the delivery mechanism.
1. License Grant.  Subject to the following terms, Red Hat, Inc. (Red Hat) grants to you a perpetual, worldwide license to the Programs (each of which may include multiple software components) pursuant to the GNU Lesser General Public License v. 2.1. With the exception of certain image files identified in Section 2 below, each software component is governed by a license that permits you to run, copy, modify, and redistribute (subject to certain obligations in some cases) the software component. This EULA pertains solely to the Programs and does not limit your rights under, or grant you rights that supersede, the license terms applicable to any particular component.
2. Intellectual Property Rights.  The Programs and each of their components are owned by Red Hat and other licensors and are protected under copyright law and under other laws as applicable. Title to the Programs and any component, or to any copy, modification, or merged portion shall remain with Red Hat and other licensors, subject to the applicable license. The JBoss trademark, Red Hat trademark, the individual Program trademarks, and the Shadowman logo are registered trademarks of Red Hat and its affiliates in the U.S. and other countries. This EULA does not permit you to distribute the Programs using Red Hat's trademarks, regardless of whether they have been modified. You may make a commercial redistribution of the Programs only if (a) permitted under a separate written agreement with Red Hat authorizing such commercial redistribution or (b) you remove and replaced all occurrences of Red Hat trademarks and logos. Modifications to the software may corrupt the Programs. You should read the information found at http://www.redhat.com/about/corporate/trademark/ before distributing a copy of the Programs.
3. Limited Warranty.  Except as specifically stated in this Section 3, a separate agreement with Red Hat, or a license for a particular component, to the maximum extent permitted under applicable law, the Programs and the components are provided and licensed as is without warranty of any kind, expressed or implied, including the implied warranties of merchantability, non-infringement or fitness for a particular purpose. Red Hat warrants that the media on which the Programs and the components are provided will be free from defects in materials and manufacture under normal use for a period of 30 days from the date of delivery to you. Neither Red Hat nor its affiliates warrant that the functions contained in the Programs will meet your requirements or that the operation of the Programs will be entirely error free, appear or perform precisely as described in the accompanying documentation, or comply with regulatory requirements. This warranty extends only to the party that purchases subscription services for the Programs from Red Hat and/or its affiliates or a Red Hat authorized distributor.
4. Limitation of Remedies and Liability.  To the maximum extent permitted by applicable law, your exclusive remedy under this EULA is to return any defective media within 30 days of delivery along with a copy of your payment receipt and Red Hat, at its option, will replace it or refund the money you paid for the media. To the maximum extent permitted under applicable law, under no circumstances will Red Hat, its affiliates, any Red Hat authorized distributor, or the licensor of any component provided to you under this EULA be liable to you for any incidental or consequential damages, including lost profits or lost savings arising out of the use or inability to use the Programs or any component, even if Red Hat, its affiliates, an authorized distributor, and/or licensor has been advised of the possibility of such damages. In no event shall Red Hat's or its affiliates' liability, an authorized distributor's liability or the liability of the licensor of a component provided to you under this EULA exceed the amount that you paid to Red Hat for the media under this EULA.
5. Export Control. As required by the laws of the United States and other countries, you represent and warrant that you: (a) understand that the Programs and their components may be subject to export controls under the U.S. Commerce Department's Export Administration Regulations (EAR (b) are not located in a prohibited destination country under the EAR or U.S. sanctions regulations (currently Cuba, Iran, Iraq, North Korea, Sudan and Syria, subject to change as posted by the United States government); (c) will not export, re-export, or transfer the Programs to any prohibited destination, persons or entities on the U.S. Bureau of Industry and Security Denied Parties List or Entity List, or the U.S. Office of Foreign Assets Control list of Specially Designated Nationals and Blocked Persons, or any similar lists maintained by other countries, without the necessary export license(s) or authorizations(s); (d) will not use or transfer the Programs for use in connection with any nuclear, chemical or biological weapons, missile technology, or military end-uses where prohibited by an applicable arms embargo, unless authorized by the relevant government agency by regulation or specific license; (e) understand and agree that if you are in the United States and export or transfer the Programs to eligible end users, you will, to the extent required by EAR Section 740.17(e), submit semi-annual reports to the Commerce Department's Bureau of Industry and Security, which include the name and address (including country) of each transferee; and (f) understand that countries including the United States may restrict the import, use, or export of encryption products (which may include the Programs and the components) and agree that you shall be solely responsible for compliance with any such import, use, or export restrictions.
6. Third Party Programs. Red Hat may distribute third party software programs with the Programs that are not part of the Programs. These third party software programs are not required to run the Programs, are provided as a convenience to you, and are subject to their own license terms. The license terms either accompany the third party software programs or can be viewed at http://www.redhat.com/licenses/thirdparty/eula.html. If you do not agree to abide by the applicable license terms for the third party software programs, then you may not install them. If you wish to install the third party software programs on more than one system or transfer the third party software programs to another party, then you must contact the licensor of the applicable third party software programs.
7. General. If any provision of this EULA is held to be unenforceable, the enforceability of the remaining provisions shall not be affected. Any claim, controversy or dispute arising under or relating to this EULA shall be governed by the laws of the State of New York and of the United States, without regard to any conflict of laws provisions. The rights and obligations of the parties to this EULA shall not be governed by the United Nations Convention on the International Sale of Goods.
Copyright (c) 2013 Red Hat, Inc. All rights reserved. Red Hat, JBoss and the JBoss logo are registered trademarks of Red Hat, Inc. All other trademarks are the property of their respective owners.
press 1 to continue, 2 to quit, 3 to redisplay.
1

Select the installation path:  [/opt/jboss-eap/EAP-6.4.0]
/opt/jboss-eap/eap6
press 1 to continue, 2 to quit, 3 to redisplay.
1


Select the packs you want to install:
1    [x] [Required]      [Red Hat JBoss Enterprise Application Platform] (542.89 KB)
2    [x]                 [AppClient] (34.24 KB)
3    [x] [Required]      [Bin] (10.99 MB)
4    [x] [Required]      [Bundles] (1.01 MB)
5    [x]                 [Docs] (4.75 MB)
6    [x] [Required]      [Domain] (125.56 KB)
7    [x] [Required]      [Domain Shell Scripts] (17.35 KB)
8    [x] [Required]      [Modules] (147.01 MB)
9    [x] [Required]      [Standalone] (152.77 KB)
10   [x] [Required]      [Standalone Shell Scripts] (14.16 KB)
11   [x] [Required]      [Welcome Content] (2.11 MB)
12   [x]                 [Red Hat JBoss Enterprise Application Platform Natives] (8 KB)
13   [x]                 [Native RHEL7 x86_64] (76 KB)
14   [x]                 [Native Utils RHEL7 x86_64] (53.04 KB)
15   [x]                 [Native Webserver RHEL7 x86_64] (254.97 KB)
Total Size Required: 167.11 MB
Press 0 to confirm your selections
Please select which packs you want to install
0
Pack Selection Done
press 1 to continue, 2 to quit, 3 to redisplay.
1

Create an administrative user
This user will be added to the host container's management realm for administrative purposes. It can be used to access the management console, the management CLI or other applications secured in this realm.

The password must be at least eight characters long, with one alphabetic character, one digit, and one non-alphanumeric character not including &.

Admin username: [admin]
admin

Admin password: []
Passw0rd$
Confirm admin password: [*********]
Passw0rd$
press 1 to continue, 2 to quit, 3 to redisplay.
1

Quickstarts
Red Hat JBoss Enterprise Application Platform comes with a series of quickstart examples designed to help users begin writing applications using the Java EE 6 technologies. Would you like to install quickstarts?
0  [x] No
1  [ ] Yes
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

Socket Bindings
Configure the socket bindings for Red Hat JBoss Enterprise Application Platform.

Select Port Configuration:
0  [x] Use the default port bindings for standalone and domain modes.
1  [ ] Configure an offset for all default port bindings.
2  [ ] Configure custom port bindings.
Input Selection:
0



If this computer is using a pure IPv6 configuration, please check the box below.
  [ ] Enable pure IPv6 configuration
Input 1 to select, 0 to deselect:
0
press 1 to continue, 2 to quit, 3 to redisplay.
1

Server Launch
Choose server startup mode:
0  [x] Don't start the server
1  [ ] Standalone Mode
2  [ ] Domain Mode
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

Logging Options

Configure the logging levels for Red Hat JBoss Enterprise Application Platform?
0  [x] No
1  [ ] Yes
Input Selection:
0


press 1 to continue, 2 to quit, 3 to redisplay.
1

Configure runtime environment
There are several additional options for configuring Red Hat JBoss Enterprise Application Platform now that the server has been installed. Each option can be individually chosen, and will be configured in the order displayed upon pressing next. Would you like to do this now?
0  [x] Perform default configuration
1  [ ] Perform advanced configuration
Input Selection:
0

press 1 to continue, 2 to quit, 3 to redisplay.
1

[ Starting to unpack ]
[ Processing package: Red Hat JBoss Enterprise Application Platform (1/15) ]
[ Processing package: AppClient (2/15) ]
[ Processing package: Bin (3/15) ]
[ Processing package: Bundles (4/15) ]
[ Processing package: Docs (5/15) ]
[ Processing package: Domain (6/15) ]
[ Processing package: Domain Shell Scripts (7/15) ]
[ Processing package: Modules (8/15) ]
[ Processing package: Standalone (9/15) ]
[ Processing package: Standalone Shell Scripts (10/15) ]
[ Processing package: Welcome Content (11/15) ]
[ Processing package: Red Hat JBoss Enterprise Application Platform Natives (12/15) ]
[ Processing package: Native RHEL7 x86_64 (13/15) ]
[ Processing package: Native Utils RHEL7 x86_64 (14/15) ]
[ Processing package: Native Webserver RHEL7 x86_64 (15/15) ]
[ Unpacking finished ]
[ Starting processing ]
Starting process Logging installation information (1/4)
IzPack variable state written to /opt/jboss-eap/eap6/installation/InstallationLog.txt
Starting process Adding temporary admin user (2/4)
Exit code: 0
Command completed successfully.
Starting process Adding admin user (3/4)
Exit code: 0
Command completed successfully.
Starting process Unpacking natives (4/4)
Command success: cp -rP /opt/jboss-eap/eap6/jboss-eap-6.4/modules /opt/jboss-eap/eap6
Command success: cp /opt/jboss-eap/eap6/jboss-eap-6.4/SHA256SUM /opt/jboss-eap/eap6
Unpacking complete.
Create shortcuts in the Start-Menu (y/n) [y]:n
Installation has completed successfully.
Application installed on /opt/jboss-eap/eap6
Would you like to generate an automatic installation script and properties file? (y/n) [n]:
[ Console installation done ]
```

Verificamos el despliegue de la instalcion examinando el folder
```
[jboss-eap@jboss81 ~]$ ll /opt/jboss-eap/eap6/
total 404
drwxrwxr-x. 3 jboss-eap jboss-eap     27 Apr  6 22:38 appclient
drwxrwxr-x. 4 jboss-eap jboss-eap   4096 Apr  6 22:38 bin
drwxrwxr-x. 3 jboss-eap jboss-eap     20 Apr  6 22:38 bundles
drwxrwxr-x. 5 jboss-eap jboss-eap     52 Apr  6 22:38 docs
drwxrwxr-x. 5 jboss-eap jboss-eap     50 Apr  6 22:38 domain
drwxrwxr-x. 2 jboss-eap jboss-eap   4096 Apr  6 22:38 icons
drwxrwxr-x. 2 jboss-eap jboss-eap     60 Apr  6 22:38 installation
-rw-rw-r--. 1 jboss-eap jboss-eap    419 Mar 27  2015 JBossEULA.txt
-rw-rw-r--. 1 jboss-eap jboss-eap 363815 Mar 27  2015 jboss-modules.jar
-rw-rw-r--. 1 jboss-eap jboss-eap  26530 Mar 27  2015 LICENSE.txt
drwxrwxr-x. 3 jboss-eap jboss-eap     20 Apr  6 22:38 modules
-rw-rw-r--. 1 jboss-eap jboss-eap   1193 Apr  6 22:38 SHA256SUM
drwxrwxr-x. 6 jboss-eap jboss-eap     68 Apr  6 22:38 standalone
drwxrwxr-x. 2 jboss-eap jboss-eap     29 Apr  6 22:38 Uninstaller
-rw-rw-r--. 1 jboss-eap jboss-eap     66 Mar 27  2015 version.txt
drwxrwxr-x. 4 jboss-eap jboss-eap    158 Apr  6 22:38 welcome-content
```

Desde ese mismo terminal, podemos iniciar la instancia (recuerde cambiar la IP a su instancia personal)

```
[jboss-eap@jboss81 ~]$ /opt/jboss-eap/eap6/bin/standalone.sh -b 192.168.100.181 -bmanagement 192.168.100.181
```

En otro terminal, como root, verificamos los puertos abiertos por el proceso java, no cierre el primer terminal porque este ejecuta la instancia en vivo
```
[root@jboss81 ~]# yum install -y net-tools  ^C
[root@jboss81 ~]# netstat -antup | grep LISTEN | grep java
tcp        0      0 192.168.100.181:9990    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:9999    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:8080    0.0.0.0:*               LISTEN      3515/java
tcp        0      0 192.168.100.181:4447    0.0.0.0:*               LISTEN      3515/java
```

Por lo tanto debemos abrir permanente los puertos del firewall
```
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9990/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=9999/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=8080/tcp
success
[root@jboss81 ~]# firewall-cmd --permanent --add-port=4447/tcp
success
[root@jboss81 ~]# firewall-cmd --reload
success
```

Ahora podemos abrir un navegador e intentar conectarnos a la plataforma http://192.168.100.1X1:9990 con el usuario y contraseña de instalacion admin/Passw0rd$

<IMAGEN 01>

Tambien podemos ver la aplicacion defualt de jboss en la urlhttp://192.168.100.1X1:8080

<IMAGEN 02>

























Modificar el sistema jbossX1 para que cuente con el entorno gráfico
```
[root@jboss81 ~]# yum groupinstall "Server with GUI"
[root@jboss81 ~]# init 6
```

Validar la correcta conexión con opciones gráficas con el comando desde su equipo anydesk hacia el jbossX1
```
[student@rhel08 ~]## ssh -X root@192.168.100.181
```
En caso de una conexion incorrecta, tendra el mensaje que X11 forwarding request failed
```
<IMAGEN JBOSS01>

Ahora que cuenta con una conexion en modo grafico, puede descargar el instalador de JBoss 7.4 compatible con la version de java 1.8 instalado automaticamente con la implementacion del modo grafico


Creamos un usuario llamado jboss-eap dedicado a la implementacion y ejecucion del servicio jboss
```
[root@jboss81 ~]# useradd -u 2048 -d /opt/jboss-eap jboss-eap
[root@jboss81 ~]# passwd jboss-eap
```

Ahora desde el equipo anydesk iniciamos una segunda conexion con modo grafico al equipos jbossX1 pero con el usuario nuevo jboss-eap

```
[student@rhel08 ~]## ssh -X jboss-eap@192.168.100.181
```

Desde este terminal ejecutamos la instalacion de JBoss



# subscription-manager register
# subscription-manager list --available
# subscription-manager attach --pool=**************
# subscription-manager repos --enable=rhel-8-for-x86_64-baseos-rpms
# subscription-manager repos --enable=rhel-8-for-x86_64-appstream-rpms
```


En caso de no contar con una suscripción activa, se puede utilizar un repositorio creado a partir del ISO de RHEL 8.2 editando el archivo de configuración de repositorio en la ruta `/etc/yum.repos.d/rhel.repo` con el siguiente contenido:
```text
[BaseOS]
name=BaseOS
enabled=1
baseurl=ftp://192.168.100.203/rhel82/BaseOS
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
[AppStream]
name=AppStream
enabled=1
baseurl=ftp://192.168.100.203/rhel82/AppStream
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
###
```


El comando `dnf repolist` nos permitirá validar la disponibilidad de los repositorios ya sean por suscripción o por ISO

`# dnf repolist`

Como buena practica, el sistema IDM debe contar con una hora sincronizada, para ello habilitar la sincronización con el servidor ntp del salón 192.168.100.200

```
# yum install chrony -y
# vi /etc/chrony.conf
server 192.168.100.200 iburst
# systemctl restart chronyd
# systemctl enable chronyd
# chronyc sources
```

En caso de realizar la conexión remota por una red inestable o que tiende a desconexiones, podemos proteger la conexión con el aplicativo screen

```
# yum install -y ftp://ftp.opennova.pe/instaladores/screen-4.6.2-12.el8.x86_64.rpm
```

Crear conexión
```
# screen -S andy
```

Listar conexión screen, identificar el id ejemplo: 3081**
```
# screen -ls
There is a screen on:
        3081.andy      (Attached)
```

En caso de des-conexión abrir otro terminal y ejecutar el comando indicado para restablecer la conexión, recordar poner el id que se genere en su terminal**
```
# screen -r 3081
```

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

<strong>## Configuración del servidor Red Hat IDM</strong>

Una vez instalado los paquetes necesarios para el servidor Red Hat IDM procedemos a configurar el servicio, para ello primero debemos validar que el servidor cumpla una resolución de nombres básica con el comando `dig`

`# dig +short idm.domain08.net

En caso de no contar un registro DNS podemos utilizar el registro local en el archivo `/etc/hosts` para cumplir con el proceso de instalación hasta que el administrador de red cree el registro en el DNS corporativo

`# echo "192.168.100.18 idm.domain08.net" >> /etc/hosts`

Validamos el nuevo registro

`# cat /etc/hosts`

Para configurar el sistema usamos el tool `ipa-server-install` el cual realiza las preguntas necesarias para generar la configuracion del sistema

`# ipa-server-install`

En caso el dominio ya exista en la red o internet, el instalador nos mostrara la alerta y no permitirá configurar el sistema, en caso se de el error debemos indicarle al sistema que fuerce la configuración a pesar de existir un dominio similar

`# ipa-server-install  --allow-zone-overlap`

Debemos responder las preguntas de instalar con la siguiente configuración sugerida
<br>Do you want to configure integrated DNS (BIND)?: <strong>yes</strong>
<br>Server host name: <strong>idm.domain08.net</strong>
<br>Please confirm the domain name: <strong>domain08.net</strong>
<br>Please provide a realm name: <strong>DOMAIN08.NET</strong>
<br>Directory Manager password: <strong>Passw0rd$</strong>
<br>Password (confirm): <strong>Passw0rd$</strong>
<br>IPA admin password: <strong>Passw0rd$</strong>
<br>Password (confirm): <strong>Passw0rd$</strong>
<br>Do you want to configure DNS forwarders?: <strong>no</strong>
<br>Do you want to search for missing reverse zones?: <strong>no</strong>
<br>Do you want to configure chrony with NTP server or pool address?: <strong>no</strong>
<br>
<br>Finalmente se confirman los cambios
<br>Continue to configure the system with these values?: <strong>yes</strong>

Con la instalación del sistema se debe también aperturar los servicios a través del firewall, para ello configuramos las reglas de firewall de acceso

<br>`# firewall-cmd --permanent --add-service=http`
<br>`# firewall-cmd --permanent --add-service=https`
<br>`# firewall-cmd --permanent --add-service=ldap`
<br>`# firewall-cmd --permanent --add-service=ldaps`
<br>`# firewall-cmd --permanent --add-service=kerberos`
<br>`# firewall-cmd --permanent --add-service=dns`
<br>`# firewall-cmd --permanent --add-service=ntp`
<br>`# firewall-cmd --reload`

Ahora podemos examinar la plataforma ingresando a la ruta `https://idm.domain08.net`, de ser necesario agregar `192.168.100.18 idm.domain08.net` al archivo hosts de su estación de trabajo.

Cambien podemos examinar el estado de los servicios idm con el comando
```
# ipactl status
```

<strong>## Desinstalación del servidor Red Hat IDM</strong>

El proceso de desinstalación permite recuperar el sistema operativo para su uso en otras aplicaciones, para detener los servicios y desinstalarlos del sistema se debe usar el comando:

```
# ipa-server-install --uninstall
```

Posterior la desinstalación, se recomienda reiniciar el sistema para depurar cualquier información en memoria del sistema anterior.

`# init 6`


<strong>## Instalación del servidor Red Hat IDM avanzada</strong>

Conociendo el proceso de instalación, podemos simplificarlo con parámetros avanzados desde la misma instalación, por ejemplo instalemos el sistema con la siguiente linea de comandos analizando las mejoras propuestas por el instructor

`# ipa-server-install --realm=DOMAIN08.NET --domain=domain08.net --ds-password=Passw0rd$ --admin-password=Passw0rd$ --hostname=idm.domain08.net --ip-address=192.168.100.18 --setup-dns --forwarder 192.168.100.200 --reverse-zone=100.168.192.in-addr.arpa --idstart=60000 --idmax=10000000 --allow-zone-overlap --no-ntp` 

De ser necesario, volver a configurar las reglas de firewall
<br>`# firewall-cmd --permanent --add-service=http`
<br>`# firewall-cmd --permanent --add-service=https`
<br>`# firewall-cmd --permanent --add-service=ldap`
<br>`# firewall-cmd --permanent --add-service=ldaps`
<br>`# firewall-cmd --permanent --add-service=kerberos`
<br>`# firewall-cmd --permanent --add-service=dns`
<br>`# firewall-cmd --permanent --add-service=ntp`
<br>`# firewall-cmd --reload`

Una vez instalado el sistema debería realizar respaldos de la infraestructura, podría apoyarse en soluciones de respaldo sobre plataforma de virtualización o en los comandos `ipa-backup` e `ipa-restore` y realizar actualizaciones con el comando `ipa-server-upgrade`

<h3><strong>Laboratorio</strong></h3>
<br>- Instale su propio servidor IDM en su dominio asignado de forma interactiva
<br>- Desinstale el servicio IDM para recuperar el sistema operativo
<br>- Reinicie el sistema
<br>- Instale el servidor IDM de forma automatizada con integración con el servidor DNS del salon(192.168.100.200) y los usuarios tenga el ID desde 70000 hasta 80000



<p><br><a href="idm">volver</a></p>