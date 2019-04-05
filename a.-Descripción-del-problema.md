Scrabble es un proyecto desarrollado por estudiantes del curso de _Algoritmos y Estructuras de Datos II del Instituto Tecnológico de Costa Rica_, perteneciente a la carrera de _Ingeniería en Computadores_. 

Scrabble es un **juego de mesa** en el cual cada jugador intenta ganar más puntos mediante la
**construcción de palabras** sobre un tablero de 15x15 casillas. Las palabras pueden formarse horizontal
o verticalmente y se pueden cruzar siempre y cuando aparezcan en el diccionario estándar.

El juego se realiza entre 2, 3 o 4 jugadores, sobre un tablero de 15x15
casillas, en las que **cada jugador coloca sus fichas**. Cada jugador recibe un número específico de
fichas (o letras) extraídas aleatoriamente. Las letras se encuentran **numeradas con su respectivo valor**,
obteniéndose por cada palabra formada una puntuación que depende tanto del valor de las letras
empleadas como de la posición de dichas letras dentro del tablero.

En total hay **100 fichas, 98 marcadas con letras y dos en blanco** (sin puntos, actúan como comodines
usándose para reemplazar letras). Según su frecuencia de aparición, las letras tienen más o menos
puntos, siempre las de mayor frecuencia valen menos.

La cantidad de fichas por letra y puntaje es: 

    ● 0 puntos: **Fichas en blanco** x2
    ● 1 punto: ****A**** x12, **E**x12, **O**x9, **I**x6, **S**x6, **N**x5, **R**x5, **U**x5, **L**x4, **T**x4. 
    ● Insertion sort por velocidad (aleatoriamente de menor a mayor o viceversa). 
    ● Quick Sort por edad (aleatoriamente de menor a mayor o viceversa). 
    ● Arbol binario por familias. Visualmente se debe ver la alineación de los dragones como un 
      árbol. Si el padre de uno o más dragones mueren, se les busca un reemplazo.  
    ● Árbol AVL por edades.