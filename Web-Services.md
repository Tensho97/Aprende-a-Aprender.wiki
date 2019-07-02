## ¿Qué es?
Un servicio web es una tecnología que utiliza un conjunto de protocolos y estándares que sirve para intercambiar datos entre aplicaciones. Distintas aplicaciones de software desarrolladas en lenguajes de programación diferentes, y ejecutadas sobre cualquier plataforma, pueden utilizar los servicios web para intercambiar datos en internet. La interoperabilidad se consigue mediante la adopción de estándares abiertos.

## Arquitectura
En la arquitectura de servicios web existen tres partes: proveedor de servicios web, el que pide el servicio web y el publicador. El proveedor de servicios envía al publicador del servicio un fichero WSDL con la definición del servicio web. El que pide el servicio contacta con el publicador y descubre quién es el proveedor (protocolo WSDL) y contacta con el proveedor (protocolo SOAP). El proveedor valida la petición de servicio y envía el dato estructurado en formato XML utilizando el protocolo SOAP. El fichero XML es validado de nuevo por el que pide el servicio utilizando un fichero XSD.

<p align="center">
<img src="http://2.bp.blogspot.com/-865eWd0Oha0/UHMXMr6NZDI/AAAAAAAAACg/PaWdkcWEwdA/s1600/arquitecturaSOA.jpg">
</p>

## Indice
* [REST](https://github.com/Tensho97/Aprende-a-Aprender/wiki/REST)
* [SOAP](https://github.com/Tensho97/Aprende-a-Aprender/wiki/SOAP)
* [XML y JSON](https://github.com/Tensho97/Aprende-a-Aprender/wiki/XML-y-JSON)
  1. [WSDL](https://github.com/Tensho97/Aprende-a-Aprender/wiki/WSDL)
