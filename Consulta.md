# Actor model Vs Thread model!


# 1. Actor model
El modelo de actores tiene el objetivo de ayudar el diseño de sistemas basados en concurrencia. Son entidades llamadas actores que envían mensajes y comparten de una manera determinada ante  la recepción de cada uno.

[Akka](https://akka.io/) es una biblioteca de código abierto que ayuda a desarrollar fácilmente aplicaciones concurrentes y distribuidas utilizando Java o Scala aprovechando el modelo de actor.

El modelo de actor fue creado y utilizado por primera vez por Carl Eddie Hewitt en 1973, como un modelo teórico para manejar la computación concurrente.

Comenzó a mostrar su aplicabilidad práctica cuando la industria del software comenzó a darse cuenta de los peligros de implementar aplicaciones concurrentes y distribuidas.

 Algunas características del modelo de actor son:

-   un actor abarca el estado y parte de la lógica de la aplicación
-   los actores interactúan solo a través de mensajes asincrónicos y nunca a través de llamadas directas a métodos
-   cada actor tiene una dirección única y un buzón en el que otros actores pueden entregar mensajes
-   el actor procesará todos los mensajes en el buzón en orden secuencial  **(cola FIFO)**
-   el sistema de actores está organizado en una jerarquía en forma de árbol
-   un actor puede crear otros actores, puede enviar mensajes a cualquier otro actor y detenerse a sí mismo o se ha creado cualquier actor
## 1.1. Ventajas 

- El desarrollo de aplicaciones concurrentes es un proceso complicado  porque tenemos que lidiar con la sincronización, los bloqueos y la memoria compartida. Al usar actores de Akka, podemos escribir fácilmente código asincrónico sin necesidad de bloqueos y sincronización.

- Una de las ventajas de usar mensajes en lugar de llamadas a métodos es que el hilo del remitente no se bloqueará para esperar un valor de retorno cuando envía un mensaje a otro actor . El actor receptor responderá con el resultado enviando un mensaje de respuesta al remitente.

- Otra ventaja de usar mensajes es que no tenemos que preocuparnos por la sincronización en un entorno de subprocesos. Esto se debe al hecho de que todos los mensajes se procesan secuencialmente.
- Otra ventaja del modelo de actor Akka es el manejo de errores. Al organizar a los actores en una jerarquía, cada actor puede notificar a su padre sobre la falla, para que pueda actuar en consecuencia. El actor principal puede decidir detener o reiniciar los actores secundarios.
