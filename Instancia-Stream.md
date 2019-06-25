Existen **varias formas de obtener instancias de un Stream**, a continuación veremos algunas de ellas:

# **Stream.of(T...): Stream<T>**
**Retorna un Stream ordenado y secuencial** de los elementos pasados por **parámetro**.

```java
Stream orquestas = 
Stream.of("Grupo Niche",  "Guayacán", "Son de Cali"); 
```
# **Stream.empty():Stream**
Retorna un **Stream secuencial y vacío**.

# **Arrays.stream(T[]):Stream<T>**
Retorna un **Stream secuencial del arreglo pasado por parámetro. Si T[] es un arreglo de datos “primitivos” entonces retorna: DoubleStream, IntStream o LongStream** según el caso.

```java
int[]  enteros = new int[]{1,2,3,4,5};  
IntStream  streamEnteros = 
Arrays.stream(enteros); 
```

# **Collection<E>.stream():Stream<E>**
Retorna un **Stream secuencial de los elementos de la colección**, para obtener una versión en paralelo basta con usar: _Collection.parallelStream():Stream_

```java
List<String>  canciones = ...; 
Stream<String>  streamCanciones = 
canciones.stream(); 
```

# **Stream.iterate(T, UnaryOperator<T>):Stream<T>**
Retorna un **Stream infinito, ordenado y secuencial** a partir del valor inicial T y de aplicar la función pasada por parámetro UnaryOperator al valor inicial para obtener los demás elementos. **Para limitar su tamaño, se puede usar el método +limit(long):Stream**

```java
//Primeros 10 números impares positivos iniciando en  el número 1 
Stream  impares = 
Stream.iterate(1, x -> x + 2).limit(10); 
```
# **Stream.generate(Supplier<T>):Stream<T>**
Retorna un **Stream infinito, secuencial pero no ordenado**, a partir de una función de tipo Supplier que provee los elementos.

***
***

Autor: Richard