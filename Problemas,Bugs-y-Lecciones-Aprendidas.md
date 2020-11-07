# Problemas y Bugs

### Mal manejo de los hilos (Problemas)
Hilos que quedaban corriendo o se mal referenciaban  o se ejecutaban en momentos no deseados.

### Archivos conflictivos (Bug)
Ciertos archivos dan problemas al subirlos y bajarlos del manejador de versiones.

### Librerías Incompatibles (Bug)
Las Librerías y SDKs no se detectaban 

### Multiples módulos (problemas)
Los modulos no se ejecutan correctamente cuando poseen varios .iml

### Instalación de jackson (Problemas)
No había información muy clara en internet a cerca de la instalación de las librerías o de la versión más reciente de la misma.

### Instalación de javafx (Problemas)
Porblemas al momento de seleccionar el ClassPath, ya que no detectaba el archivo lib al inicio.

### Lectura de archivoJson (Problemas)
Diversos problemas con la estructuración del archivo JSON para que pudiera ser decodificado correctamente ya que fue difícil llegar a la estructura final del JSON

### Direccionamiento de archivo JSON (Bug)
Al momento de abrir la aplicación en otro dispositivo la dirección no era la misma, así que hubo que buscar una manera de direccionarla directamente desde el src.

### Creación de constructores para clase Message (Bug) 
En un inicio no se estructuraban bien por no comprender correctamente el concepto de overload.


# Lecciones Aprendidas

### Mal manejo de los hilos (Lección aprendida)
No ejecutar hijos recursivos en un ciclo iterativo, esto sobra carga la memoria, tener un buen manejo y orden a la hora de ejecutar los Runneable y cerrarlos cuando ya no son necesarios. 

### Archivos conflictivos (Lección aprendida)
Detectar dichos archivos y Utilizar correctamente el GitIgnore para evitarlos.

### Librerías Incompatibles (Lección aprendida)
Utilizar la misma versión de librerías y SDKs que tus compañeros

### Multiples módulos (Lección aprendida)
Utilizar un mismo .iml y tratar de usar Package y no módulos.

### Instalación de librerías (Lección aprendida)
Se comprendío mucho mejor la manera apropiada de agregar nuevas librerías o dependencias a un proyecto y la utilidad de las mismas.

### Lectura de archivoJson (Lección aprendida)
Se comprendió bien el formato de un JSON como Java Script Object, y la correcta estructura correcta que se le debe dar en diversos casos.

### Direccionamiento de archivo JSON (Lección aprendida)
Usar direccionamiento interno desde los archivos del programa y no desde los del ordenador ya que no correrá en cualquier ordenador.

### Creación de constructores para clase Message (Lección aprendida)
Se entendió y se logró poner en práctica el concepto de overload dentro de la clase Message.






