

Crear un repositorio en github con nombre MicroservicioConfig donde se almacenaran los archivos yml de configuración.

**Creación del archivo de configuración de Eureka Server**

Haga un archivo llamado eureka-server.yml con el siguiente contenido:

    server:
      port: ${EUREKA_SERVER_PORT:8761}   # HTTP port
      
    logging:
      file: logs/${spring.application.name}.log
      level:
        com.netflix.discovery: 'OFF'
        org.springframework.cloud: 'INFO'
        org.springframework.web: 'INFO'
        com.microservicio: 'DEBUG'

    # Configure this Discovery Server
    eureka:
      instance:
        hostname: localhost
        prefer-ip-address: true
      client:  # Not a client, don't register with yourself
        registerWithEureka: false
        fetchRegistry: false
      server:
        enableSelfPreservation: false
        
    spring:
      boot:
        admin:
          client:
            url: http://localhost:9999
            username: admin
            password: admin

La propiedad server.port define el puerto donde arrancará Eureka.

**Creación del archivo de configuración del microservicio**

Haga un archivo llamado microservicio.yml con el siguiente contenido:

    # HTTP Server
    server:
      port: ${PORT:3333}   # HTTP port

    # Discovery Server Access
    eureka:
      client:
        serviceUrl:
          defaultZone: http://localhost:8761/eureka/

    spring:
      boot:
        admin:
          client:
            url: http://localhost:9999
            username: admin
            password: admin
          
    logging:
      file: logs/${spring.application.name}.log
      level:
        com.netflix.discovery: 'OFF'
        org.springframework.cloud: 'INFO'
        org.springframework.web: 'INFO'
        com.microservicio: 'DEBUG'

**server.port**: Indica el puerto en el que el servicio arrancará. Podemos definir un puerto aleatorio con el valor 0, puesto que ahora quien quiera consumir el servicio no necesita saber su url, solamente consultar a Eureka.

**eureka.client.serviceUrl.defaultZone**: Indica el endpoint de Eureka.

**Creación del archivo de configuración del cliente del microservicio**

Haga un archivo llamado microservicioclient.yml con el siguiente contenido:

    server:  
      port: ${PORT:2222}

    eureka:  
      client:
        serviceUrl:
          defaultZone: http://localhost:8761/eureka/
          
    logging:
      file: logs/${spring.application.name}.log
      level:
        com.netflix.discovery: 'OFF'
        org.springframework.cloud: 'INFO'
        org.springframework.web: 'INFO'
        com.microservicio: 'DEBUG'
        
    microservicio:
      contact:
        name: microservicio
        findAllUrl: http://${microservicio.contact.name}/contact/findall/
        saveUrl: http://${microservicio.contact.name}/contact/save/
        deleteUrl: http://${microservicio.contact.name}/contact/delete/

    spring:
      rabbitmq:
        host: localhost
        port: 5672
        username: guest
        password: guest  
      boot:
        admin:
          client:
            url: http://localhost:9999
            username: admin
            password: admin
        
	   
* server.port: indica el puerto donde queremos que escuche el servicio. Su valor será provisionado por una variable de sistema o por parámetro (en 
     ausencia de valor tomará 2222 por defecto).
* eureka.client.serviceUrl.defaultZone: define el endpoint de Eureka.
* structure.contact.name: establece el nombre del microservicio que queremos invocar.
* structure.contact.findAllUrl: establece la url de la operacion findAll de contact que queremos invocar.
* structure.contact.saveUrl: establece la url de la operacion save de contact que queremos invocar.
* structure.contact.deleteUrl: establece la url de la operacion delete de contact que queremos invocar.

**Creación del archivo de configuración del Admin Server**

Haga un archivo llamado admin-server.yml con el siguiente contenido:

    # HTTP Server
    server:
      port: ${ADMIN_SERVER_PORT:9999}   # HTTP port
      
    # Discovery Server Access
    eureka:
      client:
        serviceUrl:
          defaultZone: http://localhost:8761/eureka/
         # defaultZone: ${EUREKA_ENDPOINT}
      instance:
         preferIpAddress: true
       
    #Security
    spring:
      security:
        user:
          name: admin
          password: admin
      application:
        name: admin-server  

