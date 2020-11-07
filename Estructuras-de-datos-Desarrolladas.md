## **Estructuras de Datos desarrolladas.** 

## Lista Simple

Creamos una Lista simple, que es un conjunto de nodos colocados en una solo dirección, por lo tanto solo cuenta con head. Se uso para varias funciones, ya que funcionan como arrays.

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

    public NodoListasimple(T data){
        this.next=null;
        this.data=data;
    }
    
    public T getData(){
        return this.data;

    }
    
    public void setNext(NodoListasimple<T> Next){
        this.next= Next;

    }


    public void setData(T data) {
        this.data = data;
    }

    @Override
    public NodoListasimple<T> getNext() {
        return next;
    }
    
}`

## Lista Doble Enlazada

Creamos una Lista simple, que es un conjunto de nodos colocados en 2 direcciones o sea cada nodo hace referencia al nodo siguiente y al anterior pudiendo recorrerla en ambas direcciones, solo cuenta con head, en el proyecto de utiliza para guardar el historial

### Nodo Lista Doble
` Cuenta con un nodo.


    public class NodoListadoble<T> extends Nodo<T>{
        private T data;    
        private Nodo<T> next;
        private Nodo<T> previus;
    }`


### Método para insertar nodo al principio 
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

## Lista Circular Doble Enlazada    
Creamos una Lista simple, que es un conjunto de nodos colocados en 2 direcciones o sea cada nodo hace referencia al nodo siguiente y al anterior pudiendo recorrerla en ambas direcciones, solo cuenta con head, además el último nudo apunta hacia el primero y el primero apunta en .previus al ultimo en el proyecto de utiliza para guardar la mano de cartas.

### Nodo Lista Circular Doble
`
public class ListaCircularDoble<T> {
    private NodoListadoble<T> head;
    private NodoListadoble<T> tail;
    private int len;

    public ListaCircularDoble() {
        this.head = null;
        this.tail= null;
        this.len = 0;
    }
    private void configure(){
        this.tail.setNext(head);
        this.head.setPrevius(tail);
    }
}`


### Remove metod
    public void remove(int pos){
        if (pos==0){
            this.removeFirst();
        }
        else if(pos==len-1){
            this.removeLast();
        }
       
        else if (pos>=len){
            System.out.println("indice inexistente");
        }
        else if (pos<(this.getLen())/2 ){
            NodoListadoble<T> aux=this.head;
            for (int cont=0;cont<pos; cont++){              
                aux= (NodoListadoble<T>) aux.getNext();
            }
            aux.getPrevius().setNext(aux.getNext());
            aux.getNext().setPrevius(aux.getPrevius());
            len--;
        }
        else if(pos>(this.getLen())/2 ){
          NodoListadoble<T> aux=this.head;  
          for (int cont=len-1;cont>pos; cont--){              
               aux= (NodoListadoble<T>) aux.getPrevius();
          }
          aux.getPrevius().setNext(aux.getNext());
          aux.getNext().setPrevius(aux.getPrevius());
          len--; 
        }configure();
    } ` 

## Pila

Creamos una estructura de datos cuya Caracteristicas sea que el último elemento en entrar es el primero en salir, no se puede acceder a los demás elementos solo al último que se ingresó a menos que ese elemento sea eliminado de la pila y ahora el penultimo esté disponible y así sucesivamente.

### Implementación Pila

`
public class Pila_stack<T>{
    private NodoListasimple<T> head;

    public Pila_stack(NodoListasimple<T> head) {
        this.head = head;
    }
    
    public Pila_stack() {
        this.head = null;
    }

    public NodoListasimple<T> peek() {
        return head;
    }

    public void push(T dato) {
        if (head==null){
           this.head = new NodoListasimple<>(); 
        }else{
            NodoListasimple<T> aux= this.head;
            this.head = new NodoListasimple<T>(dato);
            this.head.setNext(aux);
        }

    }
    public NodoListasimple<T> pop() {
      NodoListasimple<T> aux= this.head;
      this.head=this.head.getNext();
      return aux;
    }
    
}`
