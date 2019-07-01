# ¿Qué es?
Es un proceso que consiste en aplicar una serie de reglas con el fin de la simplificación de los datos

Los objetivos son:

* Tener los datos almacenados en el menor espacio posible
* Eliminar datos repetidos
* Eliminar errores lógicos
* Tener los datos ordenados

***
Para entender la Normalización de las Bases de Datos debemos entender lo que son la [Dependencia Funcional](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Dependencia-funcional) y la [Dependencia Transitiva](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Dependencia-transitiva).

***

# Tipos de Normalización
<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
    <th>Materia</th>
    <th>Num Materia</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Base de Datos</td>
    <td>123</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Base de Datos</td>
    <td>123</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Programacion Web</td>
    <td>356</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
    <td>Base de Datos</td>
    <td>123</td>
    <td>Sistemas</td>
  </tr>
</table>

Aquí contamos con una tabla sin normalizar, que la usaremos para explicar cada uno de los tipos.

Tenemos 6 tipos de normalizar las bases de datos, éstos son:

***

# PRIMERA FORMA NORMAL (1FN)
Como podemos observar, en la anterior tabla tenemos redundancia de datos
Los campos que nos están generando la redundacia son los campos de _Materia_ y _Num Materia._

<table>
  <tr>
    <th>Materia</th>
    <th>Num Materia</th>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
</table>

Ya que el resto de los datos son los que se repiten. Lo que debemos hacer es separarlos en dos tablas para evitar la redundancia.

<table>
  <tr>
    <th>Matricula</th>
    <th>Materia</th>
    <th>Num Materia</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
</table>



<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
    <td>Sistemas</td>
  </tr>
</table>

Debemos poner el campo _matricula_ para mantener la relación entre las dos tablas. Con esto tendríamos la tabla normalizada en 1FN.

***

# SEGUNDA FORMA NORMAL (2FN)
Para poder hacer la segunda forma normal necesitamos:
* Que la tabla ya esté en Primera forma normal
* Identificar las dependencias funcionales y transitivas

<table>
  <tr>
    <th>Matricula</th>
    <th>Materia</th>
    <th>Num Materia</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
</table>

Como podemos observar, en esta tabla tenemos dos claves primarias, que serían _Matricula_ y _Num Materia_.
_Materia_ depende funcionalmente  de _Num Materia_, ya que _Materia_ no tendría razón de ser sin _Num Materia_. 
Sin embargo, _Materia_ no depende de nada de _Matricula_, ya que son cosas diferentes. Por lo que no podemos tener en esta tabla la unión de las tres columnas.

Entonces vamos a dividirlas en dos tablas:
### Esta tabla sería intermedia:
<table>
  <tr>
    <th>Matricula</th>
    <th>Materia</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Base de Datos</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Base de Datos</td>
  </tr>
</table>

### Esta sería fuerte
<table>
  <tr>
    <th>Materia</th>
    <th>Num Materia</th>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
</table>

### Esta sería fuerte
<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
    <td>Sistemas</td>
  </tr>
</table>

# TERCERA FORMA NORMAL (3FN)
<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
    <td>Sistemas</td>
  </tr>
</table>

Si nos fijamos bien podemos observar que _Carrera_ depende del _Nombre_, pero éste no es una clave primaria. Recordemos que las dependecias funcionales y transitivas se deben analizar sobre claves primarias.
Entonces tenemos una dependencia transitiva entre _Carrera_ y _Matricula_.
Lo que debemos hacer es sacar _Carrera_ de esta tabla en otra  de la siguiente manera:
<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
  </tr>
</table>

<table>
  <tr>
    <th>No Carrera</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1234</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>6789</td>
    <td>Mecatronica</td>
  </tr>
</table>

_No Carrera_ es la clave primaria que le hemos asignado a _Carrera_.

***
La base de datos ya estaría normalizada. Quedaría de la siguiente forma:
<table>
  <tr>
    <th>Matricula</th>
    <th>Nombre</th>
    <th>Direccion</th>
    <th>Telefono</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Sergio</td>
    <td>Puebla 22</td>
    <td>56565656</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Ana</td>
    <td>Reforma 1</td>
    <td>23232323</td>
  </tr>
</table>

<table>
  <tr>
    <th>No Carrera</th>
    <th>Carrera</th>
  </tr>
  <tr>
    <td>1234</td>
    <td>Sistemas</td>
  </tr>
  <tr>
    <td>6789</td>
    <td>Mecatronica</td>
  </tr>
</table>

<table>
  <tr>
    <th>Matricula</th>
    <th>Materia</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Base de Datos</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Programacion Web</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Base de Datos</td>
  </tr>
</table>

<table>
  <tr>
    <th>Materia</th>
    <th>Num Materia</th>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Programacion Web</td>
    <td>234</td>
  </tr>
  <tr>
    <td>Base de Datos</td>
    <td>123</td>
  </tr>
</table>

***

# FORMA NORMAL BOYCE CODD (FNBC)

# CUARTA FORMA NORMAL (4FN)

# QUINTA FORMA NORMAL (5FN)

***
***
Autor: Julián