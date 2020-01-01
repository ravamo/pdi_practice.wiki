Ahí vamos otra vez, siempre me preguntan cómo organizo mis proyectos y mi metodología de trabajo en general y con las ETL en particular pues hoy os voy a comentar de en visión general como suelo trabajar. Tendremos varias partes y la primera es la puesta en marcha.
Antes de nada voy a dar varios supuestos :
* Usamos git
* Usamos test unitarios / integracion
* Docker

Mi estructura de proyecto tiene un repositorio general que le podemos dar el nombre que se quiera , por ejemplo **solutions**,**bi-solution**,**anality-repository**,etc..

## Naming Standards
La nomenclatura es muy importante ya que asegura no tener errores y una forma organizada. No es más que llevar las típicas prácticas de programaciòn a las ETL. Mis guías de estilo contempla más o menos los siguientes ámbitos:

Nombre de los ficheros **snake case** Como por ejemplo **"read_mysql_database.ktr"**
Hay veces que pongo *job_xxxx* para saber que es un trabajo o *trans_xxxxx* para las transformaciones. (opcional para mi)
Nombre de los pasos **camel case** como por ejemplo "TableOutData"
La ruta está parametrizada por variable de entorno, normalmente puedes usar la variable "Internal.Entry.Current.Directory" pero yo uso bi_path o solution_path y la tengo definida en el kettle.properties o en la el entorno.
* Trabajo principal lo llamo main (main.kjb o main.ktr).

Hitachi tiene sus propias guías de estilo por si las quereis buscar. Yo no soy muy fan de ese Naming Standards pero hay que adaptarse a lo que más os guste. Lo principal es tener una nomenclatura.

# Common folder

Esta carpeta tiene toda las ETL que son genéricas y reutilizables principalmente las que uso a nivel de Mapping o con Inyecciòn de ETL:

* Table outpuet genéricos con configuraciones aprobadas por los DBA
* Parseos de ficheros
* Consultas an Apis
* etc..

Esta es una carpeta protegida mediante un **hook de git** es importante entender que solo ciertas personas van a poder modificar esos trabajos, ya explicaremos más adelante que es un hook de git y cómo funciona. No es que forme parte de este post pero pondre una secciòn.

# Code folder

Aquí es donde se guarda las etl de los proyecto , normalmente las agrupo por funcionalidad o por concepto. Dentro de este directorio tengo una estructura secundaria dependiendo de algunos factores. Cómo es tiempo y madurez del equipo.

## SQL (Opcional)

Me gusta dejar las SQL fuera de los pasos para así poder modificarlas directamente sin tener que abrir la ETL. Pero tiene otro punto de vista y es que hay que cargar esas querys en tiempo de ejecución. Yo tengo un Framework para esta parte no quiero entrar mucho en este aspecto pero si queréis desacoplar todo se puede hacer nada más.

## Js/Java/Shell (Opcional)

Igual que hemos hecho para las SQL utilizo una carpeta para todo el código ya sea js,Java,Shell,Python,etc..

## Conf (Opcional)
Carpeta con configuraciones locales de la etl.

# Hooks

Son acciones/scripts que se lanzan al realizar acciones de git están en la carpeta ``` .git/hooks/  ``` de cada proyecto 
Se permiten scripts en shell,python,ruby , etc..

[HowTo](https://www.digitalocean.com/community/tutorials/how-to-use-git-hooks-to-automate-development-and-deployment-tasks)

# PDI Lint

Es un pequeño script de ruby con el que comprobamos ciertas cosas de las ETL , de manera habitual están como un Hook de git en el pre-commit y luego en el primer paso de nuestro CI. 
* Básicamente miramos tipo de conexión a base de datos
* CodeStyle de las ETL
* Ficheros que no son llamados(ETL huérfanas) o que esta desactivado su flujo
* Típicos errores de performance
* Ruta a un fichero esta como variable y no como ruta absoluta,etc..




