# ¿Qué es?
El término _dimension_ se refiere a un grupo lógico de datos. Una dimensión que cambia con el tiempo es una _slowly changing dimension_, es decir, **una dimensión que cambia lentamente**.

## Tipo 1: Sobreescribir
Esta es la estrategia mas básica y sencilla de implementar. Cuando un registro cambie simplemente los sobreescribimos.

<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro1</td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table>

<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td><strong>Rubro2</strong></td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table>

## Tipo 2: Añadir fila
Esta estrategia requiere nuevas columnas del tipo : FechaInico/FechaFin/Version/VersionActual (boolean)
Cuando haya cambio en los registros, se añade una nueva fila y se completan los datos sobre el historial.

<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro2</td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table>
<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
        <th>Fecha Inicio</th>
        <th>Fecha Fin</th>
        <th>Version</th>
        <th>Version Actual</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro1</td>
        <td>Tipo1</td>
        <td>Producto1</td>
        <td><strong>01/01/1000</strong</td>
        <td><strong>01/01/9999</strong></td>
        <td><strong>1</strong></td>
        <td><strong>true</strong></td>
    </tr>
</table>
<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
        <th>Fecha Inicio</th>
        <th>Fecha Fin</th>
        <th>Version</th>
        <th>Version Actual</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro1</td>
        <td>Tipo1</td>
        <td>Producto1</td>
        <td>01/01/1000</td>
        <td><strong>06/11/2009</strong></td>
        <td>1</td>
        <td>false</td>
    </tr>
    <tr>
        <td>2</td>
        <td><strong>Rubro2</strong></td>
        <td>Tipo1</td>
        <td>Producto1</td>
        <td><strong>07/11/2009</strong></td>
        <td>01/01/9999</td>
        <td><strong>2</strong></td>
        <td><strong>true</strong></td>
    </tr>
</table>

Como puede observarse, se lleva a cabo el siguiente proceso:

* Se añade una nueva fila con su correspondiente clave subrogada ("id_Producto").
 *   Se registra la modificación ("Rubro").
  *  Se actualizan los valores de "FechaInicio" y "FechaFin", tanto de la fila nueva, como la antigua (la que presentó el cambio).
   * Se incrementa en uno el valor del campo "Version" que posee la fila antigua.
    *Se actualizan los valores de "VersionActual", tanto de la fila nueva, como la antigua; dejando a la fila nueva como el registro vigente (true).

Esta técnica permite guardar **ilimitada** información de cambios.

## Tipo 3: Añadir Columna
En esta técnica se debe añadir una columna nueva por cada dato que deseemos mantener. Este método permite guardar una **limitada** información de cambios.

<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro1</td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table>
<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th><strong>Rubro Anterior</strong></th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Rubro1</td>
        <td><strong>-</strong></td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table>
<table>
    <tr>
        <th>id_producto</th>
        <th>Rubro</th>
        <th><strong>Rubro Anterior</strong></th>
        <th>Tipo</th>
        <th>Producto</th>
    </tr>
    <tr>
        <td>1</td>
        <td><strong>Rubro2</strong></td>
        <td><strong>Rubro1</strong></td>
        <td>Tipo1</td>
        <td>Producto1</td>
    </tr>
</table> 

Como puede observarse, se lleva a cabo el siguiente proceso:

   * En la columna "Rubro Anterior" se coloca el valor antiguo.
    * En la columna "Rubro" se coloca el nuevo valor vigente.

Esta técnica permite guardar una **limitada** información de cambios.

## Tipo 4: Tabla de historia separada
Esta técnica se usa en combinación con alguna otra, y su función básica es almacenar en una tabla adicional los cambios históricos realizados en la tabla dimensión. Se indicará qué tipo de operación se ha realizado (Insert / Update / Delete), sobre qué campo y en qué fecha.

<table>
  <tr>
      <th>id_producto</th>
      <th>Rubro_Cambio</th>
      <th>Tipo_Cambio</th>
      <th>Producto_Cambio</th>
      <th>Fecha_De_Cambio</th>
  </tr>
  <tr>
      <td>1</td>
      <td>Insert</td>
      <td>-</td>
      <td>-</td>
      <td>05/06/2000</td>
  </tr>
  <tr>
      <td>2</td>
      <td>Insert</td>
      <td>Insert</td>
      <td>-</td>
      <td>25/10/2002</td>
  </tr>
  <tr>
      <td>3</td>
      <td>-</td>
      <td>Insert</td>
      <td>-</td>
      <td>17/01/2005</td>
  </tr>
  <tr>
      <td>4</td>
      <td>-</td>
      <td>-</td>
      <td>Insert</td>
      <td>18/02/2009</td>
  </tr>
</table>

## Tipo 6: Híbrido
Esta técnica es una combinación de los tipos 1,2 y 3. Se denomina "tipo 6" simplemente porque 6 = 1 + 2 + 3.

***
***

Autor: Julián