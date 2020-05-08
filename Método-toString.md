# Método toString en Lenguaje JAVA
### ¿Qué es el método toString en JAVA?
Es un método de la clase Object, como todos los objetos en Java tienen acceso a este método.

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura5.PNG)

El método toString nos permite mostrar la información completa de un objeto, es decir, el valor de sus atributos.

Siempre que se intente imprimir o transformar a String un objeto se utilizara el método toString de manera implícita. 

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura9.PNG)

### El output del método toString()
El output del método toString() e Java está dividido en tres partes:

1. El nombre completo de la clase (nombre correspondiente del paquete).
2. A continuacion, un arroba (@).
3. Finalmente se verá una cifra en base hexadecimal. Este número es un código hash

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura3.PNG)

Si ejecutamos el codigo establecido como en ejemplos anteriores nos quedaria de la siguiente forma:

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura4.PNG)

Sin embargo lo que nosotros buscamos es representar una forma textual que nos permita leer el codigo ejecutado de manera comprensible. De tal forma debemos reescribir nuestro codigo para poder recibir la ejecucion en lenguaje natural.

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura7.PNG)

De esa forma obtendriamos el siguiente resultado:

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-autonomo-clase04-1bimestre-carlostandazo7/blob/master/Captura8.PNG)

Si una nueva variable de instancia es añadida a la clase debe ser tratada con el método toString().
## Bibliografía
* L. (2013, junio 25). Java – Método toString(). Recuperado de https://leonardogtzr.wordpress.com/2013/06/25/java-metodo-tostring/

* Berenguer, M. C. (2019, marzo 22). Aprende a utilizar el método toString() en Java. Recuperado de https://javautodidacta.es/metodo-tostring-java/ 