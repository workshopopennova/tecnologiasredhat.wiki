<h1>Actualización de un sistema cliente</h1>

<p>
<strong>Meta:</strong>
<br>Conocer el flujo de actualización de un sistema cliente
</p>
<p>
<strong>Objetivos:</strong>
<br>- Registar un sistema RHEL cliente
<br>- Aplicar actualizaciones del sistema RHEL cliente
</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de clientes de satellite
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Registrar un sistema RHEL a la plataforma Satellite</strong>
<br><strong>- Gestión de actualizaciones de un sistema cliente</strong>
<br><strong>- Ejercicio propuesto 01</strong>
<br><strong>- Ejercicio propuesto 02</strong>
<br><strong>- Ejercicio propuesto 03</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>
<br><strong>- RHEL client</strong>

<h3><br><strong>## Registrar un sistema RHEL a la plataforma Satellite</strong></h3>

Desde la linea de comandos descargamos los requisitos para registrar el sistema cliente
<br>`# curl --insecure --output katello-ca-consumer-latest.noarch.rpm https://satellite.opennova.pe/pub/katello-ca-consumer-latest.noarch.rpm`
<br>`# yum localinstall katello-ca-consumer-latest.noarch.rpm`

Registramos el sistema usando el Activation Key `rhel8` que ya fue creador por el administrador
<br>`# subscription-manager register --org="Default_Organization" --activationkey="rhel8" --force`

Debera validar que tenga al menos 3 repostorios: Base, AppStream y Tools de Satellite con el comando
<br>`# yum repolist`

En caso de no tener los repositorios activados, hacerlo manualmente con:
<br>`# subscription-manager repos --enable=rhel-8-for-x86_64-appstream-rpms`
<br>`# subscription-manager repos --enable=rhel-8-for-x86_64-baseos-rpms`
<br>`# subscription-manager repos --enable=satellite-tools-6.7-for-rhel-8-x86_64-rpms`

Instalamos los agentes de katello
<br>`# yum -y install katello-host-tools`
<br>`# yum -y install katello-host-tools-tracer`
<br>`# yum -y install katello-agent`

<h3><br><strong>## Gestión de actualizaciones de un sistema cliente</strong></h3>

Validamos la cantidad de erratas descubiertas en el servidor, tome nota de estos datos
<br>`# yum list-security`

Si queremos validar el detalle de esas actualizaciones usamos
<br>`# yum list-security info`

Seleccionamos una actualizacion del tipo bugfix para corregirlas
<br>`# yum update --advisory=RHBA-2020:3009`

Vuelva a validar la cantidad de erratas descubiertas en el servidor y compare con el dato anterior
<br>`# yum list-security`
