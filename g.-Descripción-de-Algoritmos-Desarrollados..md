# Algoritmos Desarrollados

> "Cuando se presiona el botón, el servidor valida la palabra propuesta contra un diccionario de palabras válidas. Si la palabra es válida, se le conceden los puntos al jugador. Si la palabra no es correcta, el servidor se lo indica al jugador y le da dos opciones: intentar otra vez o consultar al experto. Si se consulta al experto, el servidor envía un SMS al experto para que valide la palabra. El experto puede responder al SMS aceptando o rechazando la palabra. SI es aceptada, la palabra se agrega al diccionario y se le da el puntaje al jugador."<br> **Especificación Proyecto 1 - Scrabble (CE 2103)**

Para llevar a cabo este requerimiento, fue necesario desarrollar un algoritmo que detectara todas las posibles palabras que se forman con la entrada del usuario. En la _figura 1_ se observa un **resumen** (infografía) del algoritmo _Word Finder_.
<p align="center">
<img width= "620" height="312" src="https://github.com/ErickCR12/Scrabble/blob/master/ClientProject/images/Wiki_resources/Captura%20de%20pantalla%20de%202019-04-08%2002-40-06.png?raw=true">
</p>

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
<p align="center">
<img width= "620" height="312" src="https://github.com/ErickCR12/Scrabble/blob/master/ClientProject/images/Wiki_resources/Captura%20de%20pantalla%20de%202019-04-08%2002-40-49.png">
</p>
> Ejemplo: Si deseo agregar una LetterTile **<< A >>**  en el tablero en la posición (2,3).

```C++
    // Añadir una ficha al tablero
    LetterTile *tile = new LetterTile("a",1,1);
    b->addLetterTile(2,3,tile);

    // Comparar que la ficha se añade
    ASSERT_STREQ("a",(b->getLetterTile(2,3))->getLetter().c_str());
```

***

### 2. **Manejo del mensaje**
> json: {"id":2,"word":"YOUR_WORD","firstRow":row,"firstCol":col,"is_Vertical":true/false}<br>

Cada vez que se el jugador ingrese una _"palabra", es decir coloque fichas en el tablero, se envía un mensaje por JSON al servidor para valide la palabra. Para hacer esto el servidor tiene un deserealizador que lo interpreta y comienza la el **proceso de validación** de la palabra intentada por el usuario.

```C++
   bool Game::recieveMessage(string json) {

    // Deserializar el mensaje
    PlayerMessage *pJSON = new PlayerMessage();
    pJSON->deserealize(json.c_str());
    pJSON = pJSON->deserealize(json.c_str());

    switch(pJSON->getID()){
        case 1:
            //confirmacion
            break;
        case 2:
            // Mensaje de enviar la palabra
            cout<<">> ID:2 --> AÑADIR PALABRA"<<endl;
            addWord(pJSON->getWord(), pJSON->getFirstRow(), pJSON->getFirstCol(), pJSON->getIsVertical());
            break;
        case 3:
            // PASS/PLAY AGAIN
            break;
        case 4:
            //CONSULTAR AL EXPERTO
            break;
        default:
           //ID NO IDENTIFICADO
            break;
    }

    return true;
}
```
**Tabla 1. Descripción de los mensajes enviados por PlayerMessage** </br>

***

| JSON ID  | Descripción |
| ------------- | ------------- |
| 1  | CONFIRM  |
| 2  | SEND WORD  |
| 3  | PASS/PLAY AGAIN  |
| 4  | EXPERT REQUEST  |

**Tabla 2. Descripción de los mensajes enviados por ServerMessage**</br>

***

| JSON ID  | Descripción |
| ------------- | ------------- |
| 1  | INIT_MSG  |
| 2  | SEND TILES  |
| 3  | APROVED WORD  |
| 4  | UPDATE  |
| 5  | WINNER  |

***
### 3. Validar la palabra
El algoritmo recibe una **palabra** ,la **posición inicial** de la palabra y un flag que indica si la palabra es **vertical**. 
<p align="center">
<img width= "420" height="312" src="https://github.com/ErickCR12/Scrabble/blob/master/ClientProject/images/Wiki_resources/Captura%20de%20pantalla%20de%202019-04-08%2002-41-57.png">
</p>

Primero realiza una validación de la palabra insertada _tal cual_ , si la palabra está en el diccionario pasa a **addWord**, sino comenzará a buscar en el tablero si lo ingresado por el usuario crea una **palabra compuesta** con alguna palabra que ya está en el Board.
```C++
   bool Game::validateWord(string word, int row, int col, bool isVertical) {
    if (gameDictionary->searchInDictionary(word)) {

        addWord(word, row, col, isVertical); //Añadir la palabra
        nextTurn(); // Setea el sgte turno
        gameBoard->printGameBoard();

    } 
   }
```
Para ello realizará un recorrido vertical y uno horizontal en la fila y columna donde se colocó la palabra. Este recorrido se hace de derecha- izquierda y viceversa, concatenando palabras y añadiéndolas a un vector. Esto lo realizará hasta que llegue a una ficha "vacía". Realizará lo mismo en los sentidos permitidos. **(R;L;U;D)**  
Cuando termine todos los ciclos, volverá a **validar** las palabras encontradas, si alguna coincide acepta la **palabra**. 
```C++
      else {

        addWord(word, row, col, isVertical); // Añadir la palabra

        // Iteracion vertical
        string vert_word = verticalIterator(word, row, col, isVertical);

        if (gameDictionary->searchInDictionary(vert_word)) {
            gameBoard->printGameBoard();
            return true;
        }

        // Iteracion Horizontal
        string hor_word = horizontalIterator(word, row, col, isVertical);

        if (gameDictionary->searchInDictionary(hor_word)) {
            gameBoard->printGameBoard();
            return true;
        } else {
            resetBoard(word.length(), row, col, isVertical);
            cout<<"Palabra no encontrada"<<endl;
            gameBoard->printGameBoard();
        }
    }
```
Si ninguna palabra es aceptada se envía al jugador un mensaje indicando que la palabra fue rechazada.

***
### 4. **AddWord**
Se encarga de insertar la palabra en el tablero. Luego,si la palabra es aceptada, envía el mensaje de confirmación al cliente de que su palabra fue aceptada. Seguidamente notifica a todos los jugadores del cambio.
```C++
   // addWord
   this->gameBoard: BoardTest;
   sendSingleMessage(json,clients[getCurrentTurn()]);
   sendMessageToAll(json_update);
   nextTurn();
```
Caso contrario ejecuta el algoritmo **Word Finder**.

***
### 5. ¿Y si no existe la palabra?
Como se mencionó anteriormente si la palabra no es aceptada, se envía al jugador una notificación indicando que la palabra no fue aceptada. El servidor esperará una respuesta que puede ser:
* **Pasar el turno:** El jugador pasa su turno. El servidor envía un mensaje a los demás que se ha cambiado de turno. 
* **Jugar de nuevo:** El jugador realiza una nueva jugada.(El ciclo vuelve a iniciar)
* **Consultar al experto:** Se envía una solicitud al experto para validar la palabra, si la valida la palabra se añade al diccionario y se ejecuta **addWord**.
***
> Gracias a este algoritmo, el juego puede validar las palabras, sean "únicas" o "compuestas". 