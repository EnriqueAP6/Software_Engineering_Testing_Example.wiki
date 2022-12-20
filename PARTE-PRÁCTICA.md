# Resultados Jacoco

![1](https://user-images.githubusercontent.com/114253298/208720690-666dbaea-9f93-4ed2-a9c6-7c95874eebfc.png)
![6](https://user-images.githubusercontent.com/114253298/208721222-8870b609-107d-43ce-8232-38f830934997.png)
![7](https://user-images.githubusercontent.com/114253298/208721235-bb64b5b7-2471-46d8-9e40-f5c963724f58.png)

Como puede apreciarse en las últimas dos imágenes, la falta de cobertura existente para llegar al 100% en la clase **Main** se debe a que, por la forma en la que está definido el código del método **main()** de la clase, al lanzarse la excepción por la última línea del bloque "try" se accede directamente al controlador de ellas dentro del bloque "catch" (sin contarse como visitada esa sentencia). No obstante, al ser obligatorio dicho control de excepciones por la naturaleza del constructor de la clase **Cliente** y su método **set_Edad()**,  si se eliminase la línea no visitada las de la zona antes mencionada del código dejaría de marcarse como revisada a como consecuencia (manteniendo el problema).

Por otro lado, también la falta de cobertura de ramas expresada por este análisis se debe a que cuando se realizan los test sólo puede accederse al contenido de uno de los 6 bloques condicionales que comprenden el método pedido, por lo que es algo que desde la disciplina de testing no puede optimizarse.  


# Resultados Surefire

![2](https://user-images.githubusercontent.com/114253298/208720787-1675dab6-dcbc-4deb-a352-4956d580614c.png)
![3](https://user-images.githubusercontent.com/114253298/208720806-2f5ef715-5ff3-4559-8ec3-6a2dd877cdde.png)
![4](https://user-images.githubusercontent.com/114253298/208720821-74a80a21-f73a-4ec8-bcba-6c5c322aa88c.png)
![5](https://user-images.githubusercontent.com/114253298/208720834-d3ffb597-e8a5-44fd-a3c5-5e7935523e66.png)
