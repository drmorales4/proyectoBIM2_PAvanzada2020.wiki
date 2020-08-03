# Analisis Exploratorio de datos Usando Spark
## Spark
### Leer datos desde un archivo csv

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/1_lectura.PNG)

Básicamente se esta utilizando el objeto spark para leer información que esta en el csv ahí mencionado, haciéndole algunas configuraciones, por ejemplo, estoy infiriendo en el esquema, un esquema sirve para saber los tipos de datos de cada una de las columnas; y también estoy configurando para que reconozca las cabeceras, y al final se lee el csv que se ubica en esa dirección.

### Crear un Esquema

Si la data es muy grande, el tiempo que le va a tomar a spark inferir el esquema va a ser mucho, por lo tanto podemos crear un esquema y entregarle a spark diciéndole ya cual es el esquema de datos con el que se va a trabajar. Lo que tiene un esquema son los nombres de las columnas con los tipos de valores que son cada columna. Esto tiene algunas ventajas como evitar que spark haga la determinación del esquema que puede llegar a ser muy lento, y también permite determinar errores si los datos no coinciden con el esquema.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/2_estructura.PNG)

Primero importar datos necesarios. Luego creamos un objeto StructType y dentro existe un arreglo de StructField, y vamos poniendo como se van a llamar las columnas y también poniendo cual va a ser el tipo de dato. Y ya tenemos el esquema creado

### Leer datos con esquema
Enviamos al objeto spark el esquema creado anteriormente, al momento de la lectura le enviamos atraves de spark read `.schema(myDataSchema)` le digo cual es el esquema que le estoy enviando y le quitamos la parte de inferir esquema.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/3_lectura2.PNG)

### Imprimir Esquema
`data.printSchema`

Imprime el esquema que tiene el DataFrame.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/4_esquema.PNG)

### Contar Numero de elementos
Usamos `data.count` para contar la cantidad de filas que tiene el DataFrame.

## Descripción de Datos
### describe
`data.describe("anio", "mes", "provincia", "canton", "ingreso_laboral").show()`

Imprime una tabla de resumen de cada una de las columnas que se hayan puesto a describir. Cuenta cuantos elementos o filas hay, muestra la media junto a la desviación estándar, también muestra el min y el max. Se puede describir una sola varible o tambien en grupo. El .show se usa para mostrar

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/5_describe.PNG)

Cuando se usa el describe a un tipo de datos String o cadena, solo presenta la cantidad total, el valor max y el valor min
### select 
Usar select para seleccionar las columnas que solamente queremos mostrar 
`data.select("area").show()`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/6_select.PNG)

Con el distict para que muestre los valores únicos que existen, sin repetirse
`data.select("area").distinct().show`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/7_select2.PNG)

Usar el .short("Var") para ordenar los resultados
`data.select("area").distinct().sort("area").show`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/8_select3.PNG)

### grupoBy
Hacer que se agrupen por valores de alguna variable que le especifiquemos, por ejemplo, agrupar por la varible de grupo_ocupacion y hacer un conteo y ordenar por grupo_ocupacion mismo

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/9_group.PNG)

Usar en el .show() la palabra **false** para que el resultado salga toda la cadena de texto.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/10_grupo2.PNG)

### summary
Es casi igual al **describe** pero en este caso se puede especificar los resultados que quiero que me muestre.

`data.select("area", "genero", "estado_civil", "nivel_de_instruccion", "etnia", "condicion_actividad", "sectorizacion", "grupo_ocupacion", "rama_actividad").summary("count", "max", "min").show()`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/11_summary.PNG)

## Usos y ejemplos
### Diferentes condiciones de actividad
`data.select("condicion_actividad").distinct().show`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/12_condicion.PNG)

Consulta para seleccionar las distintas condiciones de actividad que hay
### Diferentes estados civiles
`data.select("estado_civil").distinct().show`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/13_estadocivil.PNG)

Es una consulta para describir los diferentes estados civiles que existen
### Describir edades
`data.describe("edad").show()`

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/14_edades.PNG)

En este caso estamos describiendo edades para conocer cual son los valores min y max, para su analisis posterior
### Dividir la data en menores y mayores de edad
Saber cual es la cantidad de personas mayores y menores de edad y generar 2 nuevos DataFrame con esta informacion de menores y mayores de edad

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/15_menores.PNG)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/16_mayores.PNG)

El **.where** nos sirve para poner condiciones.
### Porcentaje que representan los menores y mayores de edad
Evidenciar cual es el porcentaje que representan los menores y mayores de edad con respecto a todos la data

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/17_porcentajes.PNG)

### Porcentajes de mayores de edad que tienen un empleo adecuado y son casados
Conocer el porcentaje de mayores de edad que tienen un empleo adecuado y que estan casados, en este caso ya usamos el dataFrame de mayores de edad

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/18_casados.PNG)


### Cuantas personas mayores de edad tienen un empleo no remunerado.
Conocer la cantidad de personas que son menores de edad y que trabajan pero no tienen remuneración.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/19_empleoNoremunerado.PNG)

### Porcentaje de persona de la tercera edad cuentan con un Subempleo por insuficiencia de ingresos
Conocer el porcentaje que representan las personas de tercera edad pero que tienen un Subempleo por insuficiencia de ingresos. En este caso creamos un nuevo DataFrame con las edades que sean mayores a 65 años

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/20_terceraEdad.PNG)

Y luego sacamos el porcentaje

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/21_terceraEdad.PNG)

### Cuantas personas mayores de edad hombres, de tienen un Subempleo por insuficiencia de tiempo de trabajo
Saber la cantidad de personas mayores de edad hombres, que están en una situación de Subempleo por insuficiencia de tiempo de trabajo

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/22_hombres.PNG)

En el **where** deben ir 2 condiciones

### Cual es el porcentaje de personas menores de edad que tienen un desempleo abierto y un Desempleo oculto
Conocer que porcentaje representan los menores de edad que tienen un desempleo abierto, esto quiere decir que están buscando trabajo pero que no han encontrado, y conocer el porcentaje que tienen un desempleo oculto, aquellos que no tienen un empleo y tampoco lo están buscando 

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/23_porcentaje.PNG)

### Cuantos hombres y mujeres mayores de edad cuentan con un empleo adecuado
Cantidad de hombres y mujeres que son mayores de edad y que tienen un empleo adecuado

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/24_adecuado.PNG)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/25_adecuado.PNG)

En este caso creamos 2 nuevos DataFrame con los generos hombre y mujer
### Salario mínimo y máximo de hombres y mujeres que tienen un empleo adecuado
Conocer el salario mínimo y máximo de hombres y mujeres, aquellos que tengan un empleo adecuado

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/26_min.PNG)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/27_max.PNG)

## Pivot
Se las conoce como tablas dinámicas. Se usa principalmente como una herramienta para el procesamiento de grandes cantidades de datos. Estas tablas con capaces de clasificar, contar, totalizar, entre otras funciones estadísticas. De forma automática de los DataFrame.

`data.groupBy("etnia").pivot("genero").count.orderBy("etnia").show()`

Lo que primero tenemos que hacer es agrupar, en este caso por etnia, luego de agrupar llamo al método pivot y le digo cuales van a ser las columnas, en este caso genero, luego se pone lo que va a ir en la intersección de estas 2 variables, en este caso le ponemos para conocer la cantidad, por lo tanto ponemos un **count **, lo ordenamos por etnia y lo mostramos.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/28_pivote.PNG)

## Display
En el caso de databricks para realizar visualizaciones se usa la función display, admite varios tipos de datos y visualizaciones.

Es la forma más fácil de crear una visualización de DataFrame en Databricks es llamar display(<dataframe-name>). Por ejemplo, si tiene un Spark DataFrame diamonds_dfde un conjunto de datos de diamantes agrupados por color de diamante, calcula el precio promedio y llama

Podemos repetir la misma consulta del **pivot**, le quitamos el .show() del final, y lo encerramos usando un display()

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/29_display.PNG)

Lo que nos muestra es una tabla ya con formato, tambien podemos crear las visualizaciones.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte1/30_display.PNG)

## Usos y ejercicios

 1. **data.groupBy("edad").pivot("nivel_de_instruccion").agg(round(avg("ingreso_laboral")).cast(IntegerType)).orderBy("edad").show**
Para esta primera consulta lo que se realiza es la obtención de un promedio laboral basado en los diferentes niveles de instrucción y los rangos de edad.
Como se puede observar en la siguiente imagen:  
![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/promLaboral1.PNG)
Se realizó un pivot en cuanto al nivel de instrucción y un promedio del ingreso laboral, ademas se lo ordenó de acuerdo a las edades.
Se analizó lo siguiente:
El ingreso laboral en cuanto a los diferentes niveles de instrucción, el ingreso es mayor al nivel de Post grado a partir de los 25 años en adelante, de esta manera se puede concluir que las personas que cruzaron la primaria hasta la universidad y luego realizaron un post grado tienen un mayor sueldo, una mayor entrada económica en el sector laboral.


2. **mayorEdad.groupBy("edad").pivot("genero").max("ingreso_laboral").orderBy("edad").show**
Para esta consulta se obtuvo el sueldo máximo de las personas mayores de edad en sus diferentes rango tanto para hombres como para mujeres.
Se realizó un pivot en cuanto al género, se obtuvo el numero máximo del ingreso laboral y se ordenó los datos en cuanto a la edad.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/sueldoMax2.PNG)

Se puede observar que entre hombres y mujeres mayores de edad, los hombres tienen un ingreso mayor comparado al de las mujeres, a diferencia de las mujeres entre los 19 y 20 años que tienen un ingreso mayor al del hombre.

3. **data.groupBy("edad", "etnia").pivot("genero").avg("factor_expansion").orderBy("edad").show**
En este caso se obtuvo un promedio del factor de expansión de las personas menores de edad en cuanto a las diferentes etnias
Se realizó un pivot del género (hombre, mujer), promedio del factor de expansión y se ordenaron los datos en cuanto a las edades (menores de edad) y de las etnias.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/promFactExp3.PNG)

Como se puede observar en la imagen, la etnia que mas resalta en los hombres de 15 años es la de Mulato y en las mujeres de 15 años es la de Montubio; estos datos irán cambiando en las diferentes edades tanto como para hombres como para mujeres.

4. **rangoJoven.groupBy("rama_actividad").pivot("edad").count.show(false)**
Para esta consulta se obtuvo el número de personas (desde los 23 años hasta los 30 años) que existen en los diferentes niveles de instrucción.
Se realizó un pivot de la edad, se ordenaron los datos de acuerdo a la variable de rama de actividad y se realizó el conteo.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/ramaActiv4.PNG)

Como se puede observar en la imagen, la actividad que mayor demanda tiene es la de: Agricultura, ganadería caza y silvicultura y pesca.
Esta actividad en estos últimos años se ha popularizado como una actividad para los jóvenes, es por esto que fácilmente se puede evidenciar en los resultados obtenidos.

5. Para evidenciar de manera gráfica la consulta anterior, se realizó lo siguiente:
display(data.select("rama_actividad").groupBy("rama_actividad").count)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/ramaActTabla5.PNG)

Podemos observar que de igual forma la actividad que mas demanda tiene es la de Agricultura, ganadería caza y silvicultura y pesca, en comparación con las actividades financieras y de seguros, la cual genera una demanda mucho más baja.

De igual manera se lo puede observar en la gráfica: 

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/ramaActGrafica5.PNG)


6. **display(data.select("etnia").groupBy("etnia").count.orderBy("etnia"))**
Para esta consulta se obtuvo la cantidad de encuestados basados en las etnias.
Se hizo el conteo y se ordenaron los datos respecto a la etnia

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/conteoEtniasTabla6.jpg)

Se puede observar que la etnia de Mestizos tuvo el mayor numero de encuestados.
El término mestizo suele utilizarse para nombrar al individuo nacido de un hombre blanco y una mujer indígena, o de un hombre indígena y una mujer blanca.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/conteoEtniasGrafica6.jfif)

7. Para la siguiente consulta se realiza un conteo y una demostración de la cantidad de hombres y mujeres que existen en las diferentes etnias
**display(data.groupBy("etnia").pivot("genero").count)**

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/cantGeneroT7.jfif)

Podemos observar que la etnia Indígena es la que sobresale, la que tiene una mayor población tanto de hombres como de mujeres, esto se debe a que la población indígena son pueblos originarios o nativos, son grupos étnicos que son los habitantes originales de una región determinada, en contraste con los grupos que se han asentado.
De igual manera se lo puede analizar en la gráfica:

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/cantGeneroGrafica7.jfif)

8. **data.where($"ingreso_laboral".isNull).groupBy("etnia").pivot("genero").count.orderBy("etnia").show**
En esta consulta se obtuvo la cantidad de nulos expresados en el ingreso laboral, dependiendo del género en las distintas etnias 
Se realizó un pivot en base al género, se realizó el conteo y ordenamiento de las etnias

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/CantNulosIngresos8.jfif)

Se puede observar en la imagen que la etnia de mestizos es la que mas datos nulos tiene en cuanto a su ingreso laboral, donde ademas predomina la mujer como la que menos ingresos tiene, puesto que tiene una mayor cantidad de nulos respecto a los hombres.

9. **data.groupBy("etnia").pivot("genero").min("ingreso_laboral").orderBy("etnia").show**
Mediante un pivot referente al genero, y la función min, se obtuvo el valor mínimo del ingreso laboral de hombres y mujeres de las distintas etnias, ademas se agruparon y ordenaron los datos en cuanto a la etnia.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/minIngreso9.jfif)

Se puede observar que el mínimo es de 0, lo cual indica que hay personas que no tienen un ingreso laboral, por diferentes razones, tanto como no poseer un trabajo o porque son estudiantes.

10. A diferencia de la sentencia anterior, ahora se obtiene el numero maximo de ingreso laboral de hombres y mujeres de las diferentes etnias
**data.groupBy("etnia").pivot("genero").max("ingreso_laboral").orderBy("etnia").show**

De la misma manera se utiliza un pivot referente al género, se obtiene el numero máximo y se ordenan y agrupan los datos en cuanto a las etnias.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/maxIngreso10.jfif)

Se observa que el ingreso máximo lo tienen los mestizos tanto en hombres y en mujeres, ya que es una de las etnias sociales mas numerosas y presentes en nuestro país 

## Join
### Inner Join
Un join es la combinación de 2 o mas DataFrame, para obtener uno solo, todos los joins nos devolverán un nuevo DataFrame. Una de las formas es un Inner Join, usa un DataFrame A y un DataFrame B, nos devuelve la intersección o la variable que tienen en común A y B.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/innerJoin.PNG)

## Usos y ejemplo
Sacando información de Internet sobre las provincias del Ecuador con sus respectivos códigos, así mismo para los cantones. Generamos 2 nuevos csv con la información de código provincial, nombre de provincia. Y código de cantón, nombre de cantón.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/1_dataprovincias.PNG)

Leemos los archivos csv
Hacemos un inner join. Creamos un nuevo DataFrame, donde le decimos a data que haga un join con el DataFrame dataProvincias, donde tome de data la columna provincia y esta sea igual a la columna código de dataProvincias y especificamos cual va a ser el join.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/2_inner1.PNG)

Visualmente con el nuevo DataFrame.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/3_inner2.PNG)

Así mismo para cantones.

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/4_inner3.PNG)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/5_inner4.PNG)

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/6_inner5.PNG)

### Fuentes.
Provincias: http://www.ecuadorlegalonline.com/consultas/registro-civil/codigos-provincia-cedula-identidad/

Cantones: https://www.utmachala.edu.ec/archivos/SNIESE/Codificacion_Provincia-Canton-Parroquia.xlsx

## Spark sql
Spark SQL le permite consultar datos estructurados dentro de los programas Spark, utilizando SQL o una API conocida de DataFrame . Utilizable en Java, Scala, Python y R.

## Ejercicios sql
Primeramente tenemos que crear una tabla o una visualización mas precisamente.

`data3.createOrReplaceTempView("TABLE_DATA")`

Una de las maneras para usar sql en spark, es primeramente poner **%sql** y seguidamente abajo de eso ponemos nuestra consulta.
1. Cantidad de encuestados en las diferentes provincias

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/sql1.PNG)

Lo que estamos obteniedo ahi es la cantidad de encuestados por lsa diferentes provincias del Ecuador.
2. Comparación de mujeres y hombres del ecuador perteneciente a las fuerzas armadas

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/sql2.PNG)

Obtenermos la cantidad de mujeres que pertenecen a la fuerza armada

3. Cuantas personas en esta ciudad se dedican a la rama de R. Artes, entretenimiento y recreación

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/sql3.PNG)

Siendo la ciudad de Loja la cuna de artistas del ecuador, queremos saber cuantas personas en esta ciudad se dedican a la rama de R. Artes, entretenimiento y recreación a lo largo de los años
4. Cual es la demanda de personas de la provincia de El Oro que se dedican a la rama de B. Explotación de minas y canteras

![](https://github.com/drmorales4/proyectoBIM2_PAvanzada2020/blob/master/images/documentacionTecnicaparte2/sql4.PNG)

Personas que se dedican a Explotación de minas y canteras en la provincia de El Oro
