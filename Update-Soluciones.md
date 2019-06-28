
create database utopia;
CREATE USER 'utopia'@'localhost' IDENTIFIED BY 'pass';
GRANT ALL ON utopia.* TO 'utopia'@'localhost' IDENTIFIED BY 'pass';
GRANT ALL PRIVILEGES ON * . * TO 'nombre_usuario'@'localhost';
FLUSH PRIVILEGES;
/*Ejerciceo  1 es de ejemplo se da la respuesta*/

/*Ejerciceo 2*/
show index from medicamentos;
show index from libros;
show index from  libros_unique;

/*Ejerciceo 3 se da el resultado*/

/*
Ejerciceo 4
*/
/*1.- Una persona quiere inscribirse en un curso de "PHP" y sólo tiene disponibles los sábados. 
Localice los cursos de "PHP" que se dictan solamente los sábados*/
 select * from cursos where tema like '%PHP%' and  dias='sabado';
/*2.- Otra persona quiere aprender a diseñar páginas web, tiene disponibles todas las mañanas excepto 
los miércoles. Vea si existe algún curso que cumpla con sus necesidades*/
 select * from cursos where tema like '%paginas web%' and  horario='AM' and dias not like '%miercoles%';
/*3.- Otra persona necesita aprender JavaScript, tiene disponibles todos las tardes excepto los jueves 
y quiere un curso que no supere las 15 clases para el mes de setiembre. Busque algún curso para 
esta persona
*/
select * from cursos where tema='%javascript%' and horario='PM' and not find_in_set('jueves',dias)>0 and clases<=15 and month(fechainicio)=9;

/*Ejerciceo 5*/
/*1.- Queremos saber de qué provincias no tenemos clientes*/
 select p.codigo,p.nombre from provincias as p left join clientes as c on c.codigoProvincia=p.codigo where c.codigoprovincia is null;
/*2.- Queremos saber de qué provincias si tenemos clientes, sin repetir el nombre de la provincia*/
 select distinct p.codigo,p.nombre from provincias as p left join clientes as c on c.codigoProvincia=p.codigo where c.codigoprovincia is not null;
/*3.- Omita la referencia a las tablas en la condición "on" para verificar que la sentencia no se 
ejecuta porque el nombre del campo "codigo" es ambiguo (ambas tablas lo tienen)
*/
 select distinct codigo,p.nombre from provincias as p left join clientes as c on c.codigoProvincia=p.codigo where c.codigoprovincia is not null;

/*Ejerciceo 6*/
/*1.- Realice un "left join" de la tabla "socios" a "inscriptos" buscando coincidencia de "documento":
select s.documento,nombre,i.deporte,i.año,i.matricula (Ayuda :Fijate
que el socio que no está inscripto en ningún deporte tiene la fila seteada a "null".)*/
 select s.documento,nombre,i.deporte,i.año,i.matricula from socios as s left join inscriptos as i on s.documento=i.documento;
/*2.- Realice un "right join" para obtener la misma salida anterior*/
 select s.documento,nombre,i.deporte,i.año,i.matricula from inscriptos as i right join socios as s on s.documento=i.documento;
/*3.- Ingrese una inscripción de alguien que no sea socio (documento que no se encuentre en la 
tabla "socios"): */
insert into inscriptos values ('26333444','basquet','2006','n');
/*4.- Realice un "right join" desde la tabla "socios" a "inscriptos" buscando coincidencia de documento (Ayuda : Note que la persona con documento "26333444" no se encuentra en "socios", la columna "nombre" 
(correspondiente a la tabla "socios") contiene "null")
*/
 select nombre,i.documento,deporte,i.año,i.matricula from socios as s right join inscriptos as i  on s.documento=i.documento;
 /*Nota que la persona con documento "26333444" no se encuentra en "socios", la columna "nombre" 
(correspondiente a la tabla "socios") contiene "null".*/

/*Ejerciceo 7*/
/*1.- La empresa quiere que todos sus empleados realicen todas las tareas*/
 select nombre,t.domicilio,descripcion from guardias cross join tareas as t;
/*2.- Obtenga la misma salida realizando un simple "join" sin parte "on"*/
select nombre,t.domicilio,descripcion from guardias join tareas as t;

/*Ejerciceo 8*/
/*1.- Realice un "natural join" de ambas tablas*/
 select nombre,i.*  from socios as s natural join inscriptos as i;
/*2.- Obtenga el mismo resultado con un "join"*/
 select nombre,i.* from socios as s join inscriptos as i on s.documento=i.documento;
/*3.- Realice un "left join" de la tabla "socios" a "inscriptos" buscando coincidencia de "documento"*/
 select nombre,i.* from socios as s left join inscriptos as i on s.documento=i.documento;
-- Nota que el socio que no está inscripto en ningún deporte tiene la fila seteada a "null".
/*4.- Realice un "natural left join" para obtener la misma salida anterior*/
 select nombre,i.* from socios as s  natural left join inscriptos as i;
/*5.- Realice un "natural right join" para obtener la misma salida anterior*/
 select nombre,i.* from inscriptos as i natural right join socios as s;

/*Ejerciceo 9*/
/*1.- Agrupe por nombre de provincia y cuente la cantidad de clientes por provincia */
  select p.nombre,
  count(c.codigoprovincia) as 'cant. clientes'
  from provincias as p
  join clientes as c
  on p.codigo=c.codigoprovincia
  group by p.nombre;
/*2.- Agrupe por nombre de provincia y cuente la cantidad de clientes por provincia usando un "left */
  select p.nombre,
  count(c.codigoprovincia) as 'cant. clientes'
  from provincias as p
  left join clientes as c
  on p.codigo=c.codigoprovincia
  group by p.nombre;
/*3.- Agrupe por nombre de provincia y muestre la cantidad de clientes por provincia usando un "join" 
de las provincias en las cuales tenemos 2 o más clientes*/
  select p.nombre,
  count(c.codigoprovincia) as 'cant. clientes'
  from provincias as p
  join clientes as c
  on p.codigo=c.codigoprovincia
  group by p.nombre
  having count(c.codigoprovincia)>=2;


/*Ejerciceo 10*/
/*1.- Muestre toda la información de los "alquileres" (nombre de la película, nombre del socio, fecha 
de préstamo y de devolución)*/
 select titulo,nombre,fechaprestamo,fechadevolucion from alquileres as a
  join peliculas as p
  on a.codigopelicula=p.codigo
  join socios as s
  on s.codigo=a.codigosocio;
/*2.- Muestre la cantidad de veces que se alquiló cada película*/
 select p.titulo,count(*) from peliculas as p
  join alquileres as a
  on p.codigo=a.codigopelicula
  group by p.titulo;
/*3.- Muestre la cantidad de películas que alquiló cada socio*/
  select s.nombre,count(a.codigopelicula) from socios as s
  join alquileres as a
  on s.codigo=a.codigosocio
  group by s.nombre;
/*4.- Muestre la cantidad de películas DISTINTAS que alquiló cada socio*/
  select s.nombre,count(distinct a.codigopelicula) from socios as s
  join alquileres as a
  on s.codigo=a.codigosocio
  group by s.nombre;
/*5.- Muestre la cantidad de películas alquiladas por mes por cada socio ordenado por mes*/
  select s.nombre,
  monthname(a.fechaprestamo) as mes,
  count(a.codigopelicula)
  from socios as s
  join alquileres as a
  on s.codigo=a.codigosocio
  group by s.nombre, mes
  order by mes;

/*Ejerciceo 11*/
/*1.- Guarde en dos variables el valor de duración de la película más larga y el de la más corta */
 select @mayorduracion:=max(duracion), @menorduracion:= min(duracion) from peliculas;
/*2.- Muestre todos los datos de ambas peliculas; */
  select * from peliculas
  where duracion=@mayorduracion or
  duracion=@menorduracion;
/*3.- Guarde en una variable el nombre del actor de la película de mayor duración*/
  select @actor:=actor
  from peliculas
  where duracion=@mayorduracion;
/*4.- Muestre todas las películas en las cuales trabaja el autor almacenado en la variable "@actor" */
 select * from peliculas 
  where actores=@actor

/*Ejerciceo 12*/
/*Ejemplo de particionado de tablas*/
 -- 1.- mirar si tenemos activo el servicio de particionaldo;
 SHOW PLUGINS;
--  2.- Particionado con Range
CREATE TABLE sale_mast (bill_no INT NOT NULL, bill_date TIMESTAMP NOT NULL, 
cust_code VARCHAR(15) NOT NULL, amount DECIMAL(8,2) NOT NULL)  
PARTITION BY RANGE (UNIX_TIMESTAMP(bill_date))(
PARTITION p0 VALUES LESS THAN (UNIX_TIMESTAMP('2013-04-01')), 
PARTITION p1 VALUES LESS THAN (UNIX_TIMESTAMP('2013-07-01')), 
PARTITION p2 VALUES LESS THAN (UNIX_TIMESTAMP('2013-10-01')), 
PARTITION p3 VALUES LESS THAN (UNIX_TIMESTAMP('2014-01-01')));

INSERT INTO sale_mast VALUES (1, '2013-01-02', 'C001', 125.56), 
(2, '2013-01-25', 'C003', 456.50), 
(3, '2013-02-15', 'C012', 365.00), 
(4, '2013-03-26', 'C345', 785.00), 
(5, '2013-04-19', 'C234', 656.00), 
(6, '2013-05-31', 'C743', 854.00), 
(7, '2013-06-11', 'C234', 542.00), 
(8, '2013-07-24', 'C003', 300.00), 
(8, '2013-08-02', 'C456', 475.20);

SELECT * FROM sale_mast;

SELECT PARTITION_NAME, TABLE_ROWS FROM INFORMATION_SCHEMA.PARTITIONS WHERE TABLE_NAME='sale_mast';

CREATE TABLE sale_mast1 (bill_no INT NOT NULL, bill_date TIMESTAMP NOT NULL, 
cust_codE VARCHAR(15) NOT NULL, amount INT NOT NULL) 
PARTITION  BY RANGE (amount) (
PARTITION p0 VALUES LESS THAN (100), 
PARTITION  p1 VALUES LESS THAN (500), 
PARTITION p2 VALUES LESS THAN (1000), 
PARTITION  p3 VALUES LESS THAN (1500));


SELECT PARTITION_NAME, TABLE_ROWS FROM INFORMATION_SCHEMA.PARTITIONS
WHERE TABLE_NAME='sale_mast1';

ALTER TABLE sale_mast TRUNCATE PARTITION p0;

SELECT * FROM sale_mast;
-- 3.- Particionado con List
CREATE TABLE sale_mast2 (bill_no INT NOT NULL, bill_date TIMESTAMP NOT NULL,
agent_codE INT NOT NULL, amount INT NOT NULL) 
PARTITION  BY LIST(agent_code) (
PARTITION pA VALUES IN (1,2,3), 
PARTITION pB VALUES IN (4,5,6), 
PARTITION pC VALUES IN (7,8,9,10,11));
-- 4.- partition HASH
CREATE TABLE student (student_id INT NOT NULL, 
class VARCHAR(8), name VARCHAR(40),
date_of_admission DATE NOT NULL DEFAULT '2000-01-01') 
PARTITION BY HASH(student_id);
-- Subpartitioning
CREATE TABLE table10 (BILL_NO INT, sale_date DATE, cust_code VARCHAR(15), 
AMOUNT DECIMAL(8,2))
    PARTITION BY RANGE(YEAR(sale_date) )
    SUBPARTITION BY HASH(TO_DAYS(sale_date))
    SUBPARTITIONS 4 (
        PARTITION p0 VALUES LESS THAN (1990),
        PARTITION p1 VALUES LESS THAN (2000),
        PARTITION p2 VALUES LESS THAN (2010),
        PARTITION p3 VALUES LESS THAN MAXVALUE
    );