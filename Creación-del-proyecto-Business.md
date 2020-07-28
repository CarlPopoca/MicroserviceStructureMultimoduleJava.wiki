
**Creación del business del microservicio.**

Vaya a File>New>Other>Spring Boot>Spring Starting Project y pulse en Next, y capture la siguiente información:

* Type:  Maven
* Packaging: jar
* Java Version: 8
* Language: Java
* Group: com.microserviciojava.structure
* Artifact: microserviciomodel
* Name: microserviciocontacts
* Descriptión: Microservicio Java
* Package: com.microserviciojava.structure.microserviciomodel

Pulse el botón Next, luego en Developer Tools seleccione Spring Boot DevTools y en Web seleccione Spring Web.

Edite el pom de la siguiente manera:

    <modelVersion>4.0.0</modelVersion>
   <parent>
		 <groupId>com.microserviciojava.structure</groupId>
		<artifactId>microservicioarq</artifactId>
		<version>0.0.1-SNAPSHOT</version>
		<relativePath>../microservicioarq</relativePath>
	</parent>

	<artifactId>microserviciobusiness</artifactId>
	<name>microserviciobusiness</name>
	<description>Business del microservicio</description>

	<properties>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-devtools</artifactId>
			<scope>runtime</scope>
			<optional>true</optional>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
			<exclusions>
				<exclusion>
					<groupId>org.junit.vintage</groupId>
					<artifactId>junit-vintage-engine</artifactId>
				</exclusion>
			</exclusions>
		</dependency>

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
			</plugin>
		</plugins>
	</build>

**Configuración de Swagger**

Se necesitara agregar las anotaciones de swagger a la clase de entidad dto que se utilizara para transportar los datos.

Vamos a agregar en el pom.xml dentro de dependencies lo siguiente:

	<dependency>
	   <groupId>io.springfox</groupId>
	   <artifactId>springfox-swagger2</artifactId>
	</dependency>
	
	<dependency>
	   <groupId>org.springframework.data</groupId>
	   <artifactId>spring-data-jpa</artifactId>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.