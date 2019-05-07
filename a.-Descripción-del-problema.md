<img align="center">
<img src="https://res.cloudinary.com/dfionqbqe/image/upload/v1554438231/Scrabble%20title.png" width="300"/>
</img>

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

    ● 0 puntos: Fichas en blanco x2
    ● 1 punto: Ax12, Ex12, Ox9, Ix6, Sx6, Nx5, Rx5, Ux5, Lx4, Tx4. 
    ● 2 puntos: Dx5, Gx2.
    ● 3 puntos: Cx4,Bx2,Mx2,Px2.
    ● 4 puntos: Hx2, Fx1, Vx1, Yx1.
    ● 5 puntos: CHx1, Qx1.
    ● 8 puntos: Jx1,LLx1,Ñx1,RRx1, Xx1.
    ● 10 puntos: Zx1.

Scrabble es un juego multiplayer y cliente-servidor. El **servidor lleva el control de la puntuación de
los jugadores y del estado actual del tablero**. El servidor tiene un **diccionario de palabras** (un
archivo con todas las posibles palabras) para validar que las palabras propuestas por los
jugadores sean correctas.

    