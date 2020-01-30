# Documentación
Para el desarrollo del proyecto se utilizará el entorno [IntelliJ](https://www.jetbrains.com/es-es/idea/) utilizando el lenguaje de programación Scala.
Para el tratameinto de los datos en el csv usaremos la libreria [Kantan](https://nrinaudo.github.io/kantan.csv/) que nos permitira, importar y exportar archivos csv.

Para ya empezar a trabajar con esta librería, realizamos los importes convenientes de Kantan que se encuentran en la página https://nrinaudo.github.io/kantan.csv/ , y ubicarlos en el archivo con la extensión “.sbt” del proyecto; la cual nos permitirá el análisis y **realización** de nuestro csv. Junto a estas importaciones, en nuestra pestaña del proyecto también debemos hacer las importaciones de Kantan para poder trabajar con él, las cuales son:
```scala
kantan.csv.ops._  
kantan.csv.ops._ 
kantan.csv.generic._
kantan.csv.java8.localDateDecoder. 
```
Además, para realizar todos los procesos requeridos en este proyecto, haremos uso de varias librerías extra, las cuales serán: 
```scala
scala.util.{Try,Success, Failure}, 
```
El cuál nos permitirá realizar el manejo de excepciones gracias al operador Try
```scala
java.io.File
```
El cuál nos permitirá la lectura de archivos externos
```scala
java.time.localDateTime
```
El cuál nos permitirá trabajar con un tipo de dato especial para las fechas, siendo muy conveniente para nuestro proyecto
```scala
java.time.format.DateTimeFormatter
```
El cuál permitirá definir un formato de tipo localDateTime.