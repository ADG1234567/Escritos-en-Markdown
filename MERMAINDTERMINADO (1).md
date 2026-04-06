---
noteId: "322908c06ce611ebb5974770e12d6e05"
tags: []

---

## UNIDAD 2

## Definición de una clase

* Una clase es una plantilla para la creación de objetos de datos según un modelo predefinido. Las clases se utilizan para representar entidades o conceptos, como los sustantivos en el lenguaje. Cada clase es un modelo que define un conjunto de variables y métodos apropiados para operar con dichos datos.

## Declaración de clases

* La declaración de una clase define la estructura de la misma. Dicho de otra forma, la declaración de una clase informa de los elementos que la conforman. ... La clase define los atributos y métodos comunes a los objetos de ese tipo, pero luego, cada objeto tendrá sus propios valores y compartirán las mismas funciones.

## Miembros de una clase

* Los miembros de una clase son un conjunto de elementos que definen a los objetos (atributos o propiedades), así como los comportamientos o funciones (métodos) que maneja el objeto. Entonces tenemos que una clase es la estructura de un objeto, es decir, la definición de todos los elementos de que está hecho un objeto.

## Ámbito referente a una clase

* El ámbito es el contexto que tiene un nombre dentro de un programa, determina en qué partes del programa una entidad puede ser usada. Esto sirve para que se pueda volver a definir una variable con un mismo nombre en diferentes partes del programa sin que haya conflictos entre ellos.

## Especificadores de acceso

* Un especificador (modificador) de acceso o alcance es una palabra clave (reservada) que nos permite controlar nivel de alcance que tiene cada variable, método o clase.

## Creación de objetos

* Un objeto se crea utilizando la instrucción new y dando el nombre de la clase de la cual va a ser una instancia. ... El resultado de ejecutar la instrucción del ejemplo es un nuevo objeto, con sus atributos no inicializados. Dicho objeto está "referenciado" por p, que puede ser un atributo o una variable de tipo Producto.

## Clases predefinidas

* Las clases predefinidas pueden ser utilizadas por los programadores sin necesidad de reinventar la rueda. En este capítulo se presentan algunas de las clases predefinidas de Java que se suelen utilizar más en la construcción de programas.

## Definición, creación y reutilización de paquetes/librerías

* Los paquetes son grupos de clases relacionadas; ayudan a organizar su código y proporcionan otra capa encapsulamiento. ... Las clases definidas dentro de un paquete pueden hacerse privadas a ese paquete y no accesibles por código fuera del paquete.

## Manejo de excepciones

* El manejo de excepciones es una técnica de programación que permite al programador controlar los errores ocasionados durante la ejecución de un programa informático.
##
##

```mermaid
graph LR;
    u1[Definición de una clase]
    u2[Declaración de clases]
    u3[Miembros de una clases]
    u4[Ámbito referente a una clase]
    u5[Especificadores de acceso]
    u6[Creación de objetos]
    u7[Clases predefinidas]
    u8[Definición, creación y reutilización de paquetes/librerías]
    u9[Manejo de excepciones]

    p1[plantilla para la creación de objetos]
    p2[define la estructura de la clase]
    p3[son un conjunto de elementos que definen a los objetos]
    p4[es el contexto que tiene un nombre dentro de un programa]
    p5[permite controlar el nivel de una variable]
    p6[ utilizando la instrucción new y dando el nombre de la clase]
    p7[Las utilizas para no redundar]
    p8[clases definidas dentro de un paquete, pueden hacerse privadas]
    p9[permite al programador controlar los errores ocasionados durante la ejecución]


    UNIDAD2-->u1
    UNIDAD2-->u2
    UNIDAD2-->u3
    UNIDAD2-->u4
    UNIDAD2-->u5
    UNIDAD2-->u6
    UNIDAD2-->u7
    UNIDAD2-->u8
    UNIDAD2-->u9

    u1-->p1;
    u2-->p2;
    u3-->p3;
    u4-->p4;
    u5-->p5;
    u6-->p6;
    u7-->p7;
    u8-->p8;
    u9-->p9;
 ```
