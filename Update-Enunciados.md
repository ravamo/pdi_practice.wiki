
/*
Crear una base de datos llamada utopia para guardar todos los ejerciceos y
un usuario en concreto 
*/



		

/*hands on*/
-- crear una base de datos Utopia;
-- crear un usuario con permisos solo para esa base de datos;
/*Ejerciceo 1*/
/*

1.- Necesitamos una clave que identifique cada registro en la tabla "prestamos". El mismo libro no 
puede prestarse en la misma fecha.
*/
create table prestamos(
  titulo varchar(40) not null,
  documento char(8) not null,
  fechaprestamo date not null,
  fechadevolucion date,
  devuelto char(1) default 'N',
  primary key(titulo,fechaprestamo)
 );


 insert into prestamos (titulo,documento,fechaprestamo) values('Manual de 1 grado','22333444','2006-07-10');
 insert into prestamos (titulo,documento,fechaprestamo) values('Manual de 1 grado','22333444','2006-07-20');
 insert into prestamos (titulo,documento,fechaprestamo) values('Manual de 1 grado','23333444','2006-07-15');
 insert into prestamos (titulo,documento,fechaprestamo) values('El aleph','22333444','2006-07-10');
 insert into prestamos (titulo,documento,fechaprestamo) values('El aleph','30333444','2006-08-10');

/*Ejerciceo 2*/
/*Indices tipos
PK
Index
Unique
Ejecuatar la creacion y ver el tipo mediante el comando  show index from table_name;
*/
create table libros(
  codigo int unsigned auto_increment,
  titulo varchar(40) not null,
  autor varchar(30),
  editorial varchar(15),
  primary key(codigo)
 );

 create table medicamentos(
  codigo int unsigned auto_increment,
  nombre varchar(20) not null,
  laboratorio varchar(20),
  precio decimal (6,2) unsigned,
  cantidad int unsigned,
  primary key(codigo),
  index i_laboratorio (laboratorio)
 );

  create table libros_unique(
  codigo int unsigned auto_increment,
  titulo varchar(40) not null,
  autor varchar(30),
  editorial varchar(15),
  unique i_codigo (codigo),
  unique i_tituloeditorial (titulo,editorial)
 );


/*Ejerciceo 3*/
/*Tipo de dato enum
Una empresa necesita personal, varias personas se han presentado para cubrir distintos cargos.
La empresa almacena los datos de los postulantes a los puestos en una tabla llamada 
"postulantes". Le interesa, entre otras cosas, conocer los estudios que tiene cada persona, si tiene estudios primario, secundario, terciario, 
universitario o ninguno. Para ello, crea un campo de tipo "enum" con esos valores.
*/
-- como ayuda
create table postulantes(
 numero int unsigned auto_increment,
 documento char(8),
 nombre varchar(30),
 sexo char(1),
 estudios enum('ninguno','primario','secundario', 'terciario','universitario') not null,
 primary key(numero)
);
insert into postulantes (documento,nombre,sexo,estudios)  values('22333444','Ana Acosta','f','primario');
insert into postulantes (documento,nombre,sexo,estudios)  values('22433444','Mariana Mercado','m','universitario');
 -- 1.- Ingresamos un registro sin especificar valor para "estudios", guardará el valor por defecto:
 insert into postulantes (documento,nombre,sexo)  values('24333444','Luis Lopez','m');
-- Vemos el registro ingresado:
select * from postulantes;
 --En el campo "estudios" se guardó el valor por defecto, el primer valor de la lista enumerada.
-- 2.- Si ingresamos un valor numérico, lo interpreta como índice de la enumeración y almacena el valor de la lista con dicho número de índice. Por ejemplo:
 insert into postulantes (documento,nombre,sexo,estudios)   values('2455566','Juana Pereyra','f',5);
 -- 3.- En el campo "estudios" almacenará "universitario" que es valor de índice 5.Si ingresamos un valor no presente en la lista, coloca una cadena vacía. Por ejemplo:
insert into postulantes (documento,nombre,sexo,estudios)  values('24678907','Pedro Perez','m','Post Grado');
--Si ingresamos un valor de índice fuera de rango, almacena una cadena vacía:
 insert into postulantes (documento,nombre,sexo,estudios) values('22222333','Susana Pereyra','f',6);
 insert into postulantes (documento,nombre,sexo,estudios) values('25676567','Marisa Molina','f',0);
--La cadena vacía ingresada como resultado de ingresar un valor incorrecto tiene el valor de índice 0; entonces, podemos seleccionar los registros con valores inválidos en el campo de tipo "enum" así:
 select * from postulantes  where estudios=0;
-- Queremos seleccionar los postulantes con estudios universitarios:
 select * from postulantes where estudios='universitario';
--Como el campo está definido como "not null", si intentamos almacenar el valor "null" aparece un mensaje de error y la sentencia no se ejecuta.
 insert into postulantes (documento,nombre,sexo,estudios)  values('25676567','Marisa Molina','f',null);


/*Ejerciceo 4*/
/*
Una academia de enseñanza dicta distintos cursos de informática. Los cursos se dictan por la mañana 
(de 8 a 12 hs.) o por la tarde (de 16 a 20 hs.), distintos días a la semana. La academia guarda los 
datos de los cursos en una tabla llamada "cursos" en la cual almacena el código del curso, el tema, 
los días de la semana que se dicta, el horario, por la mañana (AM) o por la tarde (PM), la cantidad 
de clases que incluye cada curso (clases), la fecha de inicio y el costo del curso.

1.- Una persona quiere inscribirse en un curso de "PHP" y sólo tiene disponibles los sábados. 
Localice los cursos de "PHP" que se dictan solamente los sábados

2.- Otra persona quiere aprender a diseñar páginas web, tiene disponibles todas las mañanas excepto 
los miércoles. Vea si existe algún curso que cumpla con sus necesidades

3.- Otra persona necesita aprender JavaScript, tiene disponibles todos las tardes excepto los jueves 
y quiere un curso que no supere las 15 clases para el mes de setiembre. Busque algún curso para 
esta persona
*/

-- ayuda
 create table cursos(
  codigo tinyint unsigned auto_increment,
  tema varchar(20) not null,
  dias set ('lunes','martes','miercoles','jueves','viernes','sabado') not null,
  horario enum ('AM','PM') not null,
  clases tinyint unsigned default 1,
  fechainicio date,
  costo decimal(5,2) unsigned,
  primary key(codigo)
 );

 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('PHP básico','lunes,martes,miercoles','AM',18,'2006-08-07',200);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('PHP básico','lunes,martes,miercoles','PM',18,'2006-08-14',200);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('PHP básico','sabado','AM',18,'2006-08-05',280);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('PHP avanzado','martes,jueves','AM',20,'2006-08-01',350);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('JavaScript','lunes,martes,miercoles','PM',15,'2006-09-11',150);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('Paginas web','martes,jueves','PM',10,'2006-08-08',250);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('Paginas web','sabado','AM',10,'2006-08-12',280);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('Paginas web','lunes,viernes','AM',10,'2006-08-21',200);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('Paginas web','lunes,martes,miercoles,jueves,viernes','AM',10,'2006-09-18',180);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo) values('Paginas web','lunes,viernes','PM',10,'2006-09-25',280);
 insert into cursos (tema, dias,horario,clases,fechainicio,costo)values('JavaScript','lunes,martes,viernes,sabado','PM',12,'2006-09-18',150);

/*Ejerciceo 5*/
/*Una empresa tiene registrados sus clientes en una tabla llamada "clientes", también tiene una 
tabla "provincias" donde registra los nombres de las provincias.
1.- Queremos saber de qué provincias no tenemos clientes
2.- Queremos saber de qué provincias si tenemos clientes, sin repetir el nombre de la provincia
3.- Omita la referencia a las tablas en la condición "on" para verificar que la sentencia no se 
ejecuta porque el nombre del campo "codigo" es ambiguo (ambas tablas lo tienen)
*/

create table clientes (
  codigo int unsigned auto_increment,
  nombre varchar(30) not null,
  domicilio varchar(30),
  ciudad varchar(20),
  codigoProvincia tinyint unsigned,
  telefono varchar(11),
  primary key(codigo)
 );

 create table provincias(
  codigo tinyint unsigned auto_increment,
  nombre varchar(20),
  primary key (codigo)
 );

 insert into provincias (nombre) values('Cordoba');
 insert into provincias (nombre) values('Santa Fe');
 insert into provincias (nombre) values('Corrientes');
 insert into provincias (nombre) values('Misiones');
 insert into provincias (nombre) values('Salta');
 insert into provincias (nombre) values('Buenos Aires');
 insert into provincias (nombre) values('Neuquen');

 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Marcos', 'Colon 111', 'Córdoba',1,'null');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Perez Ana', 'San Martin 222', 'Cruz del Eje',1,'4578585');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Garcia Juan', 'Rivadavia 333', 'Villa Maria',1,'4578445');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Perez Luis', 'Sarmiento 444', 'Rosario',2,null);
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Pereyra Lucas', 'San Martin 555', 'Cruz del Eje',1,'4253685');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Gomez Ines', 'San Martin 666', 'Santa Fe',2,'0345252525');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Torres Fabiola', 'Alem 777', 'Villa del Rosario',1,'4554455');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Carlos', 'Irigoyen 888', 'Cruz del Eje',1,null);
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Ramos Betina', 'San Martin 999', 'Cordoba',1,'4223366');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Lucas', 'San Martin 1010', 'Posadas',4,'0457858745');

/*Ejerciceo 6*/
/*Un club dicta clases de distintos deportes. En una tabla llamada "socios" guarda los datos de sus 
socios y en una tabla denominada "inscriptos" almacena la información necesaria para las 
inscripciones de los socios a los distintos deportes.
1.- Realice un "left join" de la tabla "socios" a "inscriptos" buscando coincidencia de "documento":
 select s.documento,nombre,i.deporte,i.año,i.matricula (Ayuda :Fijate
 que el socio que no está inscripto en ningún deporte tiene la fila seteada a "null".)
2.- Realice un "right join" para obtener la misma salida anterior
3.- Ingrese una inscripción de alguien que no sea socio (documento que no se encuentre en la 
tabla "socios"): insert into inscriptos values ('26333444','basquet','2006','n');
4.- Realice un "right join" desde la tabla "socios" a "inscriptos" buscando coincidencia de documento (Ayuda : Note que la persona con documento "26333444" no se encuentra en "socios", la columna "nombre" 
(correspondiente a la tabla "socios") contiene "null")
*/
 create table socios(
  documento char(8) not null,
  nombre varchar(30),
  domicilio varchar(30),
  primary key(documento)
 );

 create table inscriptos(
  documento char(8) not null, 
  deporte varchar(15) not null,
  año year,
  matricula char(1), /*si esta paga ='s' sino 'n'*/
  primary key(documento,deporte,año)
 );

 insert into socios values('22333444','Juan Perez','Colon 234');
 insert into socios values('23333444','Maria Lopez','Sarmiento 465');
 insert into socios values('24333444','Antonio Juarez','Caseros 980');
 insert into socios values('25333444','Marcelo Pereyra','Sucre 349');

 insert into inscriptos values ('22333444','natacion','2005','s');
 insert into inscriptos values ('22333444','natacion','2006','n');
 insert into inscriptos values ('23333444','natacion','2005','s');
 insert into inscriptos values ('23333444','tenis','2006','s');
 insert into inscriptos values ('23333444','natacion','2006','s');
 insert into inscriptos values ('24333444','tenis','2006','n');
 insert into inscriptos values ('24333444','basquet','2006','n');

/*Ejerciceo 7*/

/*Una empresa de seguridad almacena los datos de sus guardias de seguridad en una tabla 
llamada "guardias". también almacena los distintos sitios que solicitaron sus servicios en una 
tabla llamada "tareas"
1.- La empresa quiere que todos sus empleados realicen todas las tareas
2.- Obtenga la misma salida realizando un simple "join" sin parte "on"
*/
create table guardias(
  documento char(8),
  nombre varchar(30),
  sexo char(1), /* 'f' o 'm' */
  domicilio varchar(30),
  primary key (documento)
 );

 create table tareas(
  codigo tinyint unsigned auto_increment,
  domicilio varchar(30),
  descripcion varchar(30),
  horario char(2), /* 'AM' o 'PM'*/
  primary key (codigo)
 );

 insert into guardias values('22333444','Juan Perez','m','Colon 123');
 insert into guardias values('23333444','Lorena Viale','f','Sarmiento 988');
 insert into guardias values('24333444','Alberto Torres','m','San Martin 567');
 insert into guardias values('25333444','Luis Ferreyra','m','Chacabuco 235');
 insert into guardias values('26333444','Irma Gonzalez','f','Mariano Moreno 111');

 insert into tareas (domicilio,descripcion,horario) values('Colon 1111','vigilancia exterior','AM');
 insert into tareas (domicilio,descripcion,horario) values('Urquiza 234','vigilancia exterior','PM');
 insert into tareas (domicilio,descripcion,horario) values('Peru 345','vigilancia interior','AM');
 insert into tareas (domicilio,descripcion,horario) values('Avellaneda 890','vigilancia interior','PM');

  /*Ejerciceo 8*/

/*Un club dicta clases de distintos deportes. En una tabla llamada "socios" guarda los datos de sus 
socios y en una tabla denominada "inscriptos" almacena la información necesaria para las 
inscripciones de los socios a los distintos deportes.
1.- Realice un "natural join" de ambas tablas
2.- Obtenga el mismo resultado con un "join"
3.- Realice un "left join" de la tabla "socios" a "inscriptos" buscando coincidencia de "documento"
4.- Realice un "natural left join" para obtener la misma salida anterior
5.- Realice un "natural right join" para obtener la misma salida anterior
*/

 create table socios(
  documento char(8) not null,
  nombre varchar(30),
  domicilio varchar(30),
  primary key(documento)
 );

 create table inscriptos(
  documento char(8) not null, 
  deporte varchar(15) not null,
  año year,
  matricula char(1), /*si esta paga ='s' sino 'n'*/
  primary key(documento,deporte,año)
 );

 insert into socios values('22333444','Juan Perez','Colon 234');
 insert into socios values('23333444','Maria Lopez','Sarmiento 465');
 insert into socios values('24333444','Antonio Juarez','Caseros 980');
 insert into socios values('25333444','Marcelo Pereyra','Sucre 349');

 insert into inscriptos values ('22333444','natacion','2005','s');
 insert into inscriptos values ('22333444','natacion','2006','n');
 insert into inscriptos values ('23333444','natacion','2005','s');
 insert into inscriptos values ('23333444','tenis','2006','s');
 insert into inscriptos values ('23333444','natacion','2006','s');
 insert into inscriptos values ('24333444','tenis','2006','n');
 insert into inscriptos values ('24333444','basquet','2006','n');

/* Ejerciceo 9*/

/*
Una empresa tiene registrados sus clientes en una tabla llamada "clientes", también tiene una 
tabla "provincias" donde registra los nombres de las provincias de las cuales son oriundos los 
clientes.

1.- Agrupe por nombre de provincia y cuente la cantidad de clientes por provincia 
2.- Agrupe por nombre de provincia y cuente la cantidad de clientes por provincia usando un "left
3.- Agrupe por nombre de provincia y muestre la cantidad de clientes por provincia usando un "join" 
de las provincias en las cuales tenemos 2 o más clientes
*/

 create table clientes (
  codigo int unsigned auto_increment,
  nombre varchar(30) not null,
  domicilio varchar(30),
  ciudad varchar(20),
  codigoprovincia tinyint unsigned,
  telefono varchar(11),
  primary key(codigo)
 );

 create table provincias(
  codigo tinyint unsigned auto_increment,
  nombre varchar(20),
  primary key (codigo)
 );

 insert into provincias (nombre) values('Cordoba');
 insert into provincias (nombre) values('Santa Fe');
 insert into provincias (nombre) values('Corrientes');
 insert into provincias (nombre) values('Misiones');
 insert into provincias (nombre) values('Salta');
 insert into provincias (nombre) values('Buenos Aires');
 insert into provincias (nombre) values('Neuquen');

 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Marcos', 'Colon 111', 'Córdoba',1,'null');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Perez Ana', 'San Martin 222', 'Cruz del Eje',1,'4578585');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Garcia Juan', 'Rivadavia 333', 'Villa Maria',1,'4578445');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Perez Luis', 'Sarmiento 444', 'Rosario',2,null);
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Pereyra Lucas', 'San Martin 555', 'Cruz del Eje',1,'4253685');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Gomez Ines', 'San Martin 666', 'Santa Fe',2,'0345252525');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Torres Fabiola', 'Alem 777', 'Villa del Rosario',1,'4554455');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Carlos', 'Irigoyen 888', 'Cruz del Eje',1,null);
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Ramos Betina', 'San Martin 999', 'Cordoba',1,'4223366');
 insert into clientes (nombre,domicilio,ciudad,codigoProvincia,telefono) values ('Lopez Lucas', 'San Martin 1010', 'Posadas',4,'0457858745');

/*Ejerciceo 10*/

/*
Un video club que alquila películas en video guarda información de sus películas en alquiler, sus 
socios y los alquileres en 3 tablas llamadas "peliculas", "socios" y "alquileres" respectivamente.

1.- Muestre toda la información de los "alquileres" (nombre de la película, nombre del socio, fecha 
de préstamo y de devolución)
2.- Muestre la cantidad de veces que se alquiló cada película
3.- Muestre la cantidad de películas que alquiló cada socio
4.- Muestre la cantidad de películas DISTINTAS que alquiló cada socio
5.- Muestre la cantidad de películas alquiladas por mes por cada socio ordenado por mes
*/


 create table peliculas (
  codigo smallint unsigned auto_increment,
  titulo varchar(30) not null,
  actores varchar(40),
  duracion tinyint unsigned,
  primary key (codigo)
 );

 create table socios(
  codigo smallint unsigned auto_increment,
  documento char(8),
  nombre varchar(30),
  domicilio varchar(30),
  primary key (codigo)
 );
 
 create table alquileres(
  codigopelicula smallint unsigned not null,
  codigosocio smallint unsigned not null,
  fechaprestamo date not null,
  fechadevolucion date,
  primary key (codigopelicula,fechaprestamo)
 );

 insert into peliculas (titulo,actores,duracion) values('Elsa y Fred','China Zorrilla',90);
 insert into peliculas (titulo,actores,duracion) values('Mision imposible','Tom Cruise',120);
 insert into peliculas (titulo,actores,duracion) values('Mision imposible 2','Tom Cruise',180);
 insert into peliculas (titulo,actores,duracion) values('Harry Potter y la piedra filosofal','Daniel H.',120);
 insert into peliculas (titulo,actores,duracion) values('Harry Potter y la camara secreta','Daniel H.',150);

 insert into socios (documento,nombre) values('22333444','Juan Lopez');
 insert into socios (documento,nombre) values('23333444','Diana Perez');
 insert into socios (documento,nombre) values('24333444','Luis Fuentes');

 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(1,1,'2006-07-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(2,1,'2006-07-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(3,1,'2006-07-12');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(1,2,'2006-08-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(3,2,'2006-08-12');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(4,2,'2006-08-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(1,3,'2006-09-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(2,3,'2006-08-02');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(3,3,'2006-08-15');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(4,3,'2006-08-22');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(4,1,'2006-08-25');
 insert into alquileres (codigopelicula,codigosocio,fechaprestamo)  values(1,3,'2006-08-25');


  /*Ejerciceo 11*/

  /*
	Un video club que alquila películas en video guarda información de sus películas en la 
tabla "peliculas".

1.- Guarde en dos variables el valor de duración de la película más larga y el de la más corta
2.- Muestre todos los datos de ambas peliculas; 
3.- Guarde en una variable el nombre del actor de la película de mayor duración
4.- Muestre todas las películas en las cuales trabaja el autor almacenado en la variable "@actor"
  */


 create table peliculas (
  codigo smallint unsigned auto_increment,
  titulo varchar(30) not null,
  actor varchar(30),
  duracion tinyint unsigned,
  primary key (codigo)
 );

 insert into peliculas (titulo,actor,duracion) values('Elsa y Fred','China Zorrilla',90);
 insert into peliculas (titulo,actor,duracion) values('Mision imposible','Tom Cruise',120);
 insert into peliculas (titulo,actor,duracion) values('Mision imposible 2','Tom Cruise',180);
 insert into peliculas (titulo,actor,duracion) values('Harry Potter y la piedra filosofal','Daniel H.',120);
 insert into peliculas (titulo,actor,duracion) values('Harry Potter y la camara secreta','Daniel H.',150);