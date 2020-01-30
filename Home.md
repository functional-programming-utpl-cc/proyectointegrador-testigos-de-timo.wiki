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
import kantan.csv.ops._  
import kantan.csv.ops._ 
import kantan.csv.generic._
import kantan.csv.java8.localDateDecoder. 
```
Además, para realizar otros procesos requeridos para este proyecto, usaremos varias librerías extra, las cuales son: 
```scala
import java.io.File
```
+ Esta librería nos sirve para la lectura y escritura de los archivos csv.
```scala
import java.time.localDateTime
```
+ Esta librería nos sirve para facilitar el trabajo de las fechas en los archivos csv.
```scala
import java.time.format.DateTimeFormatter
```
+ Esta librería nos ayudará a definir un formato de tipo localDateTime.
```scala
import scala.util.{Try,Success, Failure}
```
+ Esta librería nos permitirá realizar el manejo de excepciones gracias al operador Try
```scala
import scala.collection.immutable.ListMap 
```
+ Esta libreria nos provee  la herramienta “listMap” para el filtrado de los datos.
### Tratamiento del dataset
Después de realizar las importaciones de las librerías procedemos a crear una estructura con el dataset correspondiente del grupo:
```scala
val path2DataFile = "D:/TIMO/Desktop/UTPL/ods_1_2.csv"
```
+ Se guarda la dirección del archivo local en el valor “path2DataFile” como una cadena de texto.
```scala
val formatDateTime = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss")
```
+ Definimos un valor "formatDateTime", que conservará un formato de dato de tipo fecha/hora.
```scala
case class Tweet(
                  idStr: String,
                  fromUser: String,
                  text: String,
                  createdAt: String,
                  time: LocalDateTime,
                  geoCoordinates: String,
                  userLang: String,
                  inReply2UserId: String,
                  inReply2ScreenName: String,
                  fromUserId: String,
                  inReply2StatusId: String,
                  source: String,
                  profileImageURL: String,
                  userFollowersCount: Double,
                  userFriendsCount: Double,
                  userLocation: String,
                  statusURL: String,
                  entitiesStr: String
                )
```
+ Creamos nuestro case clase Tweet, el cual cada atributo será una de las columnas del dataset, y los valores serán los datos dentro de este. Se definen a la mayoría como tipo de dato String, a excepción de “time” que será del tipo localDateTime, y además “userFollowersCount” y “userFriendsCount” serán de tipo Double.
```scala
implicit val decoder : CellDecoder[LocalDateTime] = localDateTimeDecoder(formatDateTime)
```
+ Ahora codificaremos el formato que definimos en “formatDateTime” en el tipo de dato “LocalDateTime”.
```scala
val dataSource = new File(path2DataFile).readCsv[List, Tweet](rfc.withHeader)
```
+ Leemos el archivo, en el que se nos generará una estructura con objetos de tipo Tweet como lo definimos anteriormente.
```scala
val values = dataSource.collect({ case Right(tweet) => tweet }).toList
```
+ Finalmente creamos un valor que colectará todos los datos de la estructura anterior, los cuales los obtendremos aplicando un “map” a la estructura creada en la anterior línea, aplicándole un case para extraer solamente los datos de tipo Right (que no presenten algún error).
### Solución
