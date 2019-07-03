# ¿Qué es una excepción?
Una excepción, conocida comúnmente como error en tiempo de ejecución, representa una situación anómala que tiene lugar en un programa y que impide continuar con la ejecución normal del mismo

Cuando se produce una excepción dentor del un programa Java, se crea un objeto de la clase de excepción correpondiente y se lanza al programa. Si este no captura la excepción, la JVM provocará la interrupción del programa.

## Clases de Excepción
La superclase de todas las clases de excepción es Throwable, de la cual derivan a su vez dos clases:

*  Error: representan errores de la máquina virtual java, como por ejemplo un fallo en uno de los módulos nativos, una falta de memoria por parte del sistema, etc., por lo que este tipo de excepción no debe ser capturada por el código de la aplicación
* Exception: Representa los fallos del programa producidos por algún error en el código. por ejemplo el uso incorrecto de un método

![](http://dis.um.es/~lopezquesada/documentos/IES_1213/IAW/curso/UT3/ActividadesAlumnos/2/images/clase1.jpg)

## Relacionado

* [Jerarquía de Excepciones](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Jerarquía-Excepciones)
 

***
***
Autor : Julián