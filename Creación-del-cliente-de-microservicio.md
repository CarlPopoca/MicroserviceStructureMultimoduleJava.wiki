El cliente consumira el microservicio usando RESTtemplate de Spring que integra ribbon con capacidad de Balanceo para ocupar la instancia del microservicio que menor procesamiento consuma, y así poder ofrecer una mayor disponibilidad.

Esta es una manera gestiónar replicas de microservicios y balancear las solicitudes, otra manera realizar lo comentado es ocupando Kubernetess y contenedores docker.

El cliente también conseguira su configuración a través del config server y se registrara en Eureka en tiempo de bootstrap.

**Load balancing**

Se necesitara balancear las peticiones a los microservicios es decir tendremos varias instancias del microservicio y el microservicio cliente eligira la instancia que menor carga de trabajo tenga para proporcionar las peticiones eficientemente.

**Circuit Braker**

Mediante este patrón implementaremos un mecanismo tolerante a fallas.

**Creación del cliente del microservicio**

Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name microservicioclient y pulse en Next, y después capture la siguiente información:

* Group Id: com.microservicio
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: microservicioclient
* Descriptión: Cliente del microservicio

Pulse el botón Finish.

**Configuración del pom**

Vaya al pom y edite de la siguiente manera:

	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	  </parent>
	  <artifactId>microservicioclient</artifactId>
	  <name>microservicioclient</name>
	  <description>Cliente de microservicio</description>
	  
	   <properties>
			<java.version>1.8</java.version>
	   </properties>
		
	   <dependencies>
			<dependency>
				<groupId>com.microservicio</groupId>
				<artifactId>service</artifactId>
				<version>0.0.1-SNAPSHOT</version>
			</dependency>
			
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-web</artifactId>
			</dependency>
			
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
				<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
		   </dependency>
		   
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-actuator</artifactId>
			</dependency>
			
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
			</dependency>
			
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-bus-amqp</artifactId>
			</dependency>
			
		   <!-- Librerias de Swagger -->
		   <dependency>  
				<groupId>io.springfox</groupId>
				<artifactId>springfox-swagger-ui</artifactId>
			</dependency>  
			
			<dependency>  
				<groupId>io.springfox</groupId>
				<artifactId>springfox-swagger2</artifactId>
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


