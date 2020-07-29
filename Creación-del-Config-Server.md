
**Creación del Config Server**

Nos permitirá centralizar y delegar en un servicio la provisión de la configuración de todos nuestros microservicios.

El servidor de configuración con Spring Cloud Config proveera de la configuración a los demás componentes de forma remota y centralizada, sera por medio
de archivos yml.

Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name configserver y pulse en Next, y después capture la siguiente información:

* Group Id:com.microservicio
* Artifact Id: domain
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: configserver
* Description: Config Server
* Versión: 0.0.1-SNAPSHOT

Pulse en el botón Finish.

**Configuración del Pom**

Vaya al pom.xml y edite de la siguiente manera:

	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	</parent>

	<artifactId>configserver</artifactId>
	<name>configserver</name>
	<description>Config Server</description>

	<properties>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-config-server</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-undertow</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-bus-amqp</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-config-monitor</artifactId>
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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project, luego vaya a Maven clean y después a Maven install.

**Configuración de la clase application**

Es necesario agregar la anotación @EnableConfigServer en la clase application para habilitar el servicio Config Server.

Vaya a la clase ConfigServerApplication y agregue la anotación @EnableConfigServer, quedara de la siguiente forma:

	package com.microserviciojava.structure.configserver;

	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.cloud.config.server.EnableConfigServer;

	@EnableConfigServer
	@SpringBootApplication
	public class ConfigServerApplication {

		public static void main(String[] args) {
		   SpringApplication.run(ConfigServerApplication.class, args);
		}
	}

**Agregar archivo application.yml**

Para especificar donde se encuentra el repositorio git que contendra todas los archivos config tenemos que crear un archivo application.yml en la siguiente ruta src/main/resources con la siguiente información:

	server:  
	  port: 8888
	spring:  
	  application:
		name: configserver  
	  cloud:
		config:
		  server:
			git:
			  uri: https://github.com/CarlPopoca/MicroservicioConfig
			  
	logging:  
	  file: logs/${spring.application.name}.log
	  level:
		com.netflix.discovery: 'OFF'
		org.springframework.cloud: 'DEBUG'
		com.microserviciojava: 'DEBUG'

server.port: Indica el puerto donde arrancará el servidor.

spring.application.name: el nombre de la aplicación.

spring.cloud.config.server.git.uri: La ruta del repositorio de configuración.

Si quisieramos mantaner estos ficheros en filesystem sería algo así:

	spring:  
	  cloud:
		config:
		  server:
			native:
			  searchLocations:${HOME}/configserver

Y tendríamos que tener también la siguiente property:

	spring:  
	  profiles:
		active: native

**Configuración de logging**

Vamos a la ruta src/main/resources y agreguemos el archivo logback.xml con el siguiente contenido:

	<configuration>  
	    <include resource="org/springframework/boot/logging/logback/base.xml" />
	    <logger name="org.springframework.web" level="DEBUG" />
	    <logger name="com.microservicio" level="DEBUG" />
	</configuration>  
