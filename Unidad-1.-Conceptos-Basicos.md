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
La conversion de datos o prmocion entre tipos de datos es directa solo en caso de asignacion de un dato mas pequeño a uno mas grande. Cuando se requiera hacer la asignacion de uno grande a peque@o se debera aplicar un cating explicito. Como en el sigiente ejemplo.


