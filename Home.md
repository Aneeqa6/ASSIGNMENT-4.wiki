              DATA DEFINITION LANGUAGE (DDL)

A data definition language (DDL) is a computer language used to create and modify the structure of database objects in a database. These database objects include views, schemas, tables, indexes, etc.

This term is also known as data description language in some contexts, as it describes the fields and records in a database table.
1:-) CREATE: This command builds a new table and has a predefined syntax.

2:-) ALTER: An alter command modifies an existing database table.

3:-) DROP: A drop command deletes a table, index or view.

                   DATA MANIPULATION LANGUAGE (DML)
Data Manipulation Language (DML)statements are used for managing data within schema objects. DML is family of computer language including commands permitted user to manipulate data in data base . This manipulation involves inserting data into database tables, retrieving existing data, deleting data from existing tables and modifying existing data.

Some examples:

SELECT retrieve data from the database.

INSERT insert data into a table UPDATE - updates existing data within a table.

DELETE deletes all records from a table, the space for the records remain.

MERGE UPSERT operation (insert or update).

CALL call a PL/SQL or Java subprogram.

EXPLAIN PLAN - explain access path to data.

LOCK TABLE - control concurrency

            DIFFERENCE BETWEEN DDL AND DML

DDL:-)
Data Definition Language (DDL) statements are used to define the database structure or schema. Some examples: o CREATE - to create objects in the database o ALTER - alters the structure of the database o DROP - delete objects from the database o TRUNCATE - remove all records from a table, including all spaces allocated for the records are removed o COMMENT - add comments to the data dictionary o RENAME - rename an object DML

DML:-)
Data Manipulation Language (DML) statements are used for managing data within schema objects. Some examples: o SELECT - retrieve data from the a database o INSERT - insert data into a table o UPDATE - updates existing data within a table o DELETE - deletes all records from a table, the space for the records remain o MERGE - UPSERT operation (insert or update) o CALL - call a PL/SQL or Java subprogram o EXPLAIN PLAN - explain access path to data o LOCK TABLE - control concurrency
       

             MY SQL DATA TYPES

     :-)CHAR
     :-) VARCHAR
     :-)BINARY
     :-)VARBINARY
     :-)TEXT
     :-)LONGTEXT
     :-)BLOB
     :-)LONGBLOB
     :-)ENUM
     :-)BOOLEN
     :-)SET
     :-)DECIMAL

                  DIFFERENCE BETWEEN CHAR AND VARCHAR

CHAR

Used to store character string value of fixed length.
The maximum no. of characters the data type can hold is 255 characters.
It's 50% faster than VARCHAR.
Uses static memory allocation.

VARCHAR

Used to store variable length alphanumeric data.
The maximum this data type can hold is up to Pre-MySQL 5.0.3 :: 255 characters. In MySQL 5.0.3+ :: 65,535 characters shared for the row.
It's slower than CHAR.
Uses dynamic memory allocation