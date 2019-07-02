# ¿Que es?
Es una herramienta para la gestión de proyectos, que se basa en el concepto POM (_Proyect Object Model_). Es decir, con Maven vamos a poder compilar, empaquetar, generar documentación, pasar los test, preparar las _builds_.

<p align="center">
<img src="https://i.blogs.es/ab5ef2/650_1000_mavenquees-1/1024_2000.gif">
</p>
<p align="center">
<img src="https://i.blogs.es/386bc9/650_1000_librerias/1024_2000.gif">
</p>

# ¿Para qué se utiliza?
## MAVEN Y ARTEFACTOS
Maven solventa las limitaciones de las librerías a través de "Artefactos" . Un Artefacto se podría denominar como una "librería con esteroides". Contiene las clases propias de dichas librerías que necesitamos pero ademas incluye toda la información necesaria para su correcta gestión (grupo, versión, dependencias, etc).

<p align="center">
<img src="https://i.blogs.es/f8ece7/650_1000_artefacto/1024_2000.gif">
</p>

## ARTEFACTOS Y POM
Para definir los Artefactos necesitamos crear el fichero POM.xml que es el encargado de almacenar toda la información q que hemos comentado anteriormente:

La estructura puede hacerse muy compleja y puede llegar al punto de depente de otros POM.

## REPOSITORIOS Y ARTEFACTOS
Maven nos provee de un repositorio donde alojar, mantener y distribuir los artefactos. Esto nos permite una gestion correcta de nuestras librerías, proyectos y dependencias

<p align="center">
<img src="https://i.blogs.es/2d3323/650_1000_repositorio/1024_2000.gif">
</p>

### Indice

*  [Dependencias Transitivas](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Dependencias-transitivas)
*  [Fichero POM](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Fichero-POM)
*  [Instalación](https://github.com/Tensho97/Aprende-a-Aprender/wiki/Instalaci%C3%B3n-Maven)
*  [MVN](https://github.com/Tensho97/Aprende-a-Aprender/wiki/M-V-N)
