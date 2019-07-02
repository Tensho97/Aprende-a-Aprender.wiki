Es un **componente** mantenido por el _SecurityManager_, que **maneja las sesiones para todos los subjects (usuarios) en una aplicación** (creación, eliminación, inactividad y validación, etc). La implementación por defecto del _SecurityManager_ usa un _SessionManager_ por defecto a su vez, que provee las herramientas necesarias para un manejo de sesión en una aplicación. El _SessionManager_ se puede adquirir mediante el guetter del SecurityManager. Éste se puede 'personalizar', por ejemplo, ajustando el tiempo de una sesión abierta. 

<p align="center">
  <img src="https://shiro.apache.org/assets/images/ShiroBasicArchitecture.png">
</p>

***
***

Autora: Vanesa