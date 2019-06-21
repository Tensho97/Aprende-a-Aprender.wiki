# ¿Qué es?
TDD o Test-Driven Development (desarrollo dirigido por tests) es una **práctica de programación** que consiste en escribir **primero las pruebas (generalmente unitarias), después escribir el código fuente que pase la prueba satisfactoriamente y, por último, refactorizar el código escrito**. Con esta práctica se consigue entre otras cosas: un **código más robusto, más seguro, más mantenible y una mayor rapidez en el desarrollo**.

<p align="center">
  <img src="https://www.paradigmadigital.com/wp-content/uploads/2011/01/Test-driven_development.png">
</p>

El **proceso de diseño de software con TDD** sería el siguiente:
1. El cliente escribe su historia de usuario.
1. Se escriben junto al cliente los criterios de aceptación de esta historia, desglosándolos mucho para simplificarlos todo lo posible.
1. Se escoge el criterio de aceptación más simple y se traduce en una prueba unitaria.
1. Se comprueba que esta prueba falla.
1. Se escribe el código que hace pasar la prueba.
1. Se ejecutan todas las pruebas automatizadas.
1. Se refactoriza y se limpia el código.
1. Se vuelve a pasar las pruebas automatizadas para comprobas que todo sigue funcionando
1. Volvemos al punto 3 con los criterios de aceptación que falten y repetimos el ciclo una y otra vez hasta completar nuestra aplicación.

***
***

Autor: Julián