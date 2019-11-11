# Bases de datos con SQL
###  Creación de tabla
CREATE TABLE dbo.Products  
   (ProductID int PRIMARY KEY NOT NULL,  
    ProductName varchar(25) NOT NULL,  
    Price money NULL,  
    ProductDescription text NULL)  
### Insert script 
INSERT INTO table-name (column-names) 
VALUES (values) 

### Select script
SELECT column-names
  FROM table-name

### Delete script
DELETE table-name 
 WHERE condition

### Update script
UPDATE table-name 
   SET column-name = value, column-name = value, ...
