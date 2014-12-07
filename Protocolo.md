## Colección

Para el buen funcionamiento de la práctica es necesario hacer uso de Meteor, un sistema de sincronización que nos permite simular un servidor multiusuario de cualquier juego online, y que además permite partidas paralelas así como la interacción entre los jugadores.

Meteor hace uso de colecciones de datos para obtener este resultado. En nuestro caso, hemos decidido seguir el siguiente esquema para conseguir adaptarlo lo mejor posible a todas las necesidades que vamos a tener.

![](http://i1179.photobucket.com/albums/x389/Oisin117/image-1_zps8d623cec.jpg)

## Manual

-matchFinish: function(game, points). Registra una puntuación de un minijuego.

game: id del minijuego al que vamos a registrar la puntuación
points: puntuación en dicho minijuego

-matchFinishCarcassone: function (state,points). Registra una puntuación de Carcassone

state: string de valores ["ganada","abandonada","perdida"]
points: puntos conseguidos en dicha partida

-nuevaPartida: function(id_game). Crea una nueva partida

id_game: id de la sala de uego o id del juego en cuestión

-nuevoJugador:function(id_game,id_jugador,nombre). Añade un nuevo jugador a una partida [Funcion mejorable]

id_game: id de la sala de juego
id_jugador: jugador que se añade
nombre: nombre del jugador que se añade
	
-comenzar: 

-robarFicha: 
	
-turnoActual: 
	
-cambiarTurno: 

-colocarFicha: 
	
-eliminarPartida: 

-JugadorArtificial: