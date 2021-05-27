# Modelo Json
O modelo de Json suporta vários tipos de dados (Objetos, Maps, Collections, tipos primitivos, ...).

Para instanciar um modelo, utilizar o comando ```Json(obj: Any?)```.

Também é possível instanciar tipos de objetos Json:
| Nome do objeto    | Descrição                   | Instanciação                                 |
| :---              | :---                        | :---                                         |
| ```JsonString```  | Objeto Json do tipo String  | ```JsonString(value: String)```              |
| ```JsonNumber```  | Objeto Json do tipo Number  | ```JsonNumber(value: Number)```              |
| ```JsonBoolean``` | Objeto Json do tipo Boolean | ```JsonBoolean(value: Boolean)```            |
| ```JsonArray```   | Objeto Json do tipo List    | ```JsonArray().add(e: Any?)```               |
| ```JsonObject```  | Objeto Json do tipo Object  | ```JsonObject().add(e: Any)```               |
| ```JsonNull```    | Objeto Json do tipo Null    | ```JsonNull()```                             |
| ```JsonMap```     | Objeto Json do tipo Map     | ```JsonMap(key: String, value: JsonValue)``` |


## Visitor
O visitor permite extender funcionalidades aplicadas ao modelo Json.
Atualmente existem duas funcionalidades para o visitor:
### Serialize
O serialize permite transformar o modelo Json em texto.
Este visitor pode ser usado da seguinte forma:
```Kotlin
val jName = Json("Peter Parker") // Instanciar o modelo Json
val visitor = Serialize() // Instanciar o visitor Serialize
jName.json.accept(visitor) // Serializar o modelo Json para texto
```
### Search
o Search permite procurar por um determinado texto no modelo Json.
Este visitor pode ser usado da seguinte forma
```Kotlin
val jName = Json("Peter Parker") // Instanciar o modelo Json
val visitor = Search("Parker") // Instanciar o visitor Search
jName.json.accept(visitor) // Porcurar no modelo Json o texto definido no visitor
```
### Criar outras funcionalidades
Para extender outras funcionalidade do visitor, criar uma classe que extenda a interface ```Visitor```.
Depois é preciso reescrever os métodos:
```Kotlin
interface Visitor {
    fun visit(j: JsonObject)
    fun visit(j: JsonMap)
    fun visit(j: JsonArray)
    fun visit(j: JsonValue)
}

class MyVisitor : Visitor {
    override fun visit(j: JsonObject)
    override fun visit(j: JsonMap)
    override fun visit(j: JsonArray)
    override fun visit(j: JsonValue)
}
```

