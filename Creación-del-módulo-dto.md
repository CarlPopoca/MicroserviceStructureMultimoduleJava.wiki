Vaya a File > New > Other> Maven Module, luego seleccione Create a simple project, escriba en Module Name dto y pulse en Next, y después capture la siguiente información:

* Group Id: com.microservicio
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: dto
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

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Creación del dto contact**

Agregue una clase con el nombre ContactDto en el package com.microservicio.dto y editela de la siguiente manera:

	package com.microservicio.dto;

	import java.math.BigInteger;
	import io.swagger.annotations.ApiModel;
	import io.swagger.annotations.ApiModelProperty;

	@ApiModel(value="ContactDto", description="request data")
	public class ContactDto {
		public String id;
		public String name;
		public String gender;
		public BigInteger mobile;
		
		public ContactDto()
		{
			super();
		}
		
		public ContactDto(String id, String name, String gender, BigInteger mobile) {
			super();
			this.id = id;
			this.name = name;
			this.gender = gender;
			this.mobile = mobile;
		}
		
		@ApiModelProperty(required=true, notes="The id contact")
		public String getId() {
			return id;
		}
		public void setId(String id) {
			this.id = id;
		}
		@ApiModelProperty(required=true, notes="The name contact")
		public String getName() {
			return name;
		}
		public void setName(String name) {
			this.name = name;
		}
		@ApiModelProperty(required=true, notes="The gender contact")
		public String getGender() {
			return gender;
		}
		public void setGender(String gender) {
			this.gender = gender;
		}
		@ApiModelProperty(required=true, notes="The mobile contact")
		public BigInteger getMobile() {
			return mobile;
		}
		public void setMobile(BigInteger mobile) {
			this.mobile = mobile;
		}
		
		@Override
		public String toString() {
			return "ContactsDTO [id=" + id + ", name=" + name + ", gender=" + gender + ", mobile=" + mobile + "]";
		}
	}
