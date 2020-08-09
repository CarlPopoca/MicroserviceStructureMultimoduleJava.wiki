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
	  <artifactId>admin-server</artifactId>
	  <name>admin-server</name>
		<properties>
			<java.version>1.8</java.version>
			<spring-cloud.version>2.2.3.RELEASE</spring-cloud.version>
			<spring-boot-admin.version>2.2.3</spring-boot-admin.version>
		</properties>
		<dependencies>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-config-client</artifactId>
				<version>${spring-cloud.version}</version>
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
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-mail</artifactId>
			</dependency>		
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-security</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-starter-undertow</artifactId>
			</dependency>
			<dependency>
				<groupId>org.springframework.cloud</groupId>
				<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
				 <version>${spring-cloud.version}</version>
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