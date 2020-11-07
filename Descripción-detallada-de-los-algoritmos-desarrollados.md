**Comunicación por Sockets:**

Para la comunicación entre sockets se desarrollo un algoritmo compuesto por dos partes principales, las cuales son un Socket que envía información y otro Socket que se ecarga de recibir información, ambas clases se juntan para formar tanto una clase cliente como una clase servidor, diferenciandose una de la otra de que la clase servidor es la que maneja la mayor parte de la información mientras que la clase cliente es más que nada una interfaz con la que puede interactuar el cliente.

En el proceso de la comunicación por Sockets también es necesario mencionar que se utilizó la biblioteca de Jackson para poder convertir clases; especificamente la clase Mensaje en formato de JSONsttring y viceversa y de esta manera facilitar el manejo de información a través del flujo del juego.

Al inicio de la comunicación por sockets, lo primero que se hace es hostear el Servidor en algún puerto disponible y que este pueda mantenerse escuchando, posteriormente realiza una acción similar con la clase cliente, pero esta en vez de iniciar escuchado se comunica con el servidor para hacerle saber con quién y a que puerto comunicarse, esta es parte de la fase inicial, la cual se explicará con más detalle en otro punto.

Es este flujo de comunicación de escuchar o enviar mensajes codificados en JSON el que permite que el servidor maneje toda la información internamente pero pueda eviarle la información respectiva a la interfaz de cada jugador según corresponda, para que estos puedan realizar alguna jugada en su turno, y dependiendo del movimiento el servidor se actualiza.

**Fase Inicial del juego:**

La fase inicial del juego se diferencia del flujo de juego normal porque es aquí donde se obtienen y disponen todos los datos y valores necesarios para que posteriormente el juego pueda fluir correctamente.

Primeramente lo que se hace es obtener las cartas de un archivo JSON externo y guardarlas en una estructura de tipo Array para poder manejarlas correctamente. Luego se se realiza un ciclo for para obtener un Array que contenga 30 numeros consecutivos para luego realizar un proceso de "shuffle" y que estos números queden en un orden aleatorio y se seleccionan los primeros 20 para que son las que se le darán a uno de los jugadores, de estas 20 se seleccionan 4 para que las tenga en su mano y 16 se mantedrán en la baraja. Este proceso se realiza nuevamente para seleccionar las cartas del jugador 2.

**Ciclo de juego:**

**Decodificación por JSON:**