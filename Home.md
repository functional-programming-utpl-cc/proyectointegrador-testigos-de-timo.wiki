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
+ Esta librería nos provee  la herramienta “listMap” para el filtrado de los datos.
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
**1. Número de Tweets y ReTweets por día.**
+ Para la primera respuesta se crea un método el cual reciba una tupla triple, y a su vez una variable booleana, denominada en este caso isReTweet; este metodo nos devolverá un valor entero.
```scala
def numTweetsDia (ffData: List[Tuple3[Int,String,String]],isReTweet:Boolean):Int = {
```
+ A continuación, dentro del mismo método se usara la función "flatMap" para eliminar los paréntesis entre las tuplas y así conseguir una sola Lista de los datos recibidos, en los cuales procederemos a distinguirlos mediante el inicio del Tweet en cuestión, si empieza con "RT", sabremos que es ReTweet, si no, sera un Tweet, y finalmente de esa tupla resultante con los Tweets o Retweets se obtendrá la longitud de dicha tupla para realizar el conteo.
```scala
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isReTweet)
    (countersList.flatMap(t2 => List(t2._1)).filterNot(x=>x.startsWith("RT")).length)
  else
    (countersList.flatMap(t2 => List(t2._2)).filter(x=>x.startsWith("RT")).length)
}
```
+ A continuación se envían al método predefinido los valores entregados ya tratados, para poder realizar la respectiva agrupación, y a su vez, la cuenta respectiva. Sin embargo, ya que es por día, utilizamos el "getDayOfMonth" para lograr diferenciar día a día cuantos Tweets si es true o cuantos retweets si es false, se publicaron en cada día del mes.
```scala
val tweetsyRetweetsDia = values.map(tweet => (tweet.time.getDayOfMonth,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1,
  numTweetsDia(kv._2,true),
  numTweetsDia(kv._2, false)
))
```
+ Finalmente, se envian los datos obtenidos que en este caso son 3 datos de tipo entero (days, tweets, retweets) que serán el encabezado en el actual archivo CSV temporal para posteriormente poder importar al script de Vega, y presentarlos a su vez en la respectiva pagina web.
```scala
//Crear csv
val out = java.io.File.createTempFile("1TweetsyRetweetsDia",".csv")
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("days","tweets","retweets"))
tweetsyRetweetsDia.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/1.png)

**2. Número de Tweets y ReTweets por hora.**
+ Para la segunda respuesta, de igual manera, se crea un método el cual reciba una tupla triple, y a su vez una variable booleana, denominada asi mismo isReTweet; este metodo nos devolverá un valor entero.
```scala
def numTweetsHora (ffData: List[Tuple3[Int,String,String]],isReTweet:Boolean):Int = {
```
+ A continuación, dentro del mismo método se usara la función "flatMap" con la misma finalidad del ejemplo 1 para conseguir una sola Lista de los datos recibidos, en los cuales procederemos a distinguirlos mediante el inicio del Tweet en cuestión, si empieza con "RT", sabremos que es ReTweet, si no, sera un Tweet, y finalmente de esa tupla resultante con los Tweets o Retweets se obtendrá la longitud de dicha tupla para realizar el conteo.
```scala
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isReTweet)
    (countersList.flatMap(t2 => List(t2._1)).filterNot(x=>x.startsWith("RT")).length)
  else
    (countersList.flatMap(t2 => List(t2._2)).filter(x=>x.startsWith("RT")).length)
}
```
+ A continuación se envían al método predefinido los valores entregados ya tratados, para poder realizar la respectiva agrupación, y a su vez, la cuenta respectiva. Sin embargo, ya que es por hora, utilizamos el "getHour" para lograr diferenciar en cada hora del día cuantos tweets si es true o cuantos retweets si es false, se publicaron en cada hora especifica.
```scala
val tweetsyRetweetsHora = values.map(tweet => (tweet.time.getHour,tweet.text,tweet.text)).
  groupBy(_._1).
  map(kv=>(kv._1,
    numTweetsHora(kv._2,true),
    numTweetsHora(kv._2, false)
  ))
```
+ A su vez, se crea el respectivo CSV temporal para después la respectiva importación a Vega. 
```scala
//Crear csv
val out = java.io.File.createTempFile("2TweetsyRetweetsHora",".csv")
val writer = out.asCsvWriter[(Int,Int,Int)](rfc.withHeader("hours","tweets","retweets"))
tweetsyRetweetsHora.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/2n.png)

**3. Aplicaciones más utilizadas para publicar Tweets.**
+ Primero reemplazamos el fin de la etiqueta "</a>" que contiene al nombre de la fuente de donde se publicó el tweet.  
```scala
val remplazar = values.map(tweet => tweet.source.replace("</a>",""))
```
+ Se prosigue dividiendo la cadena resultante según ">" ya que es el último carácter de la etiqueta que contiene a dicha fuente, y tomando lo restante de aquel valor y poder exportar en un csv la fuente de publicación de los tweets. Por ultimo se agrupan las cadenas que son iguales mediante un mapeo y un case (key, value) donde "k" escribirá cada vez que se encuentre con, en este caso una cadena de texto difetente y "v" conservará el conteo de cuantas veces se repite k, para luego obtener la longitud de "v"; Luego se transformara en una secuencia que se ordenará de mayor a menor toda la columna en la posición 2 y finalmente filtramos los valores que sean mayores que 10 para así poder realizar una gráfica más limpia y entendible. 
```scala
val appsUtilizadas = ListMap(remplazar.map(x => x.split(">").last)
  .groupBy(identity).map({case(k,v) => (k, v.length)})
  .toSeq.sortWith(_._2 > _._2):_*).filter(_._2 > 10)
```
+ Para finalizar, se crea el archivo csv de la misma manera que en ejemplos anteriores, únicamente cambiando el titulo, encabezado y tipos de valores que recibe.
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/3.png)

**4. Distribución de Hashtags**
+ En la mayoría de distribuciones se requerirá leer directamente del archivo Json, utilizando en este caso el atributo "hashtags" para contar y agruparlos según esta entidad para su posterior conteo. Luego le damos formato de objeto a los valores sacados del json y a continuación convertirlo en array y sacar su longitud, para posteriormente agrupar por los tags idénticos.
```scala
val distribucionHashtags = ListMap(values.map(tweet => ujson.read(tweet.entitiesStr).obj("hashtags").arr.length)
  .groupBy(identity).map({case(k,v) => (k,v.length)})
  .toSeq.sortWith(_._2 > _._2):_*)
```
+ Una vez contados, estos datos se envían a un archivo para que por cada uno de ellos se cree un archivo juntándolo al final para el conteo y presentación final, enviando los valores obtenido que ambos fueron de tipo enteros . 
```scala
//Crear csv
val out = java.io.File.createTempFile("4DistribucionDeHashtags", ".csv")
val writer = out.asCsvWriter[(Int, Int)] (rfc.withHeader("hashtags", "count"))
distribucionHashtags.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/4.png)

**5. Distribución de Menciones.**
+ En esta pregunta se requiere leer directamente del archivo Json, usando en esta ocasión el atributo "user mentions", luego le damos formato de objeto a los valores sacados del Json, convertirlo en array y sacar su longitud, para posteriormente agrupar por los tags idéntico, finalizando con un ordenamiento de mayor a menor.
```scala
val distribucionMentions = ListMap(values.map(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr.length).
  groupBy(identity).map({case(k,v) => (k,v.length)})
  .toSeq.sortWith(_._2 > _._2):_*)
```
+ Para culminar con la quinta pregunta se trabajan los datos creando un archivo CSV, con la cual se puede a su vez trabajar en Vega para su posterior presentación. 
```scala
//Crear csv
val out = java.io.File.createTempFile("5DistribucionDeMenciones", ".csv")
val writer = out.asCsvWriter[(Int, Int)] (rfc.withHeader("mentions", "count"))
distribucionMentions.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/5.png)

**6. Distribución de URLs.**
+ En esta pregunta se requiere como en anteriores ocasiones, leer del archivo Json, usando el atributo "urls", continuando le damos formato de objeto a los valores sacados del Json con el atributo ya mencionado mediante el ".obj" de nuestro código, convertirlo en array mediante ".arr" y sacar su longitud, para poder comenzar agrupando por los tags similares, finalizando con un ordenamiento de mayor a menor.
```scala
val distribucionURLs = ListMap(values.map(tweet => ujson.read(tweet.entitiesStr).obj("urls").arr.length).
  groupBy(identity).map({case(k,v)=> (k,v.length)})
  .toSeq.sortWith(_._2 > _._2):_*)
```
+ Finalizamos, como en anteriores ocasiones, creando el CSV para poder implementar en Vega y mostrarlo con código HTML.
```scala
//Crear csv
val out = java.io.File.createTempFile("6DistribucionDeURLs", ".csv")
val writer = out.asCsvWriter[(Int, Int)] (rfc.withHeader("urls", "count"))
distribucionURLs.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/6.png)

**7. Distribución de media.**
+ En esta pregunta se requiere leer directamente del archivo Json, usando en esta ocasión el atributo "media", luego le damos formato de objeto a los valores sacados del Json, convertirlo en array y sacar su longitud, para posteriormente agrupar por los tags iguales, finalizando con un ordenamiento de mayor a menor.
```scala
val distribucionMedia = ListMap(values.map(tweet => Try(ujson.read(tweet.entitiesStr).obj("media")) match {
  case Success(v)=>"Tweets con multimedias"
  case Failure(e)=>"Tweets sin multimedias"})
  .groupBy(identity).map({case(k,v) => (k , v.length)})
  .toSeq.sortWith(_._2 > _._2):_*)
```
+ A su vez, se crea el respectivo archivo CSV temporal con los datos correspondientes para poder enviar a Vega, y presentarlos a su vez.
```scala
//Crear csv
val out = java.io.File.createTempFile("7DistribucionDeMedia", ".csv")
val writer = out.asCsvWriter[(String, Int)] (rfc.withHeader("media", "count"))
distribucionMedia.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/7.png)

**8. ¿Existe una correlación entre el número de amigos y la cantidad de seguidores?**
+ Esta pregunta sera respondida mediante el coeficiente de correlación de Pearson, para comodidad y usando los conocimientos de este ciclo.
+ Se procede a asignar una variable que colecte los datos oportunos para contestar la pregunta, como serian "userFollowersCount" y "userFriendsCount".
```scala
val list= values.collect( { case tweet => (tweet.userFollowersCount,tweet.userFriendsCount) })
```
+ Declaramos la función denominada calPearson la cual recibe un parámetro del tipo de dato Lista que recibe **(Double,Double) ** 
+ Calculamos la media para ambas variables, hacemos uso de nuestra parámetro recibido tabla donde mapeamos para sumar todos sus elementos tabla. map(a=> a._1).sum y luego dividir por su longitud tabla.length
+ Calculamos la covarianza que es el producto de (a._1 *a._2), sumado y del valor obtenido segmentado por la Longitud de la tabla finalmente disminuido por la diferencia del producto de la media de x e y.
+ También necesitamos calcular la desviación estándar para X y para Y para hacemos uso del map para elevar al cuadrado 
+ Y sumarlos para así dividirlos con el número de elementos, para luego realizar la resta con su media al cuadrado.
+ Finalmente calculamos la correlación de Pearson que no es más que la división entre la covarianza y el producto De las desviaciones estándar de cada variable 
```scala 
def Pearson (tabla: List[(Double, Double)] ): Double ={
```scala
+ Se calcula la media de ambos atributos antes mencionados, sumándolos, transformando a "Double" y dividiendo para la longitud de la tabla.
```scala
  val mediaX= (tabla. map(a => a._1).sum.toDouble/tabla.length)
  val mediaY= (tabla. map(a => a._2).sum.toDouble/tabla.length)
```
+ La covarianza corresponde a una multiplicación, suma de la misma, y una resta de las variables ya conseguidas.
```scala
  val covarianza = ((tabla. map(a => a._1 *a._2).sum )/ tabla.length) -(mediaX *mediaY)
  val desX= Math.sqrt((tabla. map(x => Math.pow(x._1,2)).sum/ tabla.length)- Math.pow(mediaX,2))
  val desY =Math.sqrt((tabla. map(y => Math.pow(y._2,2)).sum/ tabla.length)- Math.pow(mediaY,2))
  covarianza/(desX*desY)
}
val correlacionP = Pearson(list)
```

![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/8.png)

**9. El comportamiento de los usuarios. Por cada usuario se debe presentar: la cantidad de seguidores y de amigos, también el número de Tweets y re-tweets.**

```scala
def processFFCounters(ffData: List[Tuple3[String,Double,Double]],isFollowers:Boolean):Int = {
  val avg = (nums:List[Double])=> nums.sum / nums.length
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isFollowers)
    avg(countersList.flatMap(t2 => List(t2._1))).toInt
  else
    avg(countersList.flatMap(t2 => List(t2._2))).toInt
}
def processFFCounters2(ffData: List[Tuple3[String,String,String]],isReTweet:Boolean):Int = {
  val countersList = ffData.map(t3 => (t3._2,t3._3))
  if(isReTweet)
    (countersList.flatMap(t2 => List(t2._1)).filter(x=>x.startsWith("RT"))).length
  else
    (countersList.flatMap(t2 => List(t2._2)).filterNot(x=>x.startsWith("RT"))).length
}
def completo(ffData: List[Tuple5[String, Double, Double, String, String]],isTrue:Boolean,tweetOrFriends:Boolean):Int = {
  val datos1 = ffData.map(x=>(x._1,x._2,x._3))
  val datos2 = ffData.map(x=>(x._1,x._4,x._5))
  if(tweetOrFriends:Boolean)
    processFFCounters(datos1,isTrue)
  else
    processFFCounters2(datos2,isTrue)
}
val consulta =  values.map(tweet => (tweet.fromUser,tweet.userFollowersCount, tweet.userFriendsCount,tweet.text,tweet.text)).
  groupBy(_._1).map(kv=>(kv._1,
  completo(kv._2,true,true),
  completo(kv._2, false,true),
  completo(kv._2,true,false),
  completo(kv._2, false,false)))
```
+ A su vez, se crea el respectivo archivo CSV temporal con los datos correspondientes para poder enviar a Vega, y presentarlos a su vez.
```scala
//Crear csv
val out = java.io.File.createTempFile("9Comportamiento",".csv")
val writer = out.asCsvWriter[(String,Int,Int,Int,Int)](rfc.withHeader("usuario","followers","friends","tweet","retweets"))
consulta.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/9.png)

**10. Cuántas veces se ha mencionado a un usuario.**
+ Usando ujson.read leemos lo que esta dentro de entitiesStr y sacamos el objeto "user_mentions" que se transformará a un array y eventualmente haciendo un mapeo y sacando el objeto del json "screen_name" que se convierte en una cadena de texto, que es el nombre del usuario en pantalla, se agruparan por los iguales con un case(key, value) para así obtener el conteo de cuantas veces a se ha mencionado a ese usuario. 
```scala
val mentions = values.flatMap(tweet => ujson.read(tweet.entitiesStr).obj("user_mentions").arr)
  .map(ht => ht.obj("screen_name").str).groupBy(identity).map({case(k,v) => (k,v.length)})
```
+ A su vez, se crea el respectivo archivo CSV temporal con los datos correspondientes para poder enviar a Vega, y presentarlos a su vez.
```scala
//Crear csv
val out = java.io.File.createTempFile("10UsuariosMencionados",".csv")
val writer = out.asCsvWriter[(String,Int)](rfc.withHeader("user","mentions"))
mentions.foreach(writer.write(_))
writer.close()
```
![](https://github.com/functional-programming-utpl-cc/proyectointegrador-testigos-de-timo/blob/master/Imagenes/10.png)

## Vega-Lite
  + Scripts de importación de vega-lite
```HTML
    <script src="https://cdn.jsdelivr.net/npm/vega@5.9.0"></script>
    <script src="https://cdn.jsdelivr.net/npm/vega-lite@4.0.2"></script>
    <script src="https://cdn.jsdelivr.net/npm/vega-embed@6.2.1"></script>
```
+ Gráfica de Tweets por dia
```HTML
<div id="graficaTweetsPorDia"></div> 		// Se crea un espacio en el HTML con un id con el nombre de la gráfica
<script>					// Se abre el script que contendrá
    const RetweetsPorDia = {		        // Como  una constante nombramos a la tabla
        $schema: 'https://vega.github.io/schema/vega-lite/v4.json',		
        data: {"url": "FuentesCSV/1TweetsyRetweetsDia.csv"},    // Dirección de donde se importó el archivo csv
        "width": 400,						// Ancho de la gráfica
        "height": 300,						// Alto de la gráfica
        mark: 'bar',						// Marca que define la figura gráfica
        encoding: {
            x: {					        // Configuración del eje de las x	
                field: 'days',					/* El campo o columna de donde se extrae la información 
                                                                   del csv para el eje de las x*/
                type: 'quantitative',				// Tipo que que contendrá ese eje
                title: 'Días',					// Titulo que contendrá este eje
                "scale": {"domain": [1, 29]}
            },
            y: {						// Configuración del eje de las y	
                field: 'retweets',                              /* El campo o columna de donde se extrae la información del 
                                                                  csv para el eje de las y*/
                type: 'quantitative',			        // Tipo que que contendrá ese eje
                title: 'Retweets por Día'		        // Titulo que contendrá este eje
            }
        }
    };
    vegaEmbed('#graficaRetweetsPorDia', RetweetsPorDia);      /* Primero se coloca el id del div que reservamos 
                                                              anteriormente, y el nombre de la constante de la tabla*/									
```
