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

Volvemos a examinar los subsistemas y ya podemos visualizar el MESSAGING

Este subsistema trae un server default el cual permitirá la interconexión vía JMS
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss101.png?raw=true"></p>

En el server default podemos ver los Connecions
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss102.png?raw=true"></p>

Con el instructor examine las propiedades de esta sección, donde destacan los Connection Factory
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss103.png?raw=true"></p>

Otra seccion que debemos revisar son los Destinations
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss104.png?raw=true"></p>

Dentro de esta seccion destaca los JMS Queue los cuales son los puntos críticos al momento de derivar nuestras peticiones de aplicaciones
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss105.png?raw=true"></p>

Podemos examinar las estadísticas de consumo de las colas en la seccion de RUNTIME
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss106.png?raw=true"></p>

Con el jboss-cli podemos crear colas nuevas
```
/subsystem=messaging-activemq/server=default/jms-queue=TestQ/:add(entries=["java:/jboss/exported/jms/queue/TestQ"])

/subsystem=messaging-activemq/server=default/jms-queue=testQueue/:add(entries=["jboss/exported/jms/queue/test"])
```

También podemos crear nuevos ConnectionFactory
```
/subsystem=messaging-activemq/server=default/connection-factory=MyConnectionFactory:add(entries=[java:/MyConnectionFactory],connectors=[in-vm])
/subsystem=messaging-activemq/server=default/connection-factory=MyConnectionFactory:write-attribute(name=thread-pool-max-size,value=40)
reload
```

Verificamos la creación de los recursos nuevos
```
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss107.png?raw=true"></p>
<p align="center"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/jboss_images/jboss108.png?raw=true"></p>
```



