# Introducción
Primeros pasos para la creacion y manupulacion de bases de datos con SQL

SQL, que significa “Structured Query Language” (Lenguaje de Consulta Estructurado), es un lenguaje de programación utilizado para gestionar y manipular bases de datos relacionales. Es el estándar de facto para interactuar con sistemas de gestión de bases de datos (DBMS) como MySQL, PostgreSQL, Oracle, y SQL Server. Desde su creación.

## 1. Clave Primaria (Primary Key)
La clave primaria es un identificador único para cada fila en una tabla. Algunas características importantes:

* Debe ser única: No puede haber dos filas con el mismo valor en la clave primaria.
* No puede tener valores nulos (NULL): Siempre debe haber un valor en cada fila para la clave primaria.
* Identifica de forma exclusiva: Sirve para identificar de forma exclusiva un registro.

## 2. Clave Foránea (Foreign Key)
Una clave foránea es un campo en una tabla que se refiere a la clave primaria de otra tabla. Sirve para establecer relaciones entre las tablas y garantizar la integridad referencial, es decir, que los datos estén correctamente relacionados.

* Establece una relación entre dos tablas.
* Debe coincidir con una clave primaria en otra tabla.

## 3. Clave Surrogada (Surrogate Key)
Una clave surrogada es una clave primaria que no tiene ningún significado inherente o valor fuera del sistema de base de datos. Normalmente, es un número autoincremental o un identificador generado por el sistema, y su único propósito es identificar de forma única cada registro.

* No tiene relación con los datos del mundo real.
* Es generada automáticamente por el sistema (por ejemplo, AUTO_INCREMENT en MySQL).
* Se usa comúnmente cuando no hay un atributo natural que pueda actuar como clave primaria única.

## 4. Clave de Negocio (Natural Key o Business Key)
Una clave de negocio es un campo o conjunto de campos que tienen significado en el contexto del negocio y que pueden usarse como clave primaria. Estas claves provienen del mundo real y son únicas por naturaleza, como un número de cédula o un número de serie de un producto.

* Tiene significado fuera del sistema: Son datos que tienen importancia para el negocio.
* Ejemplo del mundo real: Un número de identificación de un ciudadano o un número de producto único.
* En algunos casos, se prefiere una clave surrogada en lugar de una clave de negocio porque las claves de negocio pueden cambiar con el tiempo, lo que puede complicar la gestión de la base de datos.

Con la siguiente linea de codigo se puede crear una base de datos donde **NOMBREBD** seria el nombre de nuestra bases de datos

`CREATE DATABASE SCHOOL_DB`

Para la creacion de tablas se usa la siguiente linea de comando, es muy util mantener un estilo de solo mayusculas o minuscolas en la creacion de cada linea de codigo. Es importante siempre crear en primero lugar las claves primarias, claves subrogadas o las clave de negocio.

Tabla para ingresar estudiantes

```
CREATE TABLE STUNDENTS (
    STUDENTID INTEGER PRIMARY KEY NOT NULL,
    FIRSTNAME VARCHAR(30),
    LASTNAME VARCHAR(30),
    AGE INT,
    EMAIL VARHCAR(30),
    LOADDATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UPDATEDATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP

);
```
En cada una de las tablas es importante crear dos campos los cuales traen la informaicon de la fecha de creacion y adicional la fecha de modificacion siempre que se considere necesario.

Tabla para ingresar instructores

```
CREATE TABLE INSTRUCTORS (
    INSTRUCTORID INT PRIMARY KEY,
    FIRSTNAME VARCHAR(50),
    LASTNAME VARCHAR(50), 
    AGE INT, 
    EMAIL VARCHAR(100), 
    LOADDATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 
    UPDATEDATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
);
```

Tabla de cursos

```
CREATE TABLE CURSO (
    CURSOID INT PRIMARY KEY,
    CURSONAME VARCHAR (50),
    DESCRIPTIONS TEXT,
    INSTRUCTORID INT,
    DURATIONHOURS INT,
    LOAD_DATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UPDATE_DATE TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY(INSTRUCTORID) REFERENCES INSTRUCTORS (INSTRUCTORID)
);
```

Una vez creada la bases de datos y algunas tablas se alimenta con datos que se añaden de forma progresiva para cada tabla, o de forma masiva con la estructura a decuada. Teniendo lista la informacion SQL permite hacer operaciones basicas con suslementos.

### Lenguaje de Manipulación de Datos (DML)
**SQL** permite realizar operaciones básicas de manipulación de datos a través de comandos como:

**SELECT:** Recuperar datos de una base de datos.
**INSERT:** Insertar nuevos datos en una tabla.
**UPDATE:** Modificar datos existentes.
**DELETE:** Eliminar datos de una tabla.

### Lenguaje de Definición de Datos (DDL)
SQL también proporciona comandos para definir y modificar la estructura de la base de datos:

**CREATE TABLE:** Crear una nueva tabla.
**ALTER TABLE:** Modificar una tabla existente.
**DROP TABLE:** Eliminar una tabla.

## Control de Acceso y Transacciones
Con SQL, los usuarios pueden controlar el acceso a los datos y garantizar la integridad de las transacciones a través de comandos como:

**GRANT y REVOKE:** Controlar permisos de acceso.
**BEGIN TRANSACTION,** COMMIT, y ROLLBACK: Gestionar transacciones para asegurar la integridad de los datos.

# Insertando Datos con SQL (INSERT)

### ¿Cómo se hace la inserción de datos en SQL?
Para insertar datos, utilizamos `INSERT INTO`, especificando el nombre de la tabla y los atributos. Por ejemplo, al insertar en las tablas de estudiantes y cursos, no necesitamos incluir valores por defecto como fechas de carga y actualización.

```
INSERT INTO estudiantes (nombre, apellido, correo)
VALUES ('Carolina', 'Pérez', 'carolina@example.com');
```

### ¿Cómo insertamos datos en tablas con claves foráneas?
Cuando trabajamos con claves foráneas, primero identificamos los IDs relevantes. Supongamos que queremos matricular a Carolina en el curso de francés. Carolina tiene el ID 1 y el curso de francés es el curso 1. El insert sería:

```
INSERT INTO relacion_estudiante_curso (estudiante_id, curso_id)
VALUES (1, 1);
```

### ¿Cómo validar los datos insertados?
Para validar que los datos se han insertado correctamente, utilizamos `SELECT * FROM` seguido del nombre de la tabla.


# Ejemplos

Debes crear una tabla de datos que permita almacenar información sobre personas, llamada people. La tabla tendrá cinco campos: person_id, last_name, first_name, address, y city.

La columna person_id debe ser de tipo entero y debe la llave primaria de la tabla y debe ser autoincremental y recuerda no permitir valores NULOS.
La columna last_name debe ser de tipo texto y debe tener un tamaño máximo de 255 caracteres y permita valores NULOS.
La columna first_name debe ser de tipo texto y debe tener un tamaño máximo de 255 caracteres y permita valores NULOS.
La columna address debe ser de tipo texto y debe tener un tamaño máximo de 255 caracteres y permita valores NULOS.
La columna city debe ser de tipo texto y debe tener un tamaño máximo de 255 caracteres y permita valores NULOS.

```
CREATE TABLE people (
  person_id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
  last_name VARCHAR(255),
  first_name VARCHAR(255),
  address VARCHAR(255),
  city VARCHAR(255)

);
```