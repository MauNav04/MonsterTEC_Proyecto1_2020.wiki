# Instituto Tecnológico de Costa Rica
# Proyecto 1 de algoritmos y estructuras de datos I

### Profesor:

* Diego Noguera Mena

### Especificaciones del proyecto: 

* [Proyecto 3](https://tecdigital.tec.ac.cr/dotlrn/classes/IDC/CE1103/S-1-2020.CA.CE1103.1/file-storage/view/Proyectos%2FCE1103_-_Proyecto_%233_-_Railspot.pdf)

### Estudiantes:

* Jafet Dixon Solano
* Mauro Navarro

### WORKING PROGRESS

* [Lucid Chart-Diagrama de clases](https://lucid.app/invitations/accept/5b0b005b-dfea-4df3-9253-6a4800099c67)
* [Azure DevOps-Planeamiento del proyecto](https://dev.azure.com/Jafet61/MonsterTEC_Proyecto1_2020)
* [GitHub-Controlador de versiones](https://github.com/MauNav04/MonsterTEC_Proyecto1_2020)

# Documentación Externa

## **Breve descripción del problema.**

En este proyecto se nos presenta como objetivo crear un Juego que consiste en un duelo de cartas de dos jugadores ambos disponen de 20 cartas de 3 diferentes tipos (Esbirros, Hechizos, Secretos) con diferentes características, dichas cartas tienen un coste de un atributo llamado Maná y dichas cartas pueden afectar al contrincante bajándole la vida , el jugador que se le acaba la vida es el perdedor. Tambien dichas cartas una parta deben estar disponibles para el usuario(Guardadas en una lista circular doblemente enlazada) y otra parte en un mazo donde se va tomando una carta por turno (guardadas en una pila), edemas cada jugada debe ser guardada en una lista doblemente enlazada a manera de historial.
El juego debe ser ejecutado en un server y controlado por los jugadores de manera individual comunicándose por Sockets y utilizando el protocolo JSON, edemas para desrealizar el formato JSON el servidor y los clientes deben utilizar Jackson.


## **Estructuras de Datos desarrolladas.** 

## Lista Simple

Creamos una Lista simple, que es un conjunto de nodos colocados en una solo dirección, por lo tanto solo cuenta con head, y funciona como pila o sea, primero que entra, ultimo que sale. Se uso para varias funciones, ya que funcionan como arrays.

### Nodo
Cuenta con un nodo.

`public class NodoListasimple<T> extends Nodo<T>{

    private T data;
    private NodoListasimple<T> next;

    /**
     * Constructor del Nodo vacio
     */
    public NodoListasimple(){
        next=null;
    }

    /**
     * Método del constructor del Nodo con un dato
     * @param data
     */
    public NodoListasimple(T data){
        this.next=null;
        this.data=data;
    }
    
    /**
     * Método para obtener el dato almacenado en el Nodo
     * @return
     */
    public T getData(){
        return this.data;

    }
    
    /**
     * Método para establecer el nodo siguiente
     * @param Next
     */
    public void setNext(NodoListasimple<T> Next){
        this.next= Next;

    }

    @Override
    public void setData(T data) {
        this.data = data;
    }

    /**
     * @return next
     */
    @Override
    public NodoListasimple<T> getNext() {
        return next;
    }
    
}`

### GetNodo
`public NodoListasimple<T> getNodo(int pos){

        NodoListasimple<T> aux=this.head;
        int cont=0;
        while(aux!=null){

            if(cont==pos){

                return aux;
            }

            aux=aux.getNext();
            cont++;
        }

        return null;
    }`


## Lista Doble Enlazada

Creamos una Lista simple, que es un conjunto de nodos colocados en 2 direcciones o sea cada nodo hace referencia al nodo siguiente y al anterior pudiendo recorrerla en ambas direcciones, solo cuenta con head, en el proyecto de utiliza para guardar el historial

### Nodo Lista Doble
Cuenta con un nodo.

`public class NodoListadoble<T> extends Nodo<T>{
    private T data;    
    private Nodo<T> next;
    private Nodo<T> previus;
    }`


### Método para insertar nodo al principio
`  
    public void addFirst(T dato){
        if (this.head==null){
            NodoListadoble<T> Temp = new NodoListadoble<>(dato); 
            this.head = Temp;
            this.tail = Temp;
        }
        else{
            NodoListadoble<T> temp= this.head;
            this.head= new NodoListadoble<>(dato);
            this.head.setNext(temp);
            temp.setPrevius(this.head);
        }
        len++;
    }`
### Método para insertar nodo al final
    public void addLast(T dato){
        if (this.head==null){
            this.addFirst(dato);
          
        }
        else{
            NodoListadoble<T> temp =this.tail;
            this.tail= new NodoListadoble<>(dato);
            this.tail.setPrevius(temp);
            temp.setNext(this.tail);
                     
        }
        len++;
        
    }`

    