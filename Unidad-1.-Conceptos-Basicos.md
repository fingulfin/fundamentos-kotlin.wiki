# Unidad 1. Conceptos Basicos
## Expresiones, variables y constantes.

Una constante se designa con la palabra reservada  **val**, como lo ilustra el siguiente ejemplo

``
  
    //Declaracion de una variable de tipo entera y de tipo String
    val numero:Int
    val nombre:String
    //Puede incializarse inmediatamente o despues de la declaracion
    numero=5
    nombre="Juan Carlos"
``

Las constantes no puden ser reasignadas, el siguiente ejemplo marca error
```
val nombre:String
    //Puede incializarse inmediatamente o despues de la declaracion
    numero=5
    nombre="Juan Carlos"
    //El siguiente muestra error, una costante no puede ser resignadas.
    //nombre="gera"
```
Las variables se definen con al palabra **var**, y estas pueden reasignarse, tal como se muestra a continuacion.

```
 
    //Variables
    var edad:Int=5
    edad=24

```

**  Ejercicio

Desarrolla un programa oara que puedas convertir 28 grados centrigados a Farenheit y otra para convetir 68 Farenheit a centigrados.

##  Conversion de datos
La conversion de datos o prmocion entre tipos de datos es NO ES directa en ningun caso. Para hacer conersion en reasignaciones se debe aplicar un cating explicito. Como en el sigiente ejemplo.
```

        var uno:Int=6
        var dos:Double=6.0
        var tres=uno*dos //al hacer operaciones se convierte el resultado al maximo tipo
  //dos=uno    --este marca error
 //   uno=dos  --este tambien marca error    
        //Para ambas aignaciones se requiere un castin directo
        dos=uno.toDouble()
        uno=dos.toInt()
```
## Inferencia de tipos

En los ejemplos anteriores vimos que para declarar y asignar usamos la sintaxis
```
 val valor:Int=5
```
Sin embargo, podemos obviar la sinataxis **:Int** si asignamos como sigue
```
//Inferencia de tipo a entero al hacer la asignacion
  val valor2=5
```
Al hacer la asignacion omitimos la declaracion y se infiera el tipo al hacer la aignacion al tipo de dat, en este caso al asignar al entero **5**.

** Ejercicios
1. Crear una variable llamada edad1 y asigname el valor de 42, crea una variable edad2 y asignale el valor de 21
2. Crea una constante llamada prom1 y asignala a la operacion (edad1+edad2)/2
3. Imprime el resultado, por que es incorrecto el rsultado?.
4. Modifica la operacion para que el resultado sea correcto.

## La clase String

Al igual que en Java la clase **String** es una de las mas utilizadas, pero tiene aqui en **Kotlin** algunas diferencias.
U String se delcra de la siuiente manera y puede conatenerse con otros Strings. Tambien peude construirse un String mediante los Strings template, que tambien se ilstra en el siguiente ejemplo.

```
 println("adenas de caracteres")
     var cadena1:String="Hola mundo"
     var cadena2="Juan "+cadena1
     var cadena3=" hola cmo estas $cadena2"

     println(cadena3)
```

Tambien permite el template con variables numericas e incluso realizar operaciones matematicas mientras esten encerrdas entre **{ }**, como se muestra en el siguiente ejemplo.
```
 val opercion1=" Vamos a ver el rsultao de ${4*5}"
     println(opercion1)
```

Tambien podemos crear Strings de multiples lineas como en el siguiente ejemplo.

```
 val multilinea=""""
     |primera
     |seguna linea
     | tercer
     """.trimMargin()
     print(multilinea)
```
## Pairs y Triples
Un **par** en kotlin es el equivalente al concepto de coordenanda en 2D y un **triple** es el equivalente a una coordenanda en 3D. A continuacion se muestra un ejemplo de estas dos clases.
```
  println("Pares y triples")
    val par:Pair<Int,Int> = Pair(2,5)
    println(par)
    var coord=Triple(4,2,8)
    //Accedemos a los valoes  de la siguiente manera
    println(" Primera coord ${coord.first} , Seguna: ${coord.second} ultimo: ${coord.third}")
```
## Tipo Any, Unit y Nothing

**Any** SE cupa ara asignar vatiable de cualqueir clas cuando no tenemos certeza del tipo de vaiable que vamos a usar. Por su parte el tipo de dato **Unit** es un objeto que representa el tipo de retorno **void**. Si una funcion no tiene el tipo de retorno especifiado pro defecto es **Unit**.  Lo anterior se ilustra en los siguientes ejemplos.

```
 var algo1:Any=6
    var algo2:Any="Hola mundo"
    
    
}

fun saludar():Unit{
    println("Hola mundo")
}
```