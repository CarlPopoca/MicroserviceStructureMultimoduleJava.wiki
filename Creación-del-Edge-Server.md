**Creación del Edge Server**

Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name edge-server y pulse en Next, y después capture la siguiente información:

Group Id: com.microservicio
Version: 0.0.1-SNAPSHOT
Packaging: Jar
Name: edge-server
Descriptión: Admin Server
Pulse el botón Finish.

**Configuración del pom.xml**

Edite el pom de la siguiente manera:

	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	  </parent>
	  <artifactId>edge-server</artifactId>
	  <name>edge-server</name>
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
				<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-netflix-zuul</artifactId>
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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Creación de la clase main**

Agregue una clase con el nombre EdgeServerApplication en el package com.microservicio y editela de la siguiente manera:

	package com.microservicio;

	import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
	import org.springframework.cloud.netflix.zuul.EnableZuulProxy;
	import org.springframework.context.annotation.Bean;
	import org.springframework.boot.SpringApplication;

	@SpringBootApplication(exclude={DataSourceAutoConfiguration.class})
	@EnableDiscoveryClient
	@EnableZuulProxy
	public class EdgeServerApplication {
		public static void main(String[] args) {

			SpringApplication.run(EdgeServerApplication.class, args); 
		}
		@Bean
		public PreFilter preFilter() {
			return new PreFilter();
		}

	}

**Creación del archivo Prefilter**

Agregue una clase con el nombre Prefilter en el package com.microservicio y editela de la siguiente manera:

	package com.microservicio;

	import com.netflix.zuul.ZuulFilter;
	import org.slf4j.Logger;
	import org.slf4j.LoggerFactory;
	import com.netflix.zuul.context.RequestContext;
	import javax.servlet.http.HttpServletRequest;

	public class PreFilter extends ZuulFilter {
		private static Logger log = LoggerFactory.getLogger(PreFilter.class);

		@Override
		public String filterType() {
			return "pre";
		}

		@Override
		public int filterOrder() {
			return 1;
		}

		@Override
		public boolean shouldFilter() {
			return true;
		}

		@Override
		public Object run() {
			RequestContext ctx = RequestContext.getCurrentContext();
			HttpServletRequest request = ctx.getRequest();

			log.info(String.format("%s request to %s", request.getMethod(), request.getRequestURL().toString()));
			return null;
		}
	}

**Creación del archivo application.yml**

Agregue en src/main/resources un archivo con el nombre application.yml y editelo de la siguiente manera:

	# HTTP Server
	server:
	  port: ${PORT:9292}   # HTTP port
	  
	# Discovery Server Access
	eureka:
	  client:
		registerWithEureka: true 
		serviceUrl:
		  defaultZone: http://localhost:8761/eureka/
		 
	# Zuul Routes     
	zuul:
	  routes:
		greetings:
		  path: /contact/**
		  serviceId: MICROSERVICIO
		  stripPrefix: false
		 
	# Security          
	spring:  
	  boot:
		admin:
		  client:
			url: http://localhost:9999
			username: admin
			password: admin

**Creación del archivo bootstrap.yml**

Agregue en src/main/resources un archivo con el nombre bootstrap.yml y editelo de la siguiente manera:

	spring:  
	  application:
		name: edge-server
	  cloud:
		config:
		  failFast: false
		  uri: http://localhost:8888