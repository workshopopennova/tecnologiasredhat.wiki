<h1>Gestión de auditoria</h1>

<p>
<strong>Meta:</strong>
<br>Implementar soluciones de auditoria
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar AIDE
<br>- Implementar AUDIT
<br>- Implementar SYSLOG
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Instalar AIDE</strong>
<br><strong>- Establecer HBCA</strong>
<br><strong>- Validación de la regla SUDO</strong>
<br><strong>- Gestión de equipos</strong>

</p>

<strong>Requisitos:</strong>
<br><strong>- Servidor IDM</strong>
<br><strong>- Cliente IDM</strong><br>
</p>

<h3><strong>## Instalar AIDE</strong></h3>

AIDE ( Advanced Intrusion Detection Environment ) es una herramienta de detección de intrusos de código abierto, pequeña pero potente, que utiliza reglas predefinidas para verificar la integridad de archivos y directorios en sistemas operativos tipo Unix como Linux

<br>`# dnf -y install aide`
<br>`# vi /etc/aide.conf`
<br>`# aide --init`
<br>`# cp -p /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz`
<br>`# aide --check`
<br>`# chmod 777 /root/anaconda-ks.cfg`
<br>`# aide --check`
<br>`# aide --update`
<br>`# vi /etc/cron.d/aide`
<br>`# 00 01 * * * root /usr/sbin/aide --update | mail -s 'Daily Check by AIDE' root`


<p><br><a href="idm">volver</a></p>








