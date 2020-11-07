# Problemas y Bugs

### Mal manejo de los hilos (Problemas)
Hilos que quedaban corriendo o se mal referenciaban  o se ejecutaban en momentos no deseados.

### Archivos conflictivos (Bug)
Ciertos archivos dan problemas al subirlos y bajarlos del manejador de versiones.

### Librerías Incompatibles (Bug)
Las Librerías y SDKs no se detectaban 

### Multiples módulos (problemas)
Los modulos no se ejecutan correctamente cuando poseen varios .iml



# Lecciones Aprendidas

### Mal manejo de los hilos (Lección aprendida)
No ejecutar hijos recursivos en un ciclo iterativo, esto sobra carga la memoria, tener un buen manejo y orden a la hora de ejecutar los Runneable y cerrarlos cuando ya no son necesarios. 

### Archivos conflictivos (Lección aprendida)
Detectar dichos archivos y Utilizar correctamente el GitIgnore para evitarlos.

### Librerías Incompatibles (Lección aprendida)
Utilizar la misma versión de librerías y SDKs que tus compañeros

### Multiples módulos (Lección aprendida)
Utilizar un mismo .iml y tratar de usar Package y no módulos.






