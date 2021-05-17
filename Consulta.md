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

-  Responsivas: que tengan un tiempo de latencia menor de cara al usuario.
-   Resilientes: capaces de resistir fallas e incluso capaces de auto-sanarse.
-   Basadas en mensajes: para lograr escalabilidad.
-   Elasticidad: permitiéndole crecer incluso ante aumentos de la demanda.
## 1.1. Ventajas 

- El desarrollo de aplicaciones concurrentes es un proceso complicado  porque tenemos que lidiar con la sincronización, los bloqueos y la memoria compartida. Al usar actores de Akka, podemos escribir fácilmente código asincrónico sin necesidad de bloqueos y sincronización.

- Una de las ventajas de usar mensajes en lugar de llamadas a métodos es que el hilo del remitente no se bloqueará para esperar un valor de retorno cuando envía un mensaje a otro actor . El actor receptor responderá con el resultado enviando un mensaje de respuesta al remitente.

- Otra ventaja de usar mensajes es que no tenemos que preocuparnos por la sincronización en un entorno de subprocesos. Esto se debe al hecho de que todos los mensajes se procesan secuencialmente.
- Otra ventaja del modelo de actor Akka es el manejo de errores. Al organizar a los actores en una jerarquía, cada actor puede notificar a su padre sobre la falla, para que pueda actuar en consecuencia. El actor principal puede decidir detener o reiniciar los actores secundarios.

## Conclusiones Actor Model.
Akka se invento para crear aplicaciones pensadas para cubrir un ambiente de alta concurrencia y de procesos  distribuidos siguiendo el modelo de _Actor_. En estos casos los desarrolladores se comprometen en proyectos con alta complejidad con multitud de dificultades a afrontar: elevado número de actores, muchos tipos de mensajes, reutilización de código, etc… que requieren a _Akka_ evolucionar su api para poder ofrecer mejoras a la hora enfrentarse a ellas.

### Bibliografia
* Alonso, J. S. (2015, 26 octubre). Introducción a Akka para Java con ejemplos.Adictos al trabajo.https://www.adictosaltrabajo.com/2015/10/26/introduccion-a-akka-para-java-con-ejemplos/
* Alvarez, F. (2019, 11 abril). Evolución del actor de Akka: hacia una computación distribuida más segura. BBVA NOTICIAS. https://www.bbva.com/es/evolucion-actor-akka-computacion-distribuida-mas-segura/
* B. (2020, 6 mayo). Introduction to Akka Actors in Java. Baeldung. https://www.baeldung.com/akka-actors-java
* Part 2: Creating the First Actor • Akka Documentation. (2017). AkkaDocumentation. https://doc.akka.io/docs/akka/2.5/guide/tutorial_2.html
