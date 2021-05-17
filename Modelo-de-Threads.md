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
