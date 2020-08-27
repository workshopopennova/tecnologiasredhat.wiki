<h1>Entendimiento y gestión de organizaciones</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de organizaciones y ubicaciones en Red Hat Satellite como solución de administración, monitoreo y despliegue de Red Hat Enteprise Linux.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y planificación de Organizaciones y Ubicaciones en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Introducción a Red Hat Satellite. (Teórico)
<br>- Identificar componentes de Red Hat Satellite. (Teórico)
<br>- Planificar escenarios de despliegue. (Teórico)
</p>
<p>
<strong>Laboratorios:</strong>
</p>

# Introducción a Red Hat Satellite. (Teórico)
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat106.png?raw=true"></p>

**¿Que es Red Hat Satellite?**
<br>
<br>Red Hat Satellite es una solución de administración de sistemas que hace que la infraestructura de Red Hat sea más fácil de implementar, escalar, administrar y mantener en entornos físicos, virtuales y en la nube. Esta herramienta de administración ayuda a los usuarios a aprovisionar, configurar y actualizar sistemas para que sigan funcionando de manera eficiente, con seguridad y en cumplimiento con varios estándares. Al automatizar la mayoría de las tareas de mantenimiento del sistema, Red Hat Satellite ayuda a las organizaciones a aumentar la eficiencia, reducir los costos operativos y permitir que TI responda mejor a las necesidades comerciales estratégicas.

# Identificar componentes de Red Hat Satellite. (Teórico)


<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat500.png?raw=true"width="800" height="400"></p>

### **Foreman**
Foreman es una aplicación de código abierto que se utiliza para el aprovisionamiento y la gestión del ciclo de vida de sistemas físicos y virtuales. Foreman configura automáticamente estos sistemas utilizando varios métodos, incluidos los módulos kickstart y Puppet. Foreman también proporciona datos históricos para informes, auditorías y resolución de problemas.

### **Katello**
Katello es un complemento de Foreman para la gestión de suscripciones y repositorios. Proporciona un medio para suscribirse a los repositorios de Red Hat y descargar contenido. Puede crear y administrar diferentes versiones de este contenido y aplicarlas a sistemas específicos dentro de las etapas definidas por el usuario del ciclo de vida de la aplicación.

### **Candlepin**
Candlepin es un servicio dentro de Katello que se encarga de la gestión de suscripciones.

### **Pulp**
Pulp es un servicio dentro de Katello que se encarga de la gestión de contenido y repositorios. Pulp asegura un espacio de almacenamiento eficiente al no duplicar los paquetes RPM incluso cuando lo solicitan Content Views en diferentes organizaciones.

### **Hammer**
Hammer es una herramienta CLI que proporciona equivalentes de línea de comandos y shell de la mayoría de las funciones de la interfaz de usuario web.

**REST API**
Red Hat Satellite 6 incluye un servicio de API RESTful que permite a los administradores y desarrolladores del sistema escribir scripts personalizados y aplicaciones de terceros que interactúan con Red Hat Satellite.

### **Puppet**
Red Hat Satellite 6 incluye paquetes Puppet compatibles. El programa de instalación permite a los usuarios instalar y configurar Puppet Masters como parte de Red Hat Satellite Capsule Servers. Un módulo Puppet, que se ejecuta en un Puppet Master en Red Hat Satellite Server o Satellite Capsule Server, también es compatible con Red Hat.

## Arquitecturas de cliente compatibles

**Soporte de gestión de contenido**

|Plataforma | Arquitecturas |
| --- | --- |
|Red Hat Enterprise Linux 8| x86_64, ppc_64, s390x |
|Red Hat Enterprise Linux 7| x86_64, ppc64 (BE), ppc64le, aarch64, s390x|
|Red Hat Enterprise Linux 6|x86_64, i386, s390x, ppc64 (BE)|
|Red Hat Enterprise Linux 5|x86_64, i386, s390x|

**Soporte de aprovisionamiento de host**

|Plataforma | Arquitecturas |
| --- | --- |
|Red Hat Enterprise Linux 8 | x86_64 |
|Red Hat Enterprise Linux 7 | x86_64 |
|Red Hat Enterprise Linux 6 | x86_64, i386 |
|Red Hat Enterprise Linux 5 | x86_64, i386 |

**Gestión de la configuración - Soporte Puppet 5**

|Plataforma | Arquitecturas |
| --- | --- |
|Red Hat Enterprise Linux 8 | x86_64, ppc_64, s390x|
|Red Hat Enterprise Linux 7 | x86_64, aarch64, ppc64le|
|Red Hat Enterprise Linux 6 | x86_64, i386|
|Red Hat Enterprise Linux 5 | x86_64, i386|

# Planificar escenarios de despliegue. (Teórico)
### **Arquitectura del sistema Red Hat Satellite 6**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat101.png?raw=true" width="850" height="600"></p>


### **Topología de satélite con cápsula interna**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat103.png?raw=true" width="850" height="600"></p>

### **Topología de satélite con cápsula aislada**
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat102.png?raw=true" width="850" height="600"></p>