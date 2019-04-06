# Algoritmos Desarrollados

> "Scrabble es un juego multiplayer y cliente-servidor. El servidor lleva el control de la puntuación de los jugadores y del estado actual del tablero. El servidor tiene un diccionario de palabras (un archivo con todas las posibles palabras) para validar que las palabras propuestas por los jugadores sean correctas.."<br> **Especificación Proyecto 1 - Scrabble (CE 2103)**

Para llevar a cabo este requerimiento, fue necesario desarrollar un algoritmo que detectara todas las posibles palabras que se forman con la entrada del usuario. En la _figura 1_ se observa un **resumen** (infografía) del algoritmo _Word Finder_.

![](https://github.com/estalvgs1999/Programacion-101-python/blob/master/Documents/Esteban/TEC/IDC/PROGRAMACION%20101/TALLER/TAREAS/TAREA%231/FIND%20SHAPES%20ALGORITHM.png)
**Figura 1.** Algoritmo de detección de palabras "Word Finder"

***

## Word Finder

El algoritmo está enfocado como una solución para encontrar todas las posibles _palabras_ que los jugadores desean formar, esto es así por la manera en que creamos el tablero de juego, a continuación una descripción de los pasos del algoritmo que llamamos _**Word Finder**_.

### 1. **El Tablero**
Para modelar el tablero de juego se creó una clase ```Board``` , la cual es una LetterTile** (Una matriz 15x 15 de punteros a instancias de la clase ```LetterTile```) creada por una reserva de memoria con ```malloc()``` , donde cada **LetterTile** correspode a una posición en FILA, COLUMNA,y tiene una **letra**, **puntaje asociado** y **stock** (_cantidad de fichas disponibles_).

```C++
   // Así se reserva la memoria para el board y la matriz de pesos

    // Memory allocation
    gameBoard = (LetterTile* (*)[15]) malloc(sizeof((*gameBoard))*15);
    scoreBoard = (int (*)[15]) malloc(sizeof(*scoreBoard)*15);
```
El **board** (Tablero) permite acceder a sus elementos para realizar operaciones con sus elementos. 
**Inicialmente...** el Board _tiene fichas vacías_ , es decir, no tienen una ```LetterTile``` asignada. El Board permite _insertar_ las fichas, creando un puntero a la ficha que contiene la letra requerida. Esta facilidad de acceder a las fichas funciona como la base del algoritmo.

> Ejemplo: Si deseo agregar una LetterTile **<<A>>**  en el tablero en la posición (1,1).

```C++
    // Añadir una ficha al tablero
    LetterTile *tile = new LetterTile("a",1,1);
    b->addLetterTile(2,3,tile);

    // Comparar que la ficha se añade
    ASSERT_STREQ("a",(b->getLetterTile(2,3))->getLetter().c_str());
```

***

### 2. **Las Rutas**
Cada vez que se cree una línea, es decir se conecten dos puntos, se van a buscar todas las rutas que llevan a unir esos puntos. Para hacer esto será necesario realizar una búsqueda en los **amigos** del punto de inicio, hasta encontrar una **ruta** que termine en el punto final. Esta búsqueda de rutas se hace mediante una función recursiva.

```java
   /*
    * ruta --> Lista
    * actual --> Dot
    * final --> Dot
    */
   public void findShapes(ruta,actual,final){
        if(actual.equals(final)){
             // EJECUTE VERIFICACIÓN DE FIGURAS(PASO 3)
        } else {
           //  Revisa todos los amigos del punto
           for(int i = 0; i < actual.getFriends().size(); i++){
               //Obtiene el amigo
               Dot next = actual.getFriends().get(i);
               // Verifica que el amigo no exista en la ruta 
               if(ruta.get(next) == null){
                   ruta.add(actual);
                   // Sección recursiva
                   findShapes(ruta,next,final);
                   ruta.remove(actual);
               }
           }
        }
   }
```
El algoritmo recibe una **lista** y dos instancias de **punto**. Primero realiza una comparación en la que pregunta si el punto inicial es igual al final, si no lo es, comenzará a buscar en los amigos del **primer punto**, tomará el primer amigo y añade el primero a la ruta. Ahora vuelve a la función pero ahora el**nodo actual** es el amigo, pregunta si es igual al final, si no lo es vuelve a tomar a su primer amigo y se añade el actual a la ruta; repetirá el proceso hasta que el actual sea igual al último(Encontró una ruta) o hasta que termine de recorrer las lista de amigos (No existen rutas entre ambos puntos). 
Cada vez que se encuentre una ruta, se creará una figura temporal que debe ser **validada** . Si es aceptada se añade a la lista de figuras, y si no lo es regresa a buscar otra ruta.

***
### 3. **Las Figuras**
Cuando ya existe una ruta que conecta ambos puntos, se crea una nueva **Figura**. La figura recibe como parámetros una lista de puntos(ruta) y el jugador al que pertenece la figura.
```java
   // ¿Cómo crear una figura?
   Figura f = new Figura(ruta, jugador);
```
Ahora el algoritmo compara la figura creada con el resto de figuras almacenadas en la **lista de figuras**. Lo hace mediante el método _crash_, en el que utilizando la biblioteca **_java.awt.polygon_** que posee un método en el que se le pasan dos figuras y determina si ambos se intersecan (sus áreas). Por tanto si se intersecan la figura se descarta, por el contrario si no lo hace, **la figura se agrega** como una nueva a la lista de figuras.
```java
		boolean shapeCross = false;

		for(int i = 0; i < shapes.size(); i++) {
			GameShape tmp = shapes.get(i);
			if(tmpShape.cross(tmp)) {
				shapeCross = true;
				break;
			}
		}
		if(!shapeCross) {
			shapes.add(tmpShape);
		}
```
***
> Gracias a este algoritmo, el juego soporta cualquier tipo de polígono, desde triángulos a heptágonos y más.Cada lado de la figura aumenta al jugador el puntaje en 2. (puntaje de la Figura = n.vértices * 2). 