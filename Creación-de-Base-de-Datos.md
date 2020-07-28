**Prerequisitos**

Instalar MYSQL Workbench.

**Creación de BD**

Se ocupara una BD en MYSQL, los scripts son los siguientes:

CREATE SCHEMA `contactsdb` ;

CREATE TABLE `contactsdb`.`contact` (
  `id` VARCHAR(50) NOT NULL,
  `name` VARCHAR(100) NOT NULL,
  `gender` VARCHAR(10) NOT NULL,
  `mobile` BIGINT NULL,
  PRIMARY KEY (`id`))
COMMENT = 'Tabla de contactos											';
