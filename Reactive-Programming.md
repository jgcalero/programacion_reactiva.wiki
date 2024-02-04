### PROGRAMACIÓN REACTIVA
La programación reactiva es un paradigma de programación que tiene un enfoque que escribe el código en el flujo de datos, este flujo de datos puede ser finito como una lista de números o infinito como una secuencia de eventos.

La programación reactiva se basa en los siguientes conceptos claves:

**+ Asincronía.-** se basa en el uso de llamadas asíncronas, lo que significa que las operaciones no bloquean el hilo de ejecución actual. Esto permite que  la programación reactiva sea escalable y eficiente.

**+ Flujo de datos.-** trata los datos como flujos, que son secuencias de valores que se generan a lo largo del tiempo. Esto permite que la programación seas más expresiva y fácil de entender.

**+ Reacción.-** basado en el concepto de reacción, que es la capacidad de responder a los cambios en los datos. Esto permite que la programación sea más reactiva y adaptable. 


**- El Manifiesto reactivo**
Es un documento que define los principios fundamentales de la programación reactiva. La primera versión fue publicado en 2013 por un grupo de desarrolladores de software que buscaban definir un conjunto de principios comunes que pudieran guiar el desarrollo de sistemas reactivos. Actualmente se tiene la versión 2.0 la cual fue publicado el 16 de septiembre de 2014.
En la actualidad los sistemas son más robustos, más flexibles y están mejor posicionados para cumplir demandas modernas. Estos cambios están sucediendo porque los requerimientos de las aplicaciones han cambiado drásticamente en los últimos años.
Las aplicaciones de ahora se despliegan desde  un dispositivo móvil hasta clusters en la nube corriendo en miles de procesadores multi-core. Los usuarios esperan que los tiempos de respuesta sean de milisegundos y que sus sistemas estén operativos el 100% del tiempo. Los datos son medidos en Petabytes.
Se necesita un enfoque coherente para la arquitectura de sistemas, y creemos que todos los aspectos necesarios ya han sido identificados por separado: queremos sistemas Responsivos, Resilientes, Elásticos y Orientados a Mensajes, a esto se les llama Sistemas Reactivos.

El manifiesto define cuatro principios clave de la programación reactiva:

****Responsividad:**** Los sistemas reactivos deben responder a los eventos de forma inmediata, incluso cuando se enfrentan a una carga pesada.

****Resilientes:**** Los sistemas reactivos deben ser capaces de recuperarse de los fallos de forma rápida y sin interrumpir el servicio. 

****Elásticos:**** El sistema se mantiene responsivo bajo variaciones en la carga de trabajo. Los Sistemas Reactivos pueden reaccionar a cambios en la frecuencia de peticiones incrementando o reduciendo los recursos asignados para servir dichas peticiones.

****Orientación a mensajes:**** Los sistemas reactivos deben basarse en el intercambio de mensajes asíncrono para comunicar entre sí.


![image](https://github.com/jgcalero/programacion_reactiva/assets/132386033/d54a6612-51e9-4ba8-aab6-f7d8e02e3136)


Los sistemas grandes están compuestos de otros más pequeños y por lo tanto dependen de las propiedades Reactivas de sus partes. Esto significa que los Sistemas Reactivos aplican principios de diseño para que estas propiedades sean válidas a cualquier escala, haciéndolas componibles. Los sistemas más grandes del mundo confían en arquitecturas basadas en estas propiedades y atienden las necesidades de miles de millones de personas diariamente. Es tiempo de aplicar estos principios de diseño conscientemente desde el inicio, en vez de redescubrirlos cada vez.

**- Patrón Observer**

El patrón observador (observer) es un patrón de diseño que permite a un objeto, llamado sujeto, notificar a otros objetos, llamados observadores, de cualquier cambio en su estado. Los observadores pueden suscribirse y dar de baja de la suscripción del sujeto en cualquier momento.

En programación reactiva, el patrón observador se utiliza para implementar flujos de datos asíncronos. Un sujeto representa un flujo de datos, y los observadores representan los componentes que consumen los datos del flujo. Cuando el sujeto cambia, notifica a sus observadores, que pueden procesar los datos actualizados.

**- Ventajas**

**Mejor rendimiento:** Los sistemas reactivos pueden proporcionar un mejor rendimiento que los sistemas tradicionales, ya que pueden responder a los eventos de forma inmediata. Esto se debe a que los sistemas reactivos utilizan flujos de datos asíncronos, que permiten a los sistemas reaccionar a los eventos sin bloquearse.

**Mayor escalabilidad:** Los sistemas reactivos pueden escalar para satisfacer las demandas crecientes de rendimiento y capacidad. Esto se debe a que los sistemas reactivos son naturalmente distribuidos, lo que significa que pueden dividirse en múltiples componentes que pueden ejecutarse en diferentes máquinas.

**Mayor confiabilidad:** Los sistemas reactivos pueden ser más confiables que los sistemas tradicionales, ya que pueden recuperarse de los fallos de forma rápida y sin interrumpir el servicio. Esto se debe a que los sistemas reactivos utilizan patrones de diseño que facilitan la detección y la recuperación de fallos.

**Mayor facilidad de mantenimiento:** Los sistemas reactivos pueden ser más fáciles de mantener que los sistemas tradicionales, ya que son más modulares y tienen una menor dependencia de los estados globales.

**- Desventajas**

**Mayor complejidad: **La programación reactiva puede ser más compleja que la programación tradicional, ya que requiere un mayor conocimiento de los flujos de datos asíncronos y de los patrones de diseño que se utilizan en la programación reactiva.

**Mayor costo en memoria:** Los sistemas reactivos pueden requerir más memoria que los sistemas tradicionales, ya que necesitan almacenar los datos de los flujos de datos.

**Mayor dificultad de depuración:** La depuración de sistemas reactivos puede ser más difícil que la depuración de sistemas tradicionales, ya que los sistemas reactivos pueden ser más complejos y tienen una menor dependencia de los estados globales.

**- Frameworks reactivos**

**_+ RxJava:_** es un framework de programación reactiva para Java y Kotlin. Es uno de los frameworks de programación reactiva más populares y se utiliza en una amplia gama de aplicaciones, desde aplicaciones web y móviles hasta sistemas de tiempo real.

**_+ RxJS:_**  es un framework de programación reactiva para JavaScript. Es un framework muy popular para el desarrollo de aplicaciones web y móviles.

**_+ Reactor:_** es un framework de programación reactiva para Java y Kotlin. Es un framework potente y flexible que se utiliza en una amplia gama de aplicaciones, desde aplicaciones web y móviles hasta sistemas de tiempo real.

**_+ Akka:_** es un framework de programación reactiva para Scala y Java. Es un framework potente y escalable que se utiliza en una amplia gama de aplicaciones, desde aplicaciones web y móviles hasta sistemas de tiempo real.

**_+ Elm:_**  un lenguaje de programación funcional diseñado específicamente para la programación reactiva. Es un lenguaje potente y conciso que se utiliza en una amplia gama de aplicaciones, desde aplicaciones web y móviles hasta sistemas de tiempo real.

**- Operadores**

* Create: Este operador se utiliza para crear un nuevo flujo de datos a partir de una secuencia de datos.
* From: Este operador se utiliza para crear un nuevo flujo de datos a partir de un objeto iterable.
* FromEvent: Este operador se utiliza para crear un nuevo flujo de datos a partir de un evento.
* Map: Este operador se utiliza para transformar los datos de un flujo de datos de un tipo a otro.
* Filter: Este operador se utiliza para filtrar los datos de un flujo de datos.
* Reduce: Este operador se utiliza para reducir los datos de un flujo de datos a un solo valor.
* Merge: Este operador se utiliza para combinar dos o más flujos de datos en un solo flujo de datos.

**Elaborar ejemplo sencillo en donde se use la Programación reactiva** 
Pendiente