Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name dto y pulse en Next, y después capture la siguiente información:

* Group Id: com.microservicio
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: dtp
* Descriptión: dto

Pulse el botón Finish.

**Configuración del pom.xml**

	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	  </parent>
	  <artifactId>dto</artifactId>
	  <name>dto</name>
	  <properties>
			<java.version>1.8</java.version>
	  </properties>
	  <dependencies>
	  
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