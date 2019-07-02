# ¿Qué es?
Angular es un framework JavaScript, gratuito y Open Source, creado por Google y destinado a facilitar la creación de aplicaciones web modernas de tipo SPA (Single Page Application).

Este es un ejemplo de como se implementa el patrón MVC en AngularJS.

```javascript
//Model: Objetos JavaScript
$scope.files = ['foo','bar', 'baz'];
```

```html
<!-- View: HTML -->
<div ng-repeat="f in files"></div>
```

```javascript
//Controller: Código Javascript
function addFile(fileName){
    $scope.files.push(fileName);
}
```
lo que da como resultado:

```
foo
bar
baz
```

***
***

Autor: Julián