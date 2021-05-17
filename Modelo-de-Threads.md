La programación concurrente es hoy por hoy uno de los campos más usados dentro de la computación, más que todo por las múltiples tareas que se ejecutan al mismo, tiempo creando así una manera eficaz de hacer las cosas y sobre todo más rápido y cargado de información, debido a esto y como todo desarrollo técnico se crean modelos que surgen de ser una manera sencilla de implementar todo eso , la mas usada el modelo basado en hilos (Threads) y la que surge el modelos basado en actores (Actors) diferentes pero dirigidos a lo mismo.

## Qué son los hilos?
Es la base de la programación concurrente, se lo puede idenficar como un flujo de información de un punto A hasta un punto B que cuenta con su propio recurso, como archivos abiertos que a su vez son procesos livianos.
De manera general se puede crear un hilo de 3 maneras: 
* **Subclase:** Usando la subclase run ().
* **Ejecución subclase:** Invocando el método start ().
* **Interfaz Runnable:** Solo se necesita del método run implementado.

## Métodos y aplicaciones
De entre todos los métodos que se usan con los hilos, los más comunes son:
* **Start (). -** Usado para iniciar el cuerpo del hilo por el método run ().
* **Sleep (). -** Envía a dormir un hilo por un tiempo delimitado especifico.
* **Join (). -** Se lo usa para esperar el termino de un hilo con el que fue invocado.
* **Yield (). –** Mueve al hilo desde el estado ejecutándose al final de la cola de espera del CPU.
* **Stop (). -** Detiene la ejecución de un hilo sin consideración.
* **Suspend (). –** detiene temporalmente la ejecución de un hilo.
* **Resume (). -** Reactiva un hilo suspendido.
## Ventajas 
* Se tarda menos tiempo en crear un hilo de una tarea existente que en crear un nuevo proceso.
* Se tarda menos tiempo en terminar un hilo que en terminar un proceso.
* Se tarda menos tiempo en cambiar entre dos hilos de una misma tarea que en cambiar entre dos procesos (porque los recursos no cambian, por ejemplo)
* Es más sencillo la comunicación (paso de mensajes, por ejemplo) entre hilos de una misma tarea que entre diferentes procesos.
* Cuando se cambia de un proceso a otro, tiene que intervenir el núcleo del sistema operativo para que haya protección. Cuando se cambia de un hilo a otro, puesto que la asignación de recursos es la misma, no hace falta que intervenga el sistema operativo.

### Bibliografia
* Hilos. (2017). IntroducciÃ3n a Java. https://mastermoviles.gitbook.io/introduccion-a-java-y-eclipse/hilos
* Procesos e hilos | Sistemas Operativos | ConsultorÃ­a InformÃ¡tica. (2018). VentajasThreads. https://webprogramacion.com/1/sistemas-operativos/procesos-e-hilos.aspx#:%7E:text=*%20Ventajas%20del%20uso%20de%20hilos,que%20en%20terminar%20un%20proceso.&text=Es%20mas%20sencillo%20la%20comunicaci%C3%B3n,tarea%20que%20entre%20diferentes%20procesos.
* Threads en Java. (2018). Threads. http://profesores.elo.utfsm.cl/%7Eagv/elo330/2s10/lectures/Java/threads/JavaThreads.html#:%7E:text=En%20Java%20un%20hilo%20es,algo%20similar%20a%20exec().