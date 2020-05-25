# Modelado de Sistemas de información

El curso de modelado de sistemas de información es un curso que cubre el proceso de diseño de una base de datos.

El proceso de diseño de una base de datos consiste en una serie de pasos con el objetivo de que la base de datos cumpla con ciertos requisitos.

Consiste en recolectar la información de los requerimientos y analizar la información que va a ser almacenada en la base de datos, crear un diseño conceptual en el que funciona como filtro para verificar qué información  va a terminar dentro de la BD, un diseño lógico en el que se crea un diagrama que muestra el comportamiento de la información de la BD, un diseño fisco que hace referencia a que lenguaje de administracion de base de datos y que tipo de servidor  va a ser utilizado y finaliza con la implementación del sistema de almacenmiento.

![Proceso Modelado](http://materials.cv.uoc.edu/daisy/Materials/PID_00213707/html5/img/05585_m1_01.gif)


***
| Indice |
|-----------|
|1. [Elementos del modelado](#Elementos-del-modelado)|
  1.1. [Entidades](#Entidades).
  1.2. [Atributos](#Atributos).
  1.3. [Relaciones](#Relaciones).
|2. [Modelo conceptual](#Modelo-conceptual).|
  2.1. [Notación MER de Chen](#Notación-MER-de-Chen).
  2.2. [Notación Pata de gallina](#Notación-Pata-de-gallina).
  2.3. [MER de Chen Vs. Pata de Gallina](#MER-de-Chen-Vs-Pata-de-Gallina).
|3. [Modelo relacional y bases de datos](#Modelo-relacional-y-bases-de-datos).
|4. [SQL](#SQL).|
|5. [Recomendaciones y buenas prácticas](#Recomendaciones-y-buenas-prácticas).|
***


## Elementos del modelado

### Entidades
Es la representación de un objeto o concepto del mundo real en la base de datos, siendo cada representación única aun si existen varias entidades del mismo tipo. Las entidades serán los elementos acerca de los cuales queremos guardar información en nuestra base de datos.

### Atributos
Son las propiedades o características que tiene una relación, aunque pueden existir muchas características solo se modelan como atributos las más relevantes, entre las cuales debe existir un atributo que distingue una entidad de otras de su mismo tipo, a este atributo se le llama identificador.

### Relaciones
Es la conexión entre dos conjuntos de entidades la cual nos indica una asociación entre las mismas, también puede describir una dependencia.

Existen relaciones llamadas **roles**, las cuales se presentan cuando una entidad presenta relación con ella misma de una forma recursiva.

También las relaciones pueden ser de dos tipos. Cuando una relación puede no existir siempre es **opcional** y cuando la relación siempre existe es **mandatoria**.

Y por último las relaciones tienen la característica de tener una cardinalidad, lo que nos indica su asociación con las entidades que relaciona, estas pueden tener diferentes valores, **uno** y/o **muchos**. Como las relaciones están asociadas a dos conjuntos de entidades se pueden dar las combinaciones en las que una relación sea de: **uno a uno** -- **muchos a muchos** -- **uno a muchos**.

### Ejemplo

La empresa vojabes Inc. requiere almacenar la información de las ventas de sus diferentes locales.
los directivos de la empresa le informan que necesitan saber qué productos están siendo vendidos en cada local y que empleado los esta vendiendo para poder realizar la respectiva remuneración.. De cada local se almacenará su código de identificación y su dirección, además de esto cada local cuenta con un administrador y con los empleados a su cargo, de los empleado se sabe su código en la empresa, su nombre, qué productos ha vendido, cuántos productos ha vendido y el precio total de cada venta.
cada local vende diferentes productos por lo que es necesario almacenar los nombres y precios de cada uno de estos.



## Modelo conceptual

En pocas palabras el modelo conceptual es una representación gráfica del problema en donde se muestran las partes de la base de datos. Es importante para identificar de mejor manera cómo se relacionan los distintos aspectos que conforman el mundo que modelamos.

### Notación MER de Chen

El modelo entidad-relación es una forma simple de representar las entidades de una base de datos definida por Peter Chen en 1976.

Consta de las entidades representadas en figura de rectángulos y en el caso de ser débil un doble rectángulo, las relaciones entre ellas representadas por rombos las cuales en las líneas que las unen con sus respectivas entidades tienen la cardinalidad siendo “uno” representado con un “1” y “muchos” representado con una “N” y los atributos de dichas entidades representados como rectángulos ovalados teniendo en cuenta que las claves primarias se representan como un atributo subrayado.


![Partes modelo ER](https://userscontent2.emaze.com/images/860afd83-481c-4605-9da2-ae23ab5d10f8/ce9095cf7603971b6631bc2054311f89.png)

![ejemplo mer](https://github.com/jairoRdgz/jairoRdgz-Modelado-de-Sistemas-de-Almacenamiento-Wiki/blob/master/Ejemplo%20Modelado.png)

### Notación Pata de Gallina

También una de las notaciones más usadas es la conocida como “Pata de gallina” descripción que cobrará sentido más adelante.

Las entidades se representan como un rectángulo con los bordes redondeados y dentro de los cuales también se presentan los atributos como una lista bajo el nombre de la entidad, antes de cada atributo puede haber símbolos como por ejemplo “*” el cual significa que el atributo es obligatorio o “°” si es opcional y “#” significa que es el atributo identificador de la entidad. Por otro lado las relaciones son líneas que unen a las entidades y también varían según su connotación, si es una línea ininterrumpida es obligatoria, si es punteada es opcional y al final si termina en 3 pequeñas líneas que se dividen (asemejándose a la pata de una gallina) significa que la relación hacia esa entidad es de “Muchos”.

![ejemplo pata gallina](https://github.com/jairoRdgz/jairoRdgz-Modelado-de-Sistemas-de-Almacenamiento-Wiki/blob/master/Relational_1.png)

### MER de Chen Vs Pata de Gallina

**Diferencias**

La principal y notable diferencia entre ambas notaciones se da en cómo se representan las relaciones, siendo en la pata de gallina omitido por completo el rombo dejando la relación solo en una línea, además de que la cardinalidad no se muestra sobre la línea sino que se da a entender por la forma de la misma. Esto puede llegar a causar problemas si necesitamos una cardinalidad específica pues la pata de gallina solo puede representar o uno o muchos.

Podemos notar otras diferencias como la representación de los atributos de una entidad, en la notación Chen se encuentran enlazadas a la entidad y en pata de gallina se encuentran dentro de la entidad. Sin embargo no crean una notable diferencia a la hora de ser implementadas con tal de entender el problema, a diferencia de las diferencias de las relaciones.


**Similitudes**

En ambas notaciones podemos ver que predominan las entidades como el esqueleto principal del modelo y en base a ellas se acomodan las demás partes, esto debido a que las entidades son los objetos más importantes de nuestro problema pues es de quienes necesitamos gestionar datos.

De una forma general, la principal y más importante similitud entre estas dos notaciones es que ambas tienen el mismo objetivo, el modelado de una base de datos de forma detallada, su representación gráfica que nos ayude a un mejor entendimiento del problema, por lo que no hay una notación mejor o peor, simplemente tenemos mas formas de hacerlo y utilizamos la que mejor se ajuste a nuestro problema.

![ejemplo pata gallina](https://github.com/jairoRdgz/jairoRdgz-Modelado-de-Sistemas-de-Almacenamiento-Wiki/blob/master/Relational_1.png)

![ejemplo mer](https://github.com/jairoRdgz/jairoRdgz-Modelado-de-Sistemas-de-Almacenamiento-Wiki/blob/master/Ejemplo%20Modelado.png)

## Modelo relacional y bases de datos

El modelo relacional para las bases de datos es un modelo basado en la lógica de predicados y las teorías de conjuntos, postulado para su uso por primera vez en 1970 por su creador *Edgar Frank Codd* se convirtió en un paso primordial a la hora de modelar el mundo de un problema.

En el modelo relacional se toman los datos como conjuntos que se organizan en una tabla por tuplas, en donde cada fila seria un registro de la entidad o relación que representa la tabla y es vista como una N-tupla (N dependiendo del número de datos) donde se ven los diferentes datos que conforman a la entidad o relación, y las columnas serían los campos los datos que conforman las tuplas, teniendo cada columna un único tipo de datos. De esta forma se pueden organizar los registros de una forma que facilita visualizar cada conjunto de datos.

## SQL 

SQL (por sus siglas en inglés Structured Query Language; en español lenguaje de consulta estructurada) es un lenguaje de dominio específico utilizado en programación, diseñado para administrar, y recuperar información de sistemas de gestión de bases de datos relacionales.

Ahora vamos a transformar en tablas para nuestra base de datos los distintos elementos de los modelos conceptuales, usando el lenguaje de dominio SQL mediante diferentes comando para la creación de tablas.

Todas las entidades se transforman en tablas, algunas de las relaciones también lo hacen, y todos los atributos de estas tablas se convierten en columnas de las mismas.

Para crear, llenar, modificar y buscar tablas usando el lenguaje SQL vamos a usar los siguientes comandos basados en el ejemplo planteado al comienzo:

### CREATE TABLE: 

Este comando se encarga de crear una nueva tabla, se deben especificar las columnas o atributos de esta tabla al crearse junto con los tamaños o caracteristicas del tipo de informacion que sera almacenada en estas columnas.
 
CREATE TABLE nombre_de_tabla(atributo1 tipoAtributo(tamaño), atributo2 tipoAtributo(tamaño),...);

CREATE TABLE local (
idlocal CHAR(4),
direccion VARCHAR(30),
PRIMARY KEY(idLocal)
);

### INESERT:

Este comando se encarga del llenado de las tablas ya creadas, las tablas se llenan una fila a la vez y se llenan unicamente con los valores especificados en la creacion de la tabla o tambien se llenaran unicamente las columnas especificadas en el mismo comando INSERT

INSERT INTO nombre_de_tabla(atributo1, atributo2,...) VALUES ("valor 1", "valor 2",...);

INSERT INTO local (idLocal, direccion) VALUES ('A001',"Cra 123 #345");

### SELECT: 

Este comando se encarga de la busqueda y filtrado de la informacion de las tablas este comando tiene dos variantes el SELECT * que hace una busqueda de todas las filas que cumplan con la condicion de busqueda y el SELECT atributo1, atributo2,... que unicamente buscara y mostrara las columnas especificadas en esta.

SELECT * FROM nombre_de_tabla WHERE (condicion de busqueda);  

SELECT * FROM local WHERE idlocal = 'A001'; 

## Recomandaciones y buenas practicas

* siempre crea un modelo relacional antes de crear tus tablas en sql pues de esta forma es mas facil encontrar errores en el diseño
* si la condicion de busqueda al usar el comando SELECT se deja en blanco o se coloca un 1 el resultado de la busqueda seran todas las filas
* siempre ten en cuenta que tipo de informacion y cuanta vas a almacenar en el momento de escoger que tipo de variable va a recibir dicha informacion esto con el objetivo de que toda la informacion sea almacenada correctamente y que la base de datos no resulte mas pesada de lo necesario


