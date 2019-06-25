**Las expresiones Lambda van de la mano con las interfaces funcionales**, el concepto de interfaz funcional es añadido con la versión de Java 8 dada la necesidad de las expresiones Lambda.

Una interfaz funcional guarda el **mismo concepto que una interfaz en las anteriores versiones de Java salvo que se añade 2 reglas**, y es que para que una interfaz sea funcional debe:

1. Tener un **sólo método abstracto**.
1. Una interfaz funcional debe **implementar los métodos dentro la misma interfaz** (esto no se podía hacer en versiones anteriores), para esto **se debe anteponer la palabra reservada default** al inicio de la declaración del método.

Aunque es **opcional** se puede **declarar la anotación @FunctionalInterface**, esta anotación **le indica al compilador que esta es una interfaz funcional**.

# **Categorías de interfaces funcionales** 

Java SE 8 define **cuatro (4) grandes grupos de interfaces funcionales agrupadas en el paquete java.util.function**. A continuación veremos las principales de cada grupo:

1. java.util.function.**Predicate<T>**: Define el método **+test(T):boolean** y es usada para **validación de criterios**.
1. java.util.function.**Supplier<T>**: Define el método **+get():T** y es usada para la **creación de objetos**.
1. java.util.function.**Consumer<T>**: Define el método **+accept(T):void** y es usada para **consumir métodos** del parámetro T, causando **posibles efectos secundarios**.
1. java.util.function.**Function<T, R>**: Define el método **+apply(T):R** y es usada para **convertir de un valor T a otro valor R**.


***



***

Autor: Richard