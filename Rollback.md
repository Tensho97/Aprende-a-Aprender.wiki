# ¿Qué es?
Un Rollback (reversión o flagare) es una **operación que devuelve a la base de datos a algún estado previo**.

Las reversiones son importantes para la integridad de la base de datos, a causa de que significan que la base de datos puede ser restaurada a una copia limpia incluso después de que se han realizado operaciones erróneas. Son cruciales para la recuperación ante errores de un servidor de base de datos, como por ejemplo un cuelgue del equipo. **Al realizar una reversión cualquier transacción que estuviera activa en el tiempo del cuelgue es revertida** y la base de datos se ve restaurada a un estado consistente.

_Una sentencia ROLLBACK también publicará cualquier punto de recuperación existente que pudiera estar en uso._

**En muchos dialectos de SQL, los ROLLBACK son específicos de la conexión**. Esto significa que si se hicieron dos conexiones a la misma base de datos, un ROLLBACK hecho sobre una conexión no afectará a las demás conexiones.

![](https://image.slidesharecdn.com/t6-transaccionesconcurrencias-130327043041-phpapp02/95/t9-transacciones-y-concurrencia-12-638.jpg?cb=1383281757)

***
***
Autores: Vanesa, Julián