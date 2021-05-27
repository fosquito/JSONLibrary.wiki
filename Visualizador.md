# Visualizador de Json
O visualizador de Json permite visualizar os elementes em forma de escada, como se fossem vários ficheiros e subdiretórios.
Para o visualizador foi utilizado uma biblioteca open source ```SWT```.

Como instanciar o visualizador:
```Kotlin
val json = Json(obj: Object)
Injector.create(Window::class).open(json)
```
## Ficheiro de configuração
O ficheiro ```di.properties``` é usado para definir quais os plugins que serão usados.
Para isso, é necessário colocar o nome do plugin depois do ```=```.
É possível fazer a configuração de um layout e de várias ações. As várias ações devem estar separadas por ```,```.

Exemplo do ficheiro de configuração:
```properties
setup=FillHorizontal
actions=Edit,Save
```

## Costumização do layout
É possível personalizar o layout.
Para isso, criar uma classe que implementa a interface ```FrameSetup```.
O nome da classe deve ser escrito no ficheiro ```di.properties```.

Exemplo:
```Kotlin
interface FrameSetup {
    var text: String
    var gridLayout: Layout
}

class FillHorizontal : FrameSetup{
    override var text = "Json Tree Skeleton"
    override var gridLayout: Layout = FillLayout(SWT.HORIZONTAL)
}
```

## Adicionar ações
Para adicionar ações, criar uma class que implementa a interface Action.
O nome da classe deve ser escrito no ficheiro ```di.properties```.


Exemplo:
```Kotlin
interface Action {
    val name: String
    fun execute(window: Window)
}

class Save : Action {
    override val name: String
        get() = "Save"

    override fun execute(window: Window) {
        println(window.setup.text)
    }
}
```