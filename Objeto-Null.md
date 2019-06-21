La palabra reservada “null” indica que una variable que referencia a un objeto se encuentra “sin objeto”, es decir, **la variable ha sido declarada pero no apunta a ningún objeto**. Esto puede deberse a que no se haya inicializado asignándole un objeto mediante la instrucción new, o a que hayamos borrado la referencia que contenía la variable. Si usamos un objeto con una referencia a "null" o lo tratamos de aplicar a un método, obtendremos una excepción del tipo "NullPointerException" en tiempo de ejecución. 

Es decir, no nos basta con declarar la variable, tenemos que inicializarla o modificarle el valor para no operar con el valor "null", que es el valor que tendrá por defecto.

***
***
Autora: Vanesa