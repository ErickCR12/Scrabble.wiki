### Problemas encontrados

* El envío **directo** de mensajes mediante C++ y sus APIS asociados. Ningún recurso propio del lenguaje nos permitió enviar un SMS, y dado que no lo conseguimos, contemplamos opciones como: 
(a)Hardware GSM 
(b)Android Studio App 
(c) La opción final fue diseñar un "API" en otro lenguaje que nos permitiera enviar SMS y conectarnos a ella desde el código de C++.

* Problemas de **QtCreator** : Por alguna razón que no conseguimos solucionar, el error ocurrió cuando @OscarAraya18 o @estalvgs1999 intentarón abrir y correr el proyecto en sus computadores, daba muchos errores de compilación,  sin embrago en la computadora de @ErickCR12 nunca hubo problemas. 

* Problemas con la **recepción de mensajes** en el cliente, se cae cuando le llega un mensaje del server, rapidjson al parecer no logra acceder de manera correcta a los mensajes.
