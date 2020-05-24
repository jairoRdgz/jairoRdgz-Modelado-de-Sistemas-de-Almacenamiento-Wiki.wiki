# Modelado de Sistemas de información

El curso de modelado de sistemas de información es un curso que cubre el proceso de diseño de una base de datos.

El proceso de diseño de una base de datos consiste en una serie de pasos con el objetivo de que la base de datos cumpla con ciertos requisitos.

Consiste en recolectar la información de los requerimientos y analizar la información que va a ser almacenada en la base de datos, crear un diseño conceptual en el que funciona como filtro para verificar qué información  va a terminar dentro de la BD, un diseño lógico en el que se crea un diagrama que muestra el comportamiento de la información de la BD, un diseño fisco que hace referencia a que lenguaje de administracion de base de datos y que tipo de servidor  va a ser utilizado y finaliza con la implementación del sistema de almacenmiento.

![Proceso Modelado](http://materials.cv.uoc.edu/daisy/Materials/PID_00213707/html5/img/05585_m1_01.gif)


## Indice
1. [Elementos del modelado](#Elementos-del-modelado)

   1.1. [Entidades](#Entidades).

   1.2. [Atributos](#Atributos).

   1.3. [Relaciones](#Relaciones).

2. [Modelo conceptual](#Modelo-conceptual).

   2.1. [Notación ER de Chen](#Notación-ER-de-Chen).

   2.2. [Notación Pata de gallina](#Notación-Pata-de-gallina).

   2.3. [ER de Chen Vs. Pata de gallina](#ER-de-Chen-Vs.-Pata-de-gallina).

3. [Modelo relacional y bases de datos](#Modelo-relacional-y-bases-de-datos).

4. [SQL](#SQL).

5. [Recomendaciones y buenas prácticas](#Recomendaciones-y-buenas-prácticas).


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

### Notación ER de Chen

El modelo entidad-relación es una forma simple de representar las entidades de una base de datos definida por Peter Chen en 1976.

Consta de las entidades (representadas en figura de rectángulos y doble rectángulo si es débil), las relaciones entre ellas (representadas por rombos) las cuales en las líneas que las unen con sus respectivas entidades tienen la cardinalidad siendo “muchos” representado con una “N” y los atributos de dichas entidades (representados como rectángulos ovalados); un aspecto importante es que las claves primarias se representan como un atributo subrayado.

![Partes modelo ER](https://userscontent2.emaze.com/images/860afd83-481c-4605-9da2-ae23ab5d10f8/ce9095cf7603971b6631bc2054311f89.png)

Para nuestro caso de empresa el modelo ER de Chen se vería como el siguiente ejemplo:
![Ejemplo modelo ER](C:\Users\rdgz\Desktop\Universidad\Modelado de Sistemas\Final Final Modelado\Ejemplo Modelado.png
)

