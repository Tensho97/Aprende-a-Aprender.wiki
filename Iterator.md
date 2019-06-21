# Patrón Iterator
---

## Intención y ventajas

**Intención**:
Proporciona una forma de acceder a los elementos de una colección de objetos de manera secuencial sin revelar su representación interna.

Define una interfaz que declara métodos para acceder secuencialmente a la colección.

**Ventajas**:
La clase que accede a la colección solamente a través de dicho interfaz permanece independiente de la clase que implementa la interfaz.

## Participantes

![Diagrama Iterator](https://upload.wikimedia.org/wikipedia/commons/thumb/5/53/Ejemplo_patr%C3%B3n_iterador_2.png/500px-Ejemplo_patr%C3%B3n_iterador_2.png)

* **Iterador:** define una interfaz para acceder a los elementos del agregado y recorrerlos.

* **IteradorConcreto:** implementa la interfaz de Iterador y mantiene la posición actual del recorrido.

* **Agregado:** define una interfaz para crear un objeto iterador.

* **AgregadoConcreto:** implementa la interfaz de creación de iterador para devolver una instancia apropiada de IteradorConcreto.

## Ejemplo de uso

Main.java

```java
package Iterator;

public class Main
{
    public static void main(String[] args)
    {
        try
        {
            // Crear el objeto agregado que contiene la lista (un vector en este ejemplo)
            AgregadoConcreto agregado = new AgregadoConcreto();

            // Crear el objeto iterador para recorrer la lista
            Iterador iterador = agregado.getIterador();

            // Mover una posición adelante y mostrar el elemento
            String obj = (String) iterador.primero();
            System.out.println( obj );

            // Mover dos posiciones adelante
            iterador.siguiente();
            iterador.siguiente();

            // Mostrar el elemento actual
            System.out.println( (String) iterador.actual() + "\n" );

            // Volver al principio
            iterador.primero();

            // Recorrer todo
            while( iterador.hayMas() == true ) {
                System.out.println( iterador.siguiente() );
            }
        }
        catch( Exception e )
        {
            e.printStackTrace();
        }
    }
}
```

Agregado.java

```java
package Iterator;

public interface Agregado
{
    public Iterador getIterador();
}
```

AgregadoConcreto.java

```java
package Iterator;

import java.util.Vector;

public class AgregadoConcreto implements Agregado
{
    protected Vector aDatos = new Vector();

    // -------------------------

    public AgregadoConcreto() {
        this.llenar();
    }

    // -------------------------

    @Override
    public Iterador getIterador()
    {
        return new IteradorConcreto( this );
    }

    // -------------------------

    public void llenar()
    {
        this.aDatos.add( new String("JOSE") );
        this.aDatos.add( new String("MARTA") );
        this.aDatos.add( new String("ANTONIO") );
        this.aDatos.add( new String("ROMINA") );
    }
}
```

Iterador.java


```java
package Iterator;

public interface Iterador
{
    public Object primero();
    public Object siguiente();
    public boolean hayMas();
    public Object actual();
}
```

IteradorConcreto.java

```java
package Iterator;

public class IteradorConcreto implements Iterador
{
    private AgregadoConcreto agregado;
    private int posicion_actual = 0;

    // -------------------------

    public IteradorConcreto( AgregadoConcreto agregado )
    {
        this.agregado = agregado;
    }

    // -------------------------

    @Override
    public Object primero()
    {
        Object obj = null;

        if( this.agregado.aDatos.isEmpty() == false )
        {
            this.posicion_actual = 0;
            obj = this.agregado.aDatos.firstElement();
        }

        return obj;
    }

    // -------------------------

    @Override
    public Object siguiente()
    {
        Object obj = null;

        if( (this.posicion_actual ) < this.agregado.aDatos.size() )
        {
            obj = this.agregado.aDatos.elementAt(this.posicion_actual);
            this.posicion_actual = this.posicion_actual + 1;
        }

        return obj;
    }

    // -------------------------

    @Override
    public boolean hayMas()
    {
        boolean ok = false;

        if( this.posicion_actual < (this.agregado.aDatos.size() ) )
        {
            ok = true;
        }

        return ok;
    }

    // -------------------------

    @Override
    public Object actual()
    {
        Object obj = null;

        if( this.posicion_actual < this.agregado.aDatos.size() )
        {
            obj = this.agregado.aDatos.elementAt( this.posicion_actual );
        }

        return obj;
    }
}
```

Al ejecutarlo veríamos:

![Ejecucion Iterator](https://informaticapc.com/patrones-de-diseno/images/iterator-ejemplo1.jpg)

### EXPLICACIÓN:

Al inicio del programa creamos un objeto de tipo AgregadoConcreto (que contiene el vector que deseamos recorrer) para luego obtener una instancia de IteradorConcreto (en la que se encuentran definidos los métodos que utilizaremos para ello).

A continuación nos situamos en el primer elemento del vector, nos desplazamos dos posiciones más adelante y volvemos al primero para finalmente recorrerlo por completo mientras mostramos los elementos en cada una de sus posiciones.

Observa que cada vez que se llama al método siguiente() de IteradorConcreto devuelve realmente el valor en la posición actual y luego incrementa el índice de la posición actual (las posiciones comienzan desde cero).

---
---

Autor: Miguel


