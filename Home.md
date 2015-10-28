# DDL(Data Definition Language)
Data Definition Language (DDL) used to define the structures in a database. DDL statements create, modify, and remove database objects such as tables, indexes, and users. Common DDL statements are CREATE, ALTER, and DROP.

( CREATE )  to create objects in the database

( ALTER )  alters the structure of the database 

( DROP )  delete objects from the database
 
( TRUNCATE )  remove all records from a table

( COMMENT )  add comments to the data dictionary

( RENAME ) rename an object

# DML(Data Manipulation Language)
DML is used to retrieve, store, modify, delete, insert and update data in database. DDL is abbreviation of Data Definition Language. It is used to create and modify the structure of database objects in database.

( SELECT )  retrieve data from the a database

( INSERT )  insert data into a table

( UPDATE ) updates existing data within a table

( DELETE ) deletes all records from a table

( MERGE ) UPSERT operation (insert or update)

( CALL ) call a PL/SQL or Java subprogram

( EXPLAIN PLAN ) explain access path to data 

( LOCK TABLE )  control concurrency 
#Difference between DDL and DML

Create , Alter , drop and Truncate ARE are DDL Commands. They are called Data Definition since they are used for defining the data. That is the structure of the data is known through these DDL commands.
DML commands are used for data manipulation. Some of the DML commands
Insert , Select , Update , Delete etc. 


##DataTypes in My SQL

(CHAR) A fixed-length field from 0 to 255 characters long , Fixed-length strings.

(VARCHAR) A fixed-length field from 0 to 255 characters long , Variable-length string.

(TINYTEXT) A string with a maximum length of 255 characters.

(TEXT) A string with a maximum length of 65,535 characters.

(MEDIUMTEXT) A string with a maximum length of 16,777,215 characters.

(LONGTEXT)A string with a maximum length of 4,294,967,295 characters.

(SET) The SET type stores a list of values.
A SET is a string object that can have zero or more values.In a SET type, you can choose more than one option to store.A SET type can contain up to 64 items.Each of which must be chosen from a list of values.Multiple set members are separated by commas (',').

##VARCHAR Vs CHAR
CHAR is used to store character string value of fixed length.The maximum no. of characters the data type can hold is 255 characters.It's 50% faster than VARCHAR.Uses static memory allocation.
VARCHAR is used to store variable length alphanumeric data.  In Varchar 65,535 characters shared for the row. It's slower than CHAR. Uses dynamic memory allocation.