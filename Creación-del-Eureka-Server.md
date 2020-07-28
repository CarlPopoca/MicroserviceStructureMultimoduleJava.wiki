
El servidor de discovery estara basado en Eureka de Netflix.

**Creación del Eureka Server**

Vaya a File> New > Spring Starter Project y pulse en Next, después capture la siguiente información:

* Name: eurekaserver
* Type: Maven
* Java Version: 8
* Packaging: Jar
* Language: Java
* Group: eurekaserver
* Version: 0.0.1-SNAPSHOT
* Description: Eureka Server
* Package: com.microserviciojava.structure.eurekaserver

Pulse en Next, luego en Spring Cloud Discovery Eureka Server y pulse en Next, y después en Finish.

**Configuración de la clase application**

Es necesario agregar la anotación @EnableEurekaServer en la clase application para habilitar el servicio.

Vaya a la clase EurekaserverApplication y agregue la anotación @EnableEurekaServer, quedara de la siguiente forma:

	package com.microserviciojava.structure.eurekaserver;

	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	
	import org.springframework.cloud.netflix.eureka.server.EnableEurekaServer;

	@EnableEurekaServer
	@SpringBootApplication
	public class EurekaserverApplication {

		public static void main(String[] args) {
		   SpringApplication.run(EurekaserverApplication.class, args);
		}

	}

**Configuración del archivo bootstrap.yml**

Vaya a src/main/resources y agregue un archivo con el nombre bootstrap.yml con el siguiente contenido.

	spring:  
	  application:
		name: eurekaserver
	  cloud:
		config:
		  failFast: true
		  uri: http://config-server:8888

Es importante incluir este fichero en todos los servicios, ya que ahora queremos que reciban su configuración de forma remota del config server. Para ello necesitamos en tiempo de arranque las siguientes propiedades:

**spring.application.name** define el nombre de la aplicación. Con este nombre se registrará en Eureka y por defecto será el nombre del fichero de configuración que el configserver va a leer para esa aplicación.

**spring.cloud.config.failFast=true** establecemos que el servicio falle en tiempo de arranque si por alguna razón no le es provista su configuración desde el configserver. Una práctica común es establecer esta property a false y añadir al servicio un fichero properties con los valores por defecto de su configuración. De esta manera podemos prevenir que el servicio no arranque si por ejemplo consideraramos este servicio crítico en nuestra infraestructura.

spring.cloud.config.uri define el endpoint del servicio de configuración.

**Configuración del archivo application.yml**

Vaya a src/main/resources y agregue un archivo con el nombre application.yml con el siguiente contenido:

	#Configuration for failfast=false

	# HTTP Server
	server:
	  port: ${PORT:1111}   # HTTP port
	  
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
	  client:  # Not a client, don't register with yourself
		registerWithEureka: false
		fetchRegistry: false

Si establecemos la propiedad **spring.cloud.config.failFast = false** se tomara la configuración de este archivo y se levantara el servicio. Establecer la propiedad mencionada a false y contar con el archivo de configuración application.yml es recomendable para ambientes más confiables y/o productivos.

**Configuración de la libreria de Eureka Server**

Si no se agrego la dependencia al crear el proyecto seleccionando el Spring Cloud Discovery Eureka Server agregue en el pom.xml dentro de la sección de dependencies lo siguiente:

	<dependency>
		<groupId>org.springframework.cloud</groupId>
		<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
	</dependency>

**Configuración de la libreria Spring Cloud dependencies**

Si no se agrego la dependencia al crear el proyecto agregue en el pom.xml lo siguiente:

	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>Hoxton.SR6</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
		</dependencies>
	</dependencyManagement>
