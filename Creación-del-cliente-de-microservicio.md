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

**Configuración del pom.xml**

Vaya al pom.xml y edite de la siguiente manera:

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
			<spring-boot-admin.version>2.2.3</spring-boot-admin.version>
	   </properties>
		
	   <dependencies>
			<dependency>
				<groupId>com.microservicio</groupId>
				<artifactId>dto</artifactId>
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
			<dependency>
			   <groupId>de.codecentric</groupId>
			   <artifactId>spring-boot-admin-starter-client</artifactId>
			   <version>${spring-boot-admin.version}</version>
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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Creación del método main**

Haga una clase nombrada MicroservicioClientApplication en src > main > java y agregue lo siguiente:

	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
	import org.springframework.cloud.client.circuitbreaker.EnableCircuitBreaker;
	import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
	import org.springframework.context.annotation.ComponentScan;

	@SpringBootApplication(exclude={DataSourceAutoConfiguration.class})
	@EnableDiscoveryClient
	@EnableCircuitBreaker
	@ComponentScan(basePackages = {"com.microservicio.client*"})
	public class MicroservicioClientApplication {
		
		 public static void main(String[] args)
		 {
			 System.setProperty("spring.jackson.serialization.INDENT_OUTPUT", "true");
			 SpringApplication.run(MicroservicioClientApplication.class, args);
		 }


	}

** Creación de archivo de configuración**

En esta clase se agregara el Bean del servicio del cliente que ejecutara todos los endpoints del microservicio mediante RESTtemplate y la anotación @ConfigurationProperties como mecanismo de obtencion de endpoints mediante el archivo de configuración proporcionado por el config server por github.

Haga un paquete com.microservicio.client.config, luego dentro agregue una clase llamada ContactClientConfig y editela de la siguiente forma:

	package com.microservicio.client.config;

	import org.springframework.context.annotation.Configuration;
	import org.springframework.cloud.context.config.annotation.RefreshScope;
	import org.springframework.context.annotation.Bean;
	import org.springframework.cloud.client.loadbalancer.LoadBalanced;
	import org.springframework.web.client.RestTemplate;
	import com.microservicio.client.service.ContactClientService;

	@Configuration
	public class ContactClientConfig {
		@Bean
		@RefreshScope
		ContactClientService contactClientService()
		{
			return new ContactClientService();
		}
		
		 /**
		  * Se agrega la anotación @LoadBalanced a RestTemplate para que integre Ribbon con capacidad de balanceo
		  * @param 
		  * @return  Lista de objetos ContactDto
		 */
		@Bean
		@LoadBalanced
		RestTemplate restTemplate(){
			return new RestTemplate();
		}
	}

**Creación de la clase de configuración de Swagger**

Agregue en el package com.microservicio.client.config un clase llamada SwaggerConfig y editela de la siguiente forma:

	package com.microservicio.client.config;

	import org.springframework.context.annotation.Bean;
	import org.springframework.context.annotation.Configuration;
	import org.springframework.http.ResponseEntity;

	import io.swagger.annotations.Api;
	import springfox.documentation.builders.PathSelectors;
	import springfox.documentation.builders.RequestHandlerSelectors;
	import springfox.documentation.spi.DocumentationType;
	import springfox.documentation.spring.web.plugins.Docket;
	import springfox.documentation.swagger2.annotations.EnableSwagger2;
	import springfox.documentation.service.ApiInfo;
	import springfox.documentation.builders.ApiInfoBuilder;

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
						.title("microservicioclient")
						.description("Microservicio de Java")
						.version("0.1-SNAPSHOT")
						.license("Open source licensing")
						.build();
			}
	}

**Creación del archivo application.yml**

Agregue en el package src.main.resources un archivo llamado application.yml y editelo de la siguiente manera:

	#Configuration for failfast=false

	# HTTP Server
	server:
	  port: 2222   # HTTP port
	  
	# Spring properties
	spring:  
	  application:
		name: microservicioclient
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

**Creación del archivo bootstrap.yml**

Agregue en el package src.main.resources un archivo llamado bootstrap.yml y editelo de la siguiente manera:

	spring:
	  application:
		name: microservicioclient
	  cloud:
		config:
		  failFast: true
		  uri: http://localhost:8888