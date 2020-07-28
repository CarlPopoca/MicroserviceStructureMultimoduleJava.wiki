**Prerequisitos.**

Haber descargado el IDE Spring Tool Suite con Maven.
Tener instalado el JRE de Java de la versión 8.
Tener instalado y configurado el JDK 1.8.

**Creación de proyecto Parent**

Ir a File> New> Maven Project y capture la siguiente información:

* Group Id: com.microserviciojava.structure
* Artifact Id: microservicioarq
* Packaging: pom
* Name: microservicioarq

Pulse el botón Finish para terminar.

Edite el pom de la siguiente manera:

  <modelVersion>4.0.0</modelVersion>
  <groupId>com.microserviciojava.structure</groupId>
  <artifactId>com.microservicioarq</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <packaging>pom</packaging>
  <name>microservicioarq</name>
  <description>Proyecto principal pom</description>
  
  	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<java.version>1.8</java.version>

		<spring.boot.version>2.3.1.RELEASE</spring.boot.version>
		<spring.cloud.version>Hoxton.SR6</spring.cloud.version>
		<swagger.version>2.10.4</swagger.version>
		<docker.maven.plugin.version>0.33.0</docker.maven.plugin.version>
	</properties>

	<build>
		<pluginManagement>
			<plugins>
				<plugin>
					<groupId>com.spotify</groupId>
					<artifactId>docker-maven-plugin</artifactId>
					<version>${docker.maven.plugin.version}</version>
				</plugin>
			</plugins>
		</pluginManagement>
	</build>

	<dependencyManagement>
		<dependencies>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-parent</artifactId>
				<version>${spring.boot.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-dependencies</artifactId>
				<version>${spring.cloud.version}</version>
				<type>pom</type>
				<scope>import</scope>
			</dependency>
			<dependency>
				<groupId>io.springfox</groupId>
				<artifactId>springfox-swagger2</artifactId>
				<version>${swagger.version}</version>
			</dependency>
			<dependency>
				<groupId>io.springfox</groupId>
				<artifactId>springfox-swagger-ui</artifactId>
				<version>${swagger.version}</version>
			</dependency>
		</dependencies>
	</dependencyManagement>
	
Realice los siguientes pasos:

* Clic derecho sobre el nombre del proyecto Run As>Maven Clean
* Clic derecho sobre el nombre del proyecto Run As>Maven Install