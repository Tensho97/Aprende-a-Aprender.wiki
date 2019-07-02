El **M**idleware **O**rientado a **M**ensajes (MOM) es un **categoría de software para la intercomunicación de sistemas que ofrece una manera segura, escalable, confiable y con bajo acoplamiento**. Los MOMs **permiten la comunicación entre aplicaciones mediante un conjunto de APIs ofrecidas por cada proveedor y lenguaje**, así pues, tendremos un API propietaria y diferente por cada MOM existente.

La **idea principal de un MOM** es que **actúa como un mediador entre los emisores y los receptores de mensajes**. Esta mediación ofrece un nuevo nivel de desacoplamiento en la mensajería empresarial. Así pues, **un MOM se utiliza para mediar en la conectividad y la mensajería**, no sólo entre las aplicaciones y el mainframe, sino de una aplicación a otra.

<p align="center">
  <img src="http://www.jtech.ua.es/j2ee/publico/mens-2010-11/imagenes/sesion1/mom.jpg">
</p>

A un nivel más alto, **los mensajes son unidades de información de negocio que se envían de una aplicación a otra a través de un MOM**. **Estos mensajes se envían y reciben por aquellos clientes que se conectan o subscriben a los mensajes**. Este mecanismo es el que permite el acoplamiento débil entre emisores y receptores, ya que no se requiere que ambos estén conectados simultáneamente al MOM para enviar y/o recibir los mensajes. Esto es la **Mensajería asíncrona**.

**Los MOMs añadieron muchas características a la mensajería empresarial** que previamente no eran posibles cuando los sistemas estaban fuertemente acoplados, tales como la **persistencia de los mensajes**, **enrutamientos complejos de mensajes**, **transformación de los mensajes**, etc... 

**La persistencia de mensajes** ayuda a **mitigar las conexiones lentas o poco fiables** realizadas por lo emisores y receptores o en una situación donde el fallo de un receptor no afecta al estado del emisor. 

El **enrutamiento complejo de mensajes** genera una cantidad de posibilidades que incluyen la **entrega de un único mensaje a muchos receptores, enrutamiento de mensajes basados en propiedades del contenido del mensaje**, etc... 

La **transformación de mensajes** permite la **comunicación entre dos aplicaciones que no trabajan con el mismo formato de mensajes**.

Además, **la mayoría de MOMs** existentes en el mercado **ofrecen soporte para diversos protocolos de conectividad**, como pueden ser HTTP/S, SSL, TCP/IP, UDP, etc... Incluso algunos proveedores ofrecen soporte para múltiples lenguajes de programación, facilitando del uso de MOMs en una amplia variedad de entornos. Este gran abanico de protocolos, lenguajes y APIs provoca la **aparición de JMS** para **estandarizar la mensajería** dentro del mundo Java.

***
***

Autor: Miguel