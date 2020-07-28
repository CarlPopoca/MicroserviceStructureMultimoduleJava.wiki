

Crear un repositorio en github con nombre MicroservicioConfig donde se almacenaran los archivos yml de configuración.

**Creación del archivo de configuración de Eureka Server**

Haga un archivo llamado eureka-server.yml con el siguiente contenido:

	server:
	  port: ${EUREKA_SERVER_PORT:1111}   # HTTP port
	  
	logging:
	  file: logs/${spring.application.name}.log
	  level:
		com.netflix.discovery: 'OFF'
		org.springframework.cloud: 'INFO'
		org.springframework.web: 'INFO'
		com.microserviciojava: 'DEBUG'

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

La propiedad server.port define el puerto donde arrancará Eureka.

**Creación del archivo de configuración del microservicio**

Haga un archivo llamado microserviciocontacts.yml con el siguiente contenido:

	# HTTP Server
	server:
	  port: ${PORT:3333}   # HTTP port

	# Discovery Server Access
	eureka:
	  client:
		serviceUrl:
		  defaultZone: http://localhost:1111/eureka/
		  
	logging:
	  file: logs/${spring.application.name}.log
	  level:
		com.netflix.discovery: 'OFF'
		org.springframework.cloud: 'INFO'
		org.springframework.web: 'INFO'
		com.microserviciojava: 'DEBUG'

**server.port**: Indica el puerto en el que el servicio arrancará. Podemos definir un puerto aleatorio con el valor 0, puesto que ahora quien quiera consumir el servicio no necesita saber su url, solamente consultar a Eureka.

**eureka.client.serviceUrl.defaultZone**: Indica el endpoint de Eureka.

**Creación del archivo de configuración del cliente del microservicio**

Haga un archivo llamado microservicioclient.yml con el siguiente contenido:

	server:  
	  port: ${PORT:2222}

	eureka:  
	  client:
		serviceUrl:
		  defaultZone: http://localhost:1111/eureka/

	structure:  
	  contact:
		name: microserviciocontacts-service
		findAllUrl: http://${structure.contact.name}/contact/findall/
		saveUrl: http://${structure.contact.name}/contact/save/
		deleteUrl: http://${structure.contact.name}/contact/delete/

* server.port: indica el puerto donde queremos que escuche el servicio. Su valor será provisionado por una variable de sistema o por parámetro (en 
     ausencia de valor tomará 2222 por defecto).
* eureka.client.serviceUrl.defaultZone: define el endpoint de Eureka.
* structure.contact.name: establece el nombre del microservicio que queremos invocar.
* structure.contact.findAllUrl: establece la url de la operacion findAll de contact que queremos invocar.
* structure.contact.saveUrl: establece la url de la operacion save de contact que queremos invocar.
* structure.contact.deleteUrl: establece la url de la operacion delete de contact que queremos invocar.