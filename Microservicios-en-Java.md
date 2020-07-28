

## Microservicios


Los siguientes son los componentes que se necesitan:

**Configuration server**

El Servidor de configuración central se encargara de centralizar y proveer remotamente la configuración a cada microservicio.
Esta configuración se mantiene convencionalmente en un repositorio Git, lo que nos permitirá gestionar su propio ciclo de vida y versionado.

**Discovery server**

El servicio de registro y descubrimiento se encarga de proveer los endpoints de los servicios para su consumo. Todo microservicio se registrara automáticamente en el tiempo de bootstrap.

**Load Balancer**

El balanceador de carga permite el balanceo entre distintas instancias de forma transparente a la hora de consumir un servicio.

**Circuit braker**

Tolerancia a fallos mediante este patrón se conseguira que cuando se produzca un fallo, este no se proprague en cascada por todo el pipe de llamadas, y poder gestionar el error de forma controlada a nivel local del servicio donde se produjo.

**Edge Server**

Servidor perimetral - exposición de servicios, sera un gateway en el que se expondran los servicios a consumir.

**Log management**

Es necesario centralizar los logs. Pues seria inviable la consulta de cada log individual de cada uno de los microservicios.


Adicionalmente también son interesantes los dos siguientes componentes:


**Servidor de autorización**

Para implementar la capa de seguridad (recomendable en la capa de servicios API)

**Monitorización**

Es interesante el poder disponer de mecanismos y algún dashboard para monitorizar aspectos de salud, carga de trabajo...

