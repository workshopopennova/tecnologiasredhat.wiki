<h1>Subsistemas avanzados</h1>

<p>
<strong>Meta:</strong>
<br>Entender el JMS
</p>
<p>
<strong>Objetivos:</strong>
<br>- Desplegar usuario, grupos y roles via GUI
</p>
<p>

<strong>Requisitos:</strong>
<br><strong>- JBoss desplegado</strong>
</p>


<strong><h3>## Subsistema Messaging</h3></strong>

Antes de iniciar la configuracion del subsistema messging busquemos el subsistema en la consola de JBoss, no lo encontrara porque no esta disponible en el perfil estándar, por lo que deberemos cambiar al perfil full, primero hacemos un respaldo de ese perfil
```
[jboss-eap@server02 ~]$ cd standalone/confguration
[jboss-eap@server02 ~]$ cd cp standalone-full.zml standalone-full-xml.orirg
```

Luego cambiamos el archivo de configuracion de standalone.xml a standalone-full.xml y reiniciamos el servicio
```
[root@jboss82 ~]# vi /etc/default/jboss-eap.conf
JBOSS_CONFIG=standalone-full.xml
[root@jboss82 helloworld-jms]# systemctl stop jboss-eap-rhel
[root@jboss82 helloworld-jms]# systemctl start jboss-eap-rhel
```

Con el jboss-cli modificamos al interface de 127.0.0.1 a la IP de jbossX2
```
[jboss-eap@server02 ~]$ jboss-cli.sh
You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
[disconnected /] connect 127.0.0.1
[standalone@127.0.0.1:9990 /] /interface=public/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@127.0.0.1:9990 /] /interface=management/:write-attribute(name=inet-address,value=192.168.100.182)
{
    "outcome" => "success",
    "response-headers" => {
        "operation-requires-reload" => true,
        "process-state" => "reload-required"
    }
}

[standalone@127.0.0.1:9990 /] reload
Failed to establish connection in 6011ms

[disconnected /] connect 192.168.100.182
[standalone@192.168.100.182:9990 /]
```





```



