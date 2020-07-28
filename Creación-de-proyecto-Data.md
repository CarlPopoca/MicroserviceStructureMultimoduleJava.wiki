

**Prerequisitos**

Tener instalado el Data Source Explorer porque el Spring Tool Suite no lo trae integrado, para instalarlo vaya a Help> Install New Software y escriba la url Eclipse Repository - http://download.eclipse.org/releases/2020-03/ y seleccione Database Development, pulse en Next y luego en Finish.

Tener instalado el JPA integrado porque el Spring Tool Suite no lo trae integrado, para instalarlo vaya a Help> Install New Software y escriba la url http://download.eclipse.org/webtools/repository/2020-03 y seleccione Web Tools Platform (WTP) Bundle Source, pulse en Next y luego en Finish.

Haber descargado el mysql-connector-java-8.0.20, en caso de que no lo tenga vaya a la url https://dev.mysql.com/downloads/connector/j/, luego seleccione del combo Select Operating System la opción Platform independent y haga un clic en la opción mysql-connector-java-8.0.20.zip.

**Creación de proyecto JPA**

Se necesita ocupar JPA para realizar las transacciones a la BD de una manera más agil, este se agregara como referencia al proyecto Model y las entidades se parsearan a los objetos DTO.

Vaya a File> New> Maven Project, luego seleccione Create a simple project (skip archetype selection) y capture la siguiente información:

* Group Id:com.microserviciojava.structure
* Artifact Id: microserviciodata
* Version: 0.0.1-SNAPSHOT
* Packaging: Jar
* Name: microserviciodata
* Description: Data del microservicio
* Parent Group Id: com.microserviciojava.structure
* Parent Artifact Id: microservicioarq
* Versión: 0.0.1-SNAPSHOT

Pulse en el botón Finish.

**Agregar JRE Sytem Library**

Es posible que no se haya agregado el JRE Sytem Library que es donde se alojan las librerias de Java y que seran necesarias para el desarrollo, para agregarlo haga un clic derecho sobre el nombre del proyecto y vaya a Properties> Project Facets, luego seleccione Java y la versión 1.8, después pulse en los botones Aply y Apply and Close.

**Agregar Maven Dependencies**

Es posible que no se haya agregado el Maven Dependencies que es donde se alojan las librerias de Maven que son necesarias para el desarrollo, para agregarlo haga un clic derecho sonbre el nombre del proyecto y vaya a Properties> Java Build Path, luego pulse en el botón Add Folder y seleccione los siguientes:

* src>main>**java**
* src>main>**resources**
* src>test>**java**
* src>test>**resources**

Solo haga clic en los folders que estan en negrita, de lo contrario puede arrojar un error al compilar.

**Creación de Packge donde se alojaran las entidades**

Haga un clic derecho en src/main/java y vaya a New> Package, luego en Name escriba com.microserviciojava.structure.microserviciodata y pulse en Finish.

**Agregar el mysql-connector-java-8.0.20 al folder libs**

Por convención se debe agregar dentro del src una carpeta libs donde guardaremos esta librería, entonces en la ruta src>main crearemos el folder libs mediante el IDE y pegaremos dentro de libs el jar mysql-connector-java-8.0.20.

**Creación de conexión mysql**

Vaya a la pestaña de Data Source Explorer, luego haga un clic derecho sobre Database Connections y en New, seleccione MySQL y escriba en nombre MYSQL Conexion. Posteriormente presione en la brujula con un signo más verde y realice los siguientes pasos:

* Seleccione MySQL JDBC Driver, de preferencia la versión más reciente.
* En la pestaña JAR List seleccione la libreria por default que se proporciona, luego pulse en el botón Edit JAR/Zip y seleccione el jar mysql-connector-java-8.0.20 de la carpeta libs.
* En la pestaña de Properties, capture lo siguiente y al terminar pulse el botón Ok:

   * Connection URL: jdbc:mysql://localhost:3306/contactsdb
   * Database Name: contactsdb
   * Driver Class: com.mysql.jdbc.Driver
   * Password:  CaptureelPassword
   * User Id: root

*En la sección de Properties edite la url a esta jdbc:mysql://localhost:3306/contactsdb?serverTimezone=UTC y pulse en el botón Finish, esto para evitar un error de zona horaria, si no es necesario no haga este cambio.

**Agregar JPA al proyecto**

Haga un clic derecho sobre el nombre del proyecto y vaya a Properties> Project Facets, luego seleccione JPA  y la versión 2.2, después pulse en Further configuration available y realice los siguientes pasos:

* Type: Seleccione Disable Library Configuration
* Connection: Seleccione la conexión MySQL Conexion

Pulse en Ok, luego en Apply y después en Aply and Close, se creara el archivo de persistencia en src/main/java/META-INF.

**Generar las Entities**

Haga un clic derecho sobre el nombre del proyecto y vaya a JPA Tools> Generate Entities from Tables, y realice los siguientes pasos:

* Seleccione las tabla contacts y pulse en el botón Next, y de nuevo en pulse en Next.
* Key generator: none (porque es un id que no es consecutivo, ni generado)
* Package: Especifique el package com.microserviciojava.structure.microserviciodata, luego pulse en Next y después en Finish.

**Configuración de Maven 1.8**

Vamos a agregar en el pom.xml lo siguiente:

	<build>
	    <plugins>
	      <plugin>
        	<groupId>org.apache.maven.plugins</groupId>
	        <artifactId>maven-compiler-plugin</artifactId>
        	<version>3.8.1</version>
	        <configuration>
	          <source>1.8</source>
        	  <target>1.8</target>
	        </configuration>
	      </plugin>
	    </plugins>
	  </build>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project, debe actualizar el JRE System Library a JavaSE 1.8.

**Configuración de Hibernate**

Vamos a agregar en el pom.xml dentro de dependencies lo siguiente:

	<dependency>
	   <groupId>org.hibernate</groupId>
	   <artifactId>hibernate-core</artifactId>
	   <version>5.4.18.Final</version>
	</dependency>

**Configuración de hibernate entity manager**

Vamos a agregar el intermediario entre JPA y hibernate que es el hibernate entity manager dentro de dependencies lo siguiente:

	<dependency>
	   <groupId>org.hibernate</groupId>
	   <artifactId>hibernate-entitymanager</artifactId>
	   <version>5.4.18.Final</version>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.

**Configuración de Spring data**

Es necesario agregar las anotaciones correspondiente al repositorio.

Vamos a agregar en el pom.xml dentro de dependencies lo siguiente:
 
	<dependency>
	   <groupId>org.springframework.data</groupId>
	   <artifactId>spring-data-jpa</artifactId>
           <version>2.3.0.RELEASE</version>
	</dependency>

Haga un clic derecho sobre el nombre del proyecto y vaya a Maven> Update Project.
