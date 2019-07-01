En base de datos, es **aquella relación en la que un atributo Y depende de otro atributo X**. Es decir, que **a un valor de X siempre le va a corresponder un mismo valor de Y**. Por ejemplo, la relación de DNI y nombre, porque para un DNI sólo habrá un nombre. Se dice que el DNI determina el nombre, o que el nombre depende funcionalmente de DNI. Con lo cual, a partir del DNI podremos saber el nombre. Pero al revés no se cumple, puesto que para un mismo nombre puede haber muchos DNI's distintos (Ana se puede repetir en muchos DNI's).

Esto se puede aplicar a varios atributos, no sólo a uno. Si tenemos el nombre de una persona y su dirección postal guardados en una tabla, vemos que los atributos que forman la dirección dependerán del nombre de la persona (el conjunto de atributos de Y depende funcionalmente del conjunto de atributos de X).

<table>
  <tr>
    <th>Nombre</th>
    <th>Apellido 1</th>
    <th>Apellido 2</th>
    <th>Calle</th>
    <th>NCalle</th>
    <th>Piso</th>
  </tr>
  <tr>
    <td>Ana</td>
    <td>Sanchez</td>
    <td>Iglesias</td>
    <td>Escuela Rural</td>
    <td>45</td>
    <td>1A</td>
  </tr>
</table>

Las dependencias funcionales se representan con flechas:

                                               X -> Y
                                     Fecha de Nacimiento -> Edad

<p align="center">
  <img src="https://gemagutsan.files.wordpress.com/2011/03/b-es-funcionalmente-dependiente-de-a.png">
</p>

***
***

Autora: Vanesa