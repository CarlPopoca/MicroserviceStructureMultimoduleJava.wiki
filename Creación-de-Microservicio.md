
**Creación del microservicio**

Vaya a File>New>Other>Spring Boot>Spring Starting Project y pulse en Next.

Capture la siguiente información:

* Type:  Maven
* Packaging: jar
* Java Version: 8
* Language: Java
* Group: com.microservicio
* Artifact: microservicio
* Name: microservicio
* Descriptión: Microservicio Java
* Package: com.microservicio

Pulse el botón siguiente y seleccione la versión de spring boot más actual recomendable, en mi caso la 2.3.1 y luego pulse en Finish.

Después de generarse el proyecto realice los siguientes pasos:

* clic derecho sobre el nombre del proyecto>Run As>Maven clean
* clic derecho sobre el nombre del proyecto>Run As>Maven install

Si llega a salir error de JRE debe seleccionar el JDK de la versión 8, para seleccionarlo siga los siguientes pasos:

* clic derecho sobre JRE System Library y de un clic en el botón Installed JREs
* clic en el botón Add y luego clic en Standard VM
* clic en el botón Directory y busque la carpeta donde se instalo el JDK en mi caso es C:\Program Files\Java\jdk1.8.0_201, y pulse el botón Finish.
* Elimine la referencia al JRE y marque la referencia al JDK 1.8 que acaba de agregar.

Para ejecutar la aplicación haga un clic derecho sobre la clase que contiene el método main, en mi caso se llama MicroserviciojavaApplication, luego de clic en Run as> Java application, así es como se ejecutan estas aplicaciones, por default levantara la levantara en un servidor Tomcat y el puerto que le asignara sera el 8080,  la url sera http://localhost:8080 y hasta este punto se arrojara un error porque la aplicación no cuenta con un servición REST.

Repositorio Central de Maven.

   https://mvnrepository.com/repos/central

**Configuración del archivo pom.xml**

Editar el archivo pom.xml añadiendo:

	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	  </parent>
	  <artifactId>microservicio</artifactId>
	  <name>microservicio</name>
	  
	  <properties>
			<java.version>1.8</java.version>
			<spring-boot-admin.version>2.2.3</spring-boot-admin.version>
	  </properties>
		
	  <dependencies>
		  <dependency>
				<groupId>com.microservicio</groupId>
				<artifactId>service</artifactId>
				<version>0.0.1-SNAPSHOT</version>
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
				<artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
			</dependency>
			
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-actuator</artifactId>
			</dependency>

		   <dependency>
			   <groupId>org.springframework.data</groupId>
			   <artifactId>spring-data-jpa</artifactId>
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

En la clase Main de la aplicación spring boot hay que anadirle la anotación @SpringBootApplication, con esta anotación ya no son necesarias las anotaciones @Config y @Autoconfiguration.

	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.context.annotation.ComponentScan;
	import org.springframework.boot.autoconfigure.domain.EntityScan;
	import org.springframework.data.jpa.repository.config.EnableJpaRepositories;

	@SpringBootApplication
	@ComponentScan(basePackages = {"com.microservicio.*"})
	@EntityScan(basePackages ={"com.microservicio.*"})
	@EnableJpaRepositories(basePackages ={ "com.microservicio.*"})
        @EnableDiscoveryClient
	public class ContactApplication {
	 public static void main(String[] args)
	 {
		 SpringApplication.run(ContactApplication.class, args);
	 }
	}

Mueva la clase main al package src/main/java, debe estar más arriba que todos los paquetes que contienen la funcionalidad.

**Creación de archivo de configuración de Swagger**

Cree el paguete com.microserviciojava.structure.microserviciocontacts.config, haga un clic derecho sobre él y vaya a New > Spring Bean Configuration File, luego en Name escriba SwaggerConfig y pulse en Finish, después
edite la clase de la siguiente forma:

	package com.microservicio.config;

	import org.springframework.context.annotation.Bean;
	import org.springframework.context.annotation.Configuration;
	import org.springframework.http.ResponseEntity;
	import springfox.documentation.builders.ApiInfoBuilder;
	import springfox.documentation.builders.PathSelectors;
	import springfox.documentation.builders.RequestHandlerSelectors;
	import springfox.documentation.service.ApiInfo;
	import springfox.documentation.spi.DocumentationType;
	import springfox.documentation.spring.web.plugins.Docket;
	import springfox.documentation.swagger2.annotations.EnableSwagger2;
	import io.swagger.annotations.Api;
	import static springfox.documentation.builders.PathSelectors.regex;

	@Configuration
	@EnableSwagger2
	public class SwaggerConfig {
		   @Bean	
			public Docket api() { 
			   return new Docket(DocumentationType.SWAGGER_2)
						  .groupName("microservicio")
						  .apiInfo(apiInfo())
						  .select()
							  .apis(RequestHandlerSelectors.withClassAnnotation(Api.class))
							  .paths(PathSelectors.any())
							  .build()
						  .pathMapping("/")
						  .genericModelSubstitutes(ResponseEntity.class)
						  .useDefaultResponseMessages(false);                               
			}

			private ApiInfo apiInfo() {
				return new ApiInfoBuilder()
						.title("microservicio")
						.description("Microservicio de Java")
						.version("0.1-SNAPSHOT")
						.license("Open source licensing")
						.build();
			}
	}

**Configuración del archivo bootstrap.yml**

Vaya a src/main/resources y agregue un archivo con el nombre bootstrap.yml con el siguiente contenido:

	spring:  
	  application:
		name: microserviciocontacts
	  cloud:
		config:
		  failFast: false
		  uri: http://config-server:8888

Es importante incluir este fichero en todos los servicios, ya que ahora queremos que reciban su configuración de forma remota del config server. Para ello necesitamos en tiempo de arranque las siguientes propiedades:

spring.application.name define el nombre de la aplicación. Con este nombre se registrará en Eureka y por defecto será el nombre del fichero de configuración que el configserver va a leer para esa aplicación.

spring.cloud.config.failFast=true establecemos que el servicio falle en tiempo de arranque si por alguna razón no le es provista su configuración desde el configserver. Una práctica común es establecer esta property a false y añadir al servicio un fichero properties con los valores por defecto de su configuración. De esta manera podemos prevenir que el servicio no arranque si por ejemplo consideraramos este servicio crítico en nuestra infraestructura.

spring.cloud.config.uri define el endpoint del servicio de configuración.

**Configuración del archivo application.yml**

Vaya a src/main/resources y agregue un archivo con el nombre application.yml con el siguiente contenido:

	# HTTP Server
	server:  
	  port: 3333   # HTTP port

	# Spring properties
	spring:  
	  application:
		name: microservicio
	  jpa:
		hibernate:
		  ddl-auto: update
	  datasource:
		url: jdbc:mysql://localhost:3306/contactsdb?serverTimezone=UTC
		username: root
		password: admin
		driver-class-name: com.mysql.cj.jdbc.Driver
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
		
	# Discovery Server Access
	eureka:
	  client:
		serviceUrl:
		  defaultZone: http://localhost:8761/eureka/
		

Este fichero se empaqueta con la aplicación para proveer la configuración por defecto en caso de fallo al obtenerla través del configserver (para ello se necesita la property spring.cloud.config.failFast=false)

Algo a tener en cuenta respecto a las dos piezas clave en nuestra infraestructura como son el servidor de configuración y el servicio de discovery es que tenemos 2 estrategias a seguir:

**Config first**: Se dispone del servidor de configuración arrancado para que todos los servicios lo primero que hagan es obtener su configuració, incluido el endpoint de Eureka para registrarse a continuación.

**Discovery first**: Teniendo Eureka arrancado se configura en el bootstrap de los servicios su endpoint, incluyendo el configserver. De esta manera los servicios en el arranque consultan a Eureka el endpoint del configserver para obtener su configuración. Esta estrategia tiene un recargo de una llamada de red adicional y como ventaja el que el/los configserver estén registrados en Eureka. Esto es interesante por ejemplo para monitorizar los configserver con Turbine, y para delegar en Ribbon el balanceo de peticiones al configserver. Más adelante hablaremos sobre esto.

En nuestro ejemplo hemos optado por la estrategia de config first. Si quisiéramos tener el configserver en alta disponibilidad delegaríamos el balanceo en otro componente out of the box. Podríamos utilizar por ejemplo Zuul, Nginx, un ESB, balanceador hardware…