# Proyecto Colegio

API REST desarrollada con Spring Boot y PostgreSQL.

## Configuracion de Base de Datos

1. Crear base de datos local: `colegio_db`.
2. El proyecto utiliza Hibernate para la creacion automatica de tablas (`ddl-auto`). No se requieren scripts SQL externos.
3. El revisor debe configurar sus credenciales locales de PostgreSQL (usuario y contraseña) en el archivo:
   `src/main/resources/application.properties`

## Datos de Acceso (Carga Automatica)

El sistema cuenta con un inicializador que carga automaticamente registros en la base de datos al arrancar el proyecto. Para realizar las pruebas, se pueden utilizar las siguientes credenciales:

* **Rol Rector:**
    * Usuario: rector
    * Contraseña: rector123

* **Rol Docente:**
    * Usuario: juan@colegio.edu
    * Contraseña: juan123
    * Usuario: maria@colegio.edu
    * Contraseña: maria123

* **Rol Estudiante:**
    * Usuario: estudiante
    * Contraseña: estudiante123

## Documentacion Swagger

La interfaz de pruebas de la API esta disponible en la siguiente URL con el servidor en ejecucion:

http://localhost:8080/swagger-ui/index.html