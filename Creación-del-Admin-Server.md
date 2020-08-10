
Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name admin-server y pulse en Next, y después capture la siguiente información:

* Group Id: com.microservicio
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: admin-server
* Descriptión: Admin Server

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
	  <artifactId>admin-server</artifactId>
	  <name>admin-server</name>
	  
	   <properties>
			<java.version>1.8</java.version>
			<spring-boot-admin.version>2.2.3</spring-boot-admin.version>
	   </properties>
	   <dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-config-client</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-undertow</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-web</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-test</artifactId>
			</dependency>
			<dependency>
				<groupId>de.codecentric</groupId>
				<artifactId>spring-boot-admin-starter-server</artifactId>
				<version>${spring-boot-admin.version}</version>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-mail</artifactId>
			</dependency>	
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-security</artifactId>
			</dependency>
	   </dependencies>
	   
		<dependencyManagement>
			<dependencies>
				<dependency>
					<groupId>de.codecentric</groupId>
					<artifactId>spring-boot-admin-dependencies</artifactId>
					<version>${spring-boot-admin.version}</version>
					<type>pom</type>
					<scope>import</scope>
				</dependency>
			</dependencies>
		</dependencyManagement>
		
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

Agregue una clase con el nombre AdminServerApplication en el package com.microservicio y editela de la siguiente manera:

	package com.microservicio;
	
	import org.springframework.boot.SpringApplication;
	import org.springframework.boot.autoconfigure.SpringBootApplication;
	import org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration;
	import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
	import org.springframework.context.annotation.Configuration;
	import de.codecentric.boot.admin.server.config.EnableAdminServer;
	
	@SpringBootApplication(exclude={DataSourceAutoConfiguration.class})
	@EnableDiscoveryClient
	@EnableAdminServer
	@Configuration
	public class AdminServerApplication {
	
		public static void main(String[] args) {
			SpringApplication.run(AdminServerApplication.class, args);
		}
	}

**Creación del archivo de configuración de seguridad**

Agregue una clase con el nombre SecurityConfig en el package com.microservicio.config y editela de la siguiente manera:

	package com.microservicio.config;

	import org.springframework.context.annotation.Configuration;
	import org.springframework.http.HttpMethod;
	import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;
	import org.springframework.security.web.authentication.SavedRequestAwareAuthenticationSuccessHandler;
	import org.springframework.security.web.csrf.CookieCsrfTokenRepository;
	import org.springframework.security.web.util.matcher.AntPathRequestMatcher;
	import de.codecentric.boot.admin.server.config.AdminServerProperties;
	import org.springframework.security.config.annotation.web.builders.HttpSecurity;
	import org.springframework.security.config.Customizer;

	@Configuration
	public class SecurityConfig extends WebSecurityConfigurerAdapter {

	  private final AdminServerProperties adminServer;

	  public SecurityConfig(AdminServerProperties adminServer) {
		this.adminServer = adminServer;
	  }

	  @Override
	  protected void configure(HttpSecurity http) throws Exception {
		SavedRequestAwareAuthenticationSuccessHandler successHandler = new SavedRequestAwareAuthenticationSuccessHandler();
		successHandler.setTargetUrlParameter("redirectTo");
		successHandler.setDefaultTargetUrl(this.adminServer.path("/"));

		http.authorizeRequests(
			(authorizeRequests) -> authorizeRequests.antMatchers(this.adminServer.path("/assets/**")).permitAll() 
				.antMatchers(this.adminServer.path("/login")).permitAll()
				.antMatchers("/actuator/health**").permitAll().anyRequest().authenticated() 
		).formLogin(
			(formLogin) -> formLogin.loginPage(this.adminServer.path("/login")).successHandler(successHandler).and() 
		).logout((logout) -> logout.logoutUrl(this.adminServer.path("/logout"))).httpBasic(Customizer.withDefaults()) 
			.csrf((csrf) -> csrf.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()) 
				.ignoringRequestMatchers(
					new AntPathRequestMatcher(this.adminServer.path("/instances"),
						HttpMethod.POST.toString()), 
					new AntPathRequestMatcher(this.adminServer.path("/instances/*"),
						HttpMethod.DELETE.toString()), 
					new AntPathRequestMatcher(this.adminServer.path("/actuator/**")) 
				));
	  }

	}

**Creación del archivo application.yml**

Agregue en src/main/resources un archivo con el nombre application.yml y editelo de la siguiente manera:

	# HTTP Server
	server:
	  port: ${PORT:9999}   # HTTP port
	  
	# Discovery Server Access
	eureka:
	  client:
		serviceUrl:
		  defaultZone: http://localhost:8761/eureka/
	  instance:
		 preferIpAddress: true

	# Security          
	spring:
	  security:
		user:
		  name: admin
		  password: admin

**Creación del archivo bootstrap.yml**

Agregue en src/main/resources un archivo con el nombre bootstrap.yml y editelo de la siguiente manera:

	spring:
	  application:
		name: admin-server
	  cloud:
		config:
		  failFast: true
		  uri: http://localhost:8888

