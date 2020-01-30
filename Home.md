# Proyecto Integrador
## Integrantes: Joan Briceño; Alex Aguirre
### Documentación
Este proyecto insta a aplicar todos los conocimientos de tercer ciclo de la carrera en Ciencias de la Computación, así, en resumen, se deberá, a partir de un dataset, este deberá ser manejado mediante programación funcional para llegar a obtener los resultados propuestos:
+ Número de Tweets y ReTweets por día.
+ Número de Tweets y ReTweets por hora.
+ Aplicaciones más utilizadas para publicar Tweets.
+ Distribución de Hashtags.
+ Distribución de menciones.
+ Distribución de URLs
+ Distribución de media.
+ ¿Existe una correlación entre el número de amigos y la cantidad de seguidores?
+ El comportamiento de los usuarios. Por cada usuario se debe presentar: la cantidad
de seguidores y de amigos, también el número de Tweets y re-tweets.
+ Cuántas veces se ha mencionado a un usuario.
### Herramientas
Para el desarrollo del proyecto se utilizará el entorno [IntelliJ](https://www.jetbrains.com/es-es/idea/) utilizando el lenguaje de programación Scala.

Para el tratamiento de los datos en el csv usaremos la librería [Kantan](https://nrinaudo.github.io/kantan.csv/) que nos permitirá, importar y exportar archivos csv.

Para poder trabajar con la librería de kantan, realizamos el "linkeo" correspondiente de Kantan que se encuentran en la página de github [Kantan](https://nrinaudo.github.io/kantan.csv/), y pegarlos en el archivo con la extensión “.sbt” del proyecto en el entorno IntelliJ; esto nos ayudara a poder trabajar archivos csv en nuestro entorno, así como crear o leer este tipo de archivos. Luego de tener referenciada nuestra librería en la extensión sbt, importamos a nuestro proyecto principal con las siguientes sentencias:
```scala
kantan.csv.ops._  
kantan.csv.ops._ 
kantan.csv.generic._
kantan.csv.java8.localDateDecoder. 
```
Además, para realizar otros procesos requeridos para este proyecto, usaremos varias librerías extra, las cuales son: 
```scala
java.io.File
```
Esta librería nos sirve para la lectura y escritura de los archivos csv.
```scala
java.time.localDateTime
```
Esta librería nos sirve para facilitar el trabajo de las fechas en los archivos csv.
```scala
java.time.format.DateTimeFormatter
```
Esta librería nos ayudará a definir un formato de tipo localDateTime.
```scala
scala.util.{Try,Success, Failure}
```
El cuál nos permitirá realizar el manejo de excepciones gracias al operador Try
```scala
scala.collection.immutable.ListMap 
```
Esta libreria nos provee  la herramienta “listMap” para el filtrado de los datos.