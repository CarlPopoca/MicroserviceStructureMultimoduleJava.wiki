
**Creación del Config Server**

Nos permitirá centralizar y delegar en un servicio la provisión de la configuración de todos nuestros microservicios.

El servidor de configuración con Spring Cloud Config proveera de la configuración a los demás componentes de forma remota y centralizada, sera por medio
de archivos yml.

Vaya a File > New > Other > Maven Module > Spring Starter Projec y pulse en Next, luego capture la siguiente información:

* Name: config-server
* Type: Maven
* Java Version: 8
* Packaging: Jar
* Language: Java
* Group: com.microserviciojava.structure
* Artifact: configserver
* Version: 0.0.1-SNAPSHOT
* Description: Config Server
* Package: com.microserviciojava.structure.configserver

Pulse en Next, luego en Spring Cloud Config seleccione Config Server y pulse en Next, y después en Finish.

**Configuración de Undertow**

Vaya al pom.xml y dentro de dependencies agregue lo siguiente:

	<dependency>
	   <groupId>org.springframework.boot</groupId>
	   <artifactId>spring-boot-starter-undertow</artifactId>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

** Configuración del Spring cloud config Server**

Verifique en el pom.xml que se haya añadido la siguiente dependencia dentro de dependencies, de lo contrario agreguela:

	<dependency>  
	   <groupId>org.springframework.cloud</groupId>
	   <artifactId>spring-cloud-config-server</artifactId>
	</dependency> 

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

** Configuración del Spring cloud dependencies**

Verifique en el pom.xml que se haya añadido la siguiente dependencia dentro de dependencies del depdendency management, de lo contrario agreguela:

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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Configuración de Maven 1.8**

Vamos a agregar en el pom.xml el plugin de maven dentro de la sección plugins del build:

	<plugin>
	   <groupId>org.apache.maven.plugins</groupId>
	   <artifactId>maven-compiler-plugin</artifactId>
	   <version>3.8.1</version>
	   <configuration>
	      <source>1.8</source>
	      <target>1.8</target>
	   </configuration>
	</plugin>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project, debe actualizar el JRE System Library a JavaSE 1.8.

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
	    <logger name="com.atsistemas" level="DEBUG" />
	</configuration>  
