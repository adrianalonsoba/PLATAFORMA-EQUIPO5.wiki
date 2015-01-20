## Colección

Para el buen funcionamiento de la práctica es necesario hacer uso de Meteor, un sistema de sincronización que nos permite simular un servidor multiusuario de cualquier juego online, y que además permite partidas paralelas así como la interacción entre los jugadores.

Meteor hace uso de colecciones de datos para obtener este resultado. En nuestro caso, hemos decidido seguir el siguiente esquema para conseguir adaptarlo lo mejor posible a todas las necesidades que vamos a tener.

![](http://i1179.photobucket.com/albums/x389/Oisin117/image-1_zps8d623cec.jpg)

## Manual

-matchFinish: function(game, points). Registra una puntuación de un minijuego.

game: id del minijuego al que vamos a registrar la puntuación
points: puntuación en dicho minijuego

-matchFinishCarcassone: function (Puntuaciones). Registra una puntuación de Carcassone, actualizando la base de datos de los puntos de los jugadores. También elimina la sala y borra todo rastro de dicha sala en la base JoinPlayer

Puntuaciones: {user_id:(Lista de jugadores),puntos:(Puntos de los jugadores)}

-nuevaPartida: function(id_game). Crea una nueva partida

id_game: id de la sala de uego o id del juego en cuestión

-nuevoJugador:function(id_game,id_jugador,nombre). Añade un nuevo jugador a una partida [Funcion mejorable]

id_game: id de la sala de juego

id_jugador: jugador que se añade

nombre: nombre del jugador que se añade
	
-comenzar: function(id_game,nIAs) Comienza una partida[Función mejorable]

id_game: id de la sala del juego

nIAs: cantidad de IAS

-robarFicha: function(id_game) Saca una ficha de una partida en concreto

id_game: nombre de la sala en la que robamos
	
-turnoActual: function(id_game). Función del turno en el que estamos

id_game: id de la sala del juego
	
-cambiarTurno: function(id_game) Permite pasar turno

id_game: id de la sala del juego

-colocarFicha: function(id_game,pieza,posicion,giros). Permite colocar una ficha [IU]
	
-eliminarPartida: function(id_game). Elimina una partida [Función innecesaria]

id_game: id de la sala del juego

-JugadorArtificial: function(id_partida,id_jugador). Permite a la IA jugar

id_partida: id de la sala del juego

id_jugador: id de la IA que juega