**Prerequisitos.**

Haber descargado el IDE Spring Tool Suite con Maven.
Tener instalado el JRE de Java de la versión 8.
Tener instalado y configurado el JDK 1.8.

**Creación de proyecto Parent**

Ir a File> New> Maven Project y capture la siguiente información:

* Group Id: com.microservicio
* Artifact Id: parentmicroservicio
* Packaging: pom
* Name: parentmicroservicio

Pulse el botón Finish para terminar.

**Configuración del archivo pom.xml**

Edite el pom de la siguiente manera:

	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <groupId>com.microservicio</groupId>
	  <artifactId>parentmicroservicio</artifactId>
	  <version>0.0.1-SNAPSHOT</version>
	  <packaging>pom</packaging>
	  <name>parentmicroservicio</name>
	  <description>Parent del proyecto</description>
	  <modules>
		<module>microservicio</module>
		<module>eureka-server</module>
		<module>configserver</module>
		<module>repository</module>
		<module>domain</module>
		<module>service</module>
		<module>microservicioclient</module>
		<module>admin-server</module>
	  </modules>
	  
	   <properties>
			<spring-boot.version>2.3.1.RELEASE</spring-boot.version>
			<spring-cloud.version>Hoxton.SR6</spring-cloud.version>
			<swagger.version>2.9.2</swagger.version>
			<javax.version>2.2.1</javax.version>
			<java.version>1.8</java.version>
	   </properties>

		 <dependencyManagement>
			<dependencies>
			
				<dependency>
					<groupId>org.springframework.boot</groupId>
					<artifactId>spring-boot-starter-parent</artifactId>
					<version>${spring-boot.version}</version>
					<type>pom</type>
					<scope>import</scope>
				</dependency>
				
				<dependency>
					<groupId>org.springframework.cloud</groupId>
					<artifactId>spring-cloud-dependencies</artifactId>
					<version>${spring-cloud.version}</version>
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
		

		<dependencies>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-data-jpa</artifactId>
				 <scope>provided</scope>
			</dependency>

			<dependency>
				<groupId>mysql</groupId>
				<artifactId>mysql-connector-java</artifactId>
			</dependency>
				<dependency>
				<groupId>org.eclipse.persistence</groupId>
				<artifactId>javax.persistence</artifactId>
				<version>${javax.version}</version>
			</dependency>

			<dependency>
				<groupId>javax.servlet</groupId>
				<artifactId>javax.servlet-api</artifactId>
			</dependency>
			
		</dependencies>

	  <build>
			<plugins>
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
	
Realice los siguientes pasos:

* Clic derecho sobre el nombre del proyecto Run As>Maven Clean
* Clic derecho sobre el nombre del proyecto Run As>Maven Install