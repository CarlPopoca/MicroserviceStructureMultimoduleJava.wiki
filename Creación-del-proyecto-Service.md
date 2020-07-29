
Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name service y pulse en Next, y después capture la siguiente información:

* Group Id: com.microservicio
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: service
* Descriptión: Service

Pulse el botón Finish.

Edite el pom de la siguiente manera:

	<modelVersion>4.0.0</modelVersion>
	<parent>
		<groupId>com.microservicio</groupId>
		<artifactId>parentmicroservicio</artifactId>
		<version>0.0.1-SNAPSHOT</version>
	</parent>
	<artifactId>service</artifactId>
	<name>service</name>
	<properties>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>com.microservicio</groupId>
			<artifactId>domain</artifactId>
			<version>0.0.1-SNAPSHOT</version>
		</dependency>
		<dependency>
			<groupId>com.microservicio</groupId>
			<artifactId>repository</artifactId>
			<version>0.0.1-SNAPSHOT</version>
		</dependency>

		<dependency>
			<groupId>org.springframework.data</groupId>
			<artifactId>spring-data-jpa</artifactId>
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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.