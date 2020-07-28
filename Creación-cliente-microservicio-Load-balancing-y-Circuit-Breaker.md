
**Load balancing**

Se necesitara balancear las peticiones a los microservicios es decir tendremos varias instancias del microservicio y el microservicio cliente eligira la instancia que menor carga de trabajo tenga para proporcionar las peticiones eficientemente.

**Circuit Braker**

Mediante este patrón implementaremos un mecanismo tolerante a fallas.

**Creación del microservicio cliente balanceador**

Este microservicio consumira al microservicio que creamos y gestionar el balanceo mediante el template RESTtemplate de Spring que integra ribbon y los errores mediante hystrix.

Este microservicio también obtendra su configuración mediante el config server.

Vaya a File > New > Spring Starter Project y luego capture la siguiente información:

* Name: microservicioclient
* Type: Maven
* Java Version: 8
* Packaging: Jar
* Language: Java
* Group: com.microserviciojava.structure
* Artifact: microservicioclient
* Version: 0.0.1-SNAPSHOT
* Description: Cliente del microservicio
* Package: com.microserviciojava.structure.microservicioclient

Pulse en Next, luego pulse en Next y después en Finish.

**Configuración de Hystrix**

Vaya al pom y dentro de la sección de dependencies agregue lo siguiente:

	<dependency>  
		<groupId>org.springframework.cloud</groupId>
		<artifactId>spring-cloud-starter-hystrix</artifactId>
		 <version>1.4.7.RELEASE</version>
	</dependency>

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

**Configuración de Spring web**

Vamos a agregar en el pom.xml dentro de la sección de dependencies lo siguiente:

	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-web</artifactId>
		<version>2.3.1.RELEASE</version>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Configuración de swagger**

Vamos a agregar en el pom.xml dentro de la sección de dependencies lo siguiente:

	<dependency>
		<groupId>io.springfox</groupId>
		<artifactId>springfox-swagger-ui</artifactId>
	</dependency>
	
	<dependency>
		<groupId>io.springfox</groupId>
		<artifactId>springfox-swagger2</artifactId>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Configuración de la clase principal de aplicación**

Vaya a clase principal del aplicativo que contiene el método main y editela agregando lo siguiente:

	package com.microserviciojava.structure.microservicioclient;

	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
	import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

	@SpringBootApplication
	@EnableDiscoveryClient
	@EnableCircuitBreaker
	public class MicroservicioclientApplication {

		public static void main(String[] args) {
			SpringApplication.run(MicroservicioclientApplication.class, args);
		}

	}