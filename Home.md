# RESOLUCIÓN DEL PROBLEMA

## 1. Pseudocódigo del método identificado
      
    algoritmo String devuelveTipoCuenta (Cliente cliente, int edad, boolean trabaja, boolean independizado)
    {
	  
        si cliente.setEdad(edad) lanza excepción EdadNoValida
		mostrar(mensajeError)
        si no
		cliente.setTrabaja(trabaja);
		cliente.setIndependizado(independizado);
	
		si cliente.getEdad() < 18 y cliente.getTrabaja() == false y cliente.getIndependizado() == false
			devolver(“Cuenta Confort”)
		si cliente.getEdad() < 25 y cliente.getTrabaja() == false y cliente.getIndependizado() == true
			devolver(“Cuenta Vamos que tú puedes”)
                si 18 <= cliente.getEdad() <= 25 y cliente.getTrabaja() == true y cliente.getIndependizado() == false
			devolver(“Cuenta Ahorra ahora que puedes”)
		si 18 <= cliente.getEdad() <= 25 y cliente.getTrabaja() == true y cliente.getIndependizado() == true
			devolver(“Cuenta Saltando del Nido”)
		si cliente.getEdad() > 25 y cliente.getTrabaja() == true y cliente.getIndependizado() == false
			devolver(“Cuenta Independízate que va siendo hora”)
		si cliente.getEdad() > 25 y cliente.getTrabaja() == true y cliente.getIndependizado() == true
			devolver(“Cuenta Bienvenido a la Vida Adulta”)
    }


## 2. Variables a tener en cuenta

* **edad**: Representa los años que tendrá o se le asignarán a la instancia de clase Cliente también introducida como parámetro del método estudiado.
* **trabaja**: Definirá mediante un valor booleano (verdadero o falso) si la instancia de clase Cliente también introducida como parámetro del método estudiado ha superado la etapa académica y entrado al mundo laboral para alguna empresa.
* **independizado**: A través de otro valor booleano, hará visible si la instancia de clase Cliente también introducida como parámetro del método estudiado continúa conviviendo con sus progenitores o lo hace de forma independiente a ellos.

## 3. Valores de prueba para las variables anteriores

|**PARÁMETRO**|**CLASES DE EQUIVALENCIA**|**VALORES SELECCIONADOS DE CLASES DE EQUIVALENCIA**|**VALORES LÍMITE (VARIANTE LIGERA)**|**VALORES LÍMITE (VARIANTE PESADA)**|**VALORES SELECCIONADOS POR CONJETURA DE ERRORES**|
| :-: | :-: | :-: | :-: | :-: | :-: |
|**edad**|(-∞,0) [0,18) [18,25] (25,+∞)|-4, 15, 23, 70|0, 18, 25|-1, 1, 17, 19, 24, 26|---|
|**trabaja**|[Cliente ya trabaja] [Cliente estudia aún]|true, false|---|---|---|
|**independizado**|[Cliente vive de forma independiente] [Cliente vive con sus padres]|true, false|---|---|---|

Debido a los tipos de variable que son requeridos en este problema (enteros y booleanos, no es posible la inserción de valores de prueba obtenidos por conjetura de errores. Por ejemplo, las últimas dos variables sólo permiten albergar dos valores; y a pesar de que la primera sí posea infinitos, con la creación de clases de equivalencia y la toma de sus valores límite no es posible hallar alguno que intuyamos pueda causar un comportamiento erróneo en el sistema.

# 4. Número máximo posible de casos de prueba

El total de casos de prueba que pueden generarse teniendo en cuenta la tabla y apartado anteriores, depende de la cantidad de combinaciones que sean  viables empleando los valores seleccionados. Esto puede calcularse mediante el producto de la cantidad de valores que pueden representar las distintas variables identificadas. 
De esa forma como **edad** posee 13 distintos valores, **trabaja** 2 e **independizado** 2, llegamos a que existen **(13 x 2 x 2 ) = 52 combinaciones**. 