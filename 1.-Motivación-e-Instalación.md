# Motivación e inicio

Buscando nuevos retos me encontré con un lenguaje de programación creado por Google, Go, del cuál he decidido aprender nociones básicas. El objetivo es poder leer y entender código ya hecho, aprender a debugar y luego tener claros los conceptos de este lenguaje de programación por si en un futuro tengo que utilizarlo.

Para empezar, como todo tipo de lenguaje de programación, hay que instalarlo. En este caso yo lo instalaré en un Ubuntu. Para hacerlo hay que seguir estos pasos:

1. Instalar Go

> sudo apt-get update && sudo apt-get -y install golang-go 

2. Comprobar la versión

> go version 

El resultado debería ser la versión de Go instalada. En mi caso es la 1.18.1.

3. Realizar una prueba de que funciona correctamente. Para eso se puede usar el típico Hello World.

> Para esta prueba, usar el archivo HelloWorld.go


Sólo queda probarlo, hay dos formas de ejecutar un script de Go que haya visto en este primer paso. 

* Ejecutarlo directamente:
> Go run /HelloWorld.go

* Hacer un build de este script y ejecutarlo (sería como crear un exe en .net):

> go build ./HelloWorld.go

./HelloWorld
	
	Las dos ejecuciones dan el mismo resultado: “hello world”

