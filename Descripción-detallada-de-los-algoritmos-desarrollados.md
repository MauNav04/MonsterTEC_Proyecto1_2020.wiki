**Comunicación por Sockets:**

Para la comunicación entre sockets se desarrollo un algoritmo compuesto por dos partes principales, las cuales son un Socket que envía información y otro Socket que se ecarga de recibir información, ambas clases se juntan para formar tanto una clase cliente como una clase servidor, diferenciandose una de la otra de que la clase servidor es la que maneja la mayor parte de la información mientras que la clase cliente es más que nada una interfaz con la que puede interactuar el cliente.

En el proceso de la comunicación por Sockets también es necesario mencionar que se utilizó la biblioteca de Jackson para poder convertir clases; especificamente la clase Mensaje en formato de JSON string y viceversa y de esta manera facilitar el manejo de información a través del flujo del juego.

Al inicio de la comunicación por sockets, lo primero que se hace es hostear el Servidor en algún puerto disponible y que este pueda mantenerse escuchando, posteriormente realiza una acción similar con la clase cliente, pero esta en vez de iniciar escuchado se comunica con el servidor para hacerle saber con quién y a que puerto comunicarse, esta es parte de la fase inicial, la cual se explicará con más detalle en otro punto.

Es este flujo de comunicación de escuchar o enviar mensajes codificados en JSON el que permite que el servidor maneje toda la información internamente pero pueda eviarle la información respectiva a la interfaz de cada jugador según corresponda, para que estos puedan realizar alguna jugada en su turno, y dependiendo del movimiento el servidor se actualiza.

**Fase Inicial del juego:**

La fase inicial del juego se diferencia del flujo de juego normal porque es aquí donde se obtienen y disponen todos los datos y valores necesarios para que posteriormente el juego pueda fluir correctamente.

Primeramente lo que se hace es obtener las cartas de un archivo JSON externo y guardarlas en una estructura de tipo Array para poder manejarlas correctamente. Luego se se realiza un ciclo for para obtener un Array que contenga 30 numeros consecutivos para luego realizar un proceso de "shuffle" y que estos números queden en un orden aleatorio y se seleccionan los primeros 20 para que son las que se le darán a uno de los jugadores, de estas 20 se seleccionan 4 para que las tenga en su mano y 16 se mantedrán en la baraja. Este proceso se realiza nuevamente para seleccionar las cartas del jugador 2.

Cuando ya se ha dado la información a cada jugador, se procede a elejir cuál será el que inicia y se le da el permiso para realizar un movimiento.

**Ciclo de juego:**

El ciclo del juego constituye la parte central del programa y es acá donde se da la mayor parte de acciones, este ciclo consta de dos partes principales:

* Atributo listening:
Este atributo es el que determinará la manera en la que el controlador de información manejará la información que llega a él ya sea decodificándola de JSONstring a Java Object o viceversa.

* Subciclo while(!end):
Este subciclo es de suma importancia ya que determina cuando el turno de un jugador ha finalizado para pasar el control al otro jugador.

A parte de esto el resto del ciclo de juego se da de manera normal, utilizando la herramienta de Sockets y Jackson para emparejar los movimientos del servidor con los de los jugadores.

El ciclo de juego finaliza hasta que uno de los dos jugadores se quede sin vida.

**Decodificación por JSON:**

La decodificación/codificación por JSON se da, como ya se mencionó utilizando la biblioteca de Jackson y se tienen 3 clases principales:
1. Clase Decoder: Se encarga de pasar de un JSON String a un objeto de una clase de Java especificada.
2. Clase Encoder: Se encarga de pasar de un Objeto de java a un JSON string.
3. Clase Message: Es la clase o el molde en el que se codifican los mensajes que intercambian server y jugadores.

Es este proceso el que permite mayor facilidad al momento de poder determinar valores y no tener que dedicarse a pasar verficando el tipado de los datos ya que esto se logra al momento de relacionar la información con la clase que se necesite.


## Dinámica del juego
Breve resumen rápido de las acciones del juego

**FASE INICIAL - SERVER**

Repartir cartas jugador 1

Repartir cartas jugador 2

Enviar info a jugador 1 y 2:

	* Cuántas cartas quedan en baraja?
	* Referencia de la carta en el tope del deck
	* Cartas en la mano

Decidir que jugador va primero

Enviar mensaje de inicio a dicho jugador

CLIENTE - Recibe y acomoda

**FASE DE JUEGO - CLIENTE --- action , card , end**

	En caso de que salte:
• Se envía accion: jumpTurn; el resto vacío

	En caso de tomar carta:
• Se añade la carta que está como referencia en el tope del deck a la mano
• action: grabCard
	
	En caso elegir una carta:
• Se envía action: playCard
• card: (Info JSON carta elegida)
	

**FASE DE JUEGO - SERVIDOR  --- card , referenceCard , life , mana , amountCardDeck , action**

	En caso de recibir jumpTurn:
• action: manaUpdate 
• Se actualiza el nivel de mana del jugador


	En caso de recibir grabCard:
• referenceCardUpdate : action
• Se elimina la ultima carta de la pila y se agrega a la mano
• Se envía la nueva última carta de la pila como referencia al Jugador
• Se envía su nueva cantidad de mana y su numero de cartas actualizado

	En caso de recibir playCard: 
• action: AtackRecieved, SecretInit, SpellAct
• Se envía una nueva cantidad de mana restante

**-*POSTERIORI*- effectThrown**

• Se analiza la carta recibida
• Si es de daño, se actualiza la vida del otro jugador
• Si es Hechizo se activa el hechizo correspondiente
• Si es Secreto se inicia el evento correspondiente
• Una vez finalizada la acción pertinente se procederá con normalidad (a menos de que un Secreto o Hechizo lo impida)
• end

	En caso de recibir end:
• Se da el control al otro Jugador


**FASE DE JUEGO  - CLIENTE --- action , card , end , effectThorwn**

	En caso de recibir manaUpdate
• action:end
• Actualizar mana en interfaz


	En caso de recibir referenceCardUpdate
• action:end
• Se atualiza el atributo de carta de referencia
• Actualizar mana en interfaz
• Actualizar numero de cartas restantes en el deck

	En caso de recibir AtackRecieved, SecretInit, SpellAct
• action: effectThrown
• Se Actualiza mana del jugador
• Se elimina carta seleccionada de la interfaz

