Los servicios restful proporcionan una **interfaz para conectar varios sistemas basados en el protocolo HTTP** y nos sirve para **obtener y generar datos y operaciones**, devolviendo esos datos en formatos muy específicos, como XML Y JSON.

El formato más usado en la actualidad es el formato **JSON**, ya que es más ligero y legible en comparación al formato XML. Elegir uno u otro será cuestión de la lógica y necesidades de cada proyecto.

REST se apoya en HTTP, los verbos que utiliza son exactamente los mismos, con ellos se puede hacer **GET**, **POST**, **PUT** y **DELETE**. De aquí surge una **alternativa a SOAP**.

Cuando hablamos de SOAP hablamos de una arquitectura divididas por niveles que se utilizaba para hacer un servicio, es más complejo de montar como de gestionar y solo trabajaba con XML.

REST llega a solucionar esa complejidad que añadía SOAP, haciendo mucho más fácil el desarrollo de una **API REST**.

```java
{
	"id": 1001,
	"category": {
		"id": 10,
		"name": "Cat"
	},
	"name": "Moggy",
	"photoUrls": ["http:\/\/something.com\/images?q=tbn:XmoggyJjB2XhAqq97VzJP"],
	"tags": [{
		"id": 11,
		"name": "Moggy"
	}],
	"status": "pending"
}
```

***

***


Autor : Julián