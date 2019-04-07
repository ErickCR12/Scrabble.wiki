## Queue:
Es una cola que almacena a los jugadores antes de iniciar las partidas de Scrabble. Si una partida ya contiene su capacidad máxima de jugadores, la cola los mantiene en espera, con la finalidad de que se puedan añadir a una nueva partida cuando la actual finalice.

## Matriz [malloc()]:
Una matriz que reserva espacio en memoria para la colocación de letterTiles (letras con las que se forman las palabras) en la estructura lógica del servidor. Esta matriz luego es recorrida con la finalidad de validar la formación de palabras.
