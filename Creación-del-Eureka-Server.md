
El servidor de discovery estara basado en Eureka de Netflix.

**Creación del Eureka Server**

Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name configserver y pulse en Next, y después capture la siguiente información:

* Group Id:com.microservicio
* Artifact Id: eureka-server
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: eureka-server
* Description: Eureka Server
* Versión: 0.0.1-SNAPSHOT

Pulse en Finish.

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
		name: eureka-server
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
	  port: ${PORT:8761}   # HTTP port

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

	# Configure this Discovery Server
	eureka:
	  instance:
		hostname: localhost
	  client:  # Not a client, don't register with yourself
		registerWithEureka: false
		fetchRegistry: false

Si establecemos la propiedad **spring.cloud.config.failFast = false** se tomara la configuración de este archivo y se levantara el servicio. Establecer la propiedad mencionada a false y contar con el archivo de configuración application.yml es recomendable para ambientes más confiables y/o productivos.

**Configuración del Pom.xml**

Edite el pom de la siguiente manera:

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	  </parent>
	  <artifactId>eureka-server</artifactId>
	  <name>eureka-server</name>
	  <description>Servidor Eureka</description>
	  
	   <properties>
			<java.version>1.8</java.version>
			<spring-boot-admin.version>2.2.3</spring-boot-admin.version>
	  </properties>
	  
		<dependencies>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-undertow</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-config-client</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-actuator</artifactId>
			</dependency>
			<dependency>
			   <groupId>de.codecentric</groupId>
			   <artifactId>spring-boot-admin-starter-client</artifactId>
			   <version>${spring-boot-admin.version}</version>
			</dependency>
		</dependencies>
		
		  <build>
			<plugins>
				<plugin>
					<groupId>org.springframework.boot</groupId>
					<artifactId>spring-boot-maven-plugin</artifactId>
					<executions>
						<execution>
							<goals>
								<goal>repackage</goal>
							</goals>
						</execution>
					</executions>
				</plugin>
				<plugin>
					<groupId>org.apache.maven.plugins</groupId>
					<artifactId>maven-compiler-plugin</artifactId>
					<configuration>
						<source>${java.version}</source>
						<target>${java.version}</target>
					</configuration>
				</plugin>
			</plugins>
		</build>

	</project>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project, luego vaya a Maven clean y después a Maven install.