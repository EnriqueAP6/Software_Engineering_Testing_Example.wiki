
# 1. Pseudocódigo del método identificado
      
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


# 2. Variables a tener en cuenta

* **edad**: Representa los años que tendrá o se le asignarán a la instancia de clase Cliente también introducida como parámetro del método estudiado.
* **trabaja**: Definirá mediante un valor booleano (verdadero o falso) si la instancia de clase Cliente también introducida como parámetro del método estudiado ha superado la etapa académica y entrado al mundo laboral para alguna empresa.
* **independizado**: A través de otro valor booleano, hará visible si la instancia de clase Cliente también introducida como parámetro del método estudiado continúa conviviendo con sus progenitores o lo hace de forma independiente a ellos.

# 3. Valores de prueba para las variables anteriores

|**PARÁMETRO**|**CLASES DE EQUIVALENCIA**|**VALORES SELECCIONADOS DE CLASES DE EQUIVALENCIA**|**VALORES LÍMITE (VARIANTE LIGERA)**|**VALORES LÍMITE (VARIANTE PESADA)**|**VALORES SELECCIONADOS POR CONJETURA DE ERRORES**|
| :-: | :-: | :-: | :-: | :-: | :-: |
|**edad**|(-∞,0) [0,18) [18,25] (25,+∞)|-4, 15, 23, 70|0, 18, 25|-1, 1, 17, 19, 24, 26|---|
|**trabaja**|[Cliente ya trabaja] [Cliente estudia aún]|true, false|---|---|---|
|**independizado**|[Cliente vive de forma independiente] [Cliente vive con sus padres]|true, false|---|---|---|

Debido a los tipos de variable que son requeridos en este problema (enteros y booleanos, no es posible la inserción de valores de prueba obtenidos por conjetura de errores. Por ejemplo, las últimas dos variables sólo permiten albergar dos valores; y a pesar de que la primera sí posea infinitos, con la creación de clases de equivalencia y la toma de sus valores límite no es posible hallar alguno que intuyamos pueda causar un comportamiento erróneo en el sistema.

# 4. Número máximo posible de casos de prueba

El total de casos de prueba que pueden generarse teniendo en cuenta la tabla y apartado anteriores, depende de la cantidad de combinaciones que sean  viables empleando los valores seleccionados. Esto puede calcularse mediante el producto de la cantidad de valores que pueden representar las distintas variables identificadas. 
De esa forma como **edad** posee 13 distintos valores, **trabaja** 2 e **independizado** 2, llegamos a que existen **(13 x 2 x 2 ) = 52 combinaciones**.

# 5. Conjunto de pruebas para la cobertura ***each use*** 

Con este nivel de cobertura, la cantidad de pruebas necesarias vendrá determinada por la máxima cantidad de valores que una variable puede representar, por lo que habrá **13 diferentes**. Esto se debe a que en ***each use*** deben utilizarse todos los valores definidos para las variables identificadas al menos en una ocasión. Aparece, de entre todas las opciones, el siguiente test suite:

|*NÚMERO*|*EDAD*|*TRABAJA*|*INDEPENDIZADO*|
| :-: | :-: | :-: | :-: |
|1º|-4|true|false|
|2º|15|true|false|
|3º|23|true|false|
|4º|70|true|false|
|5º|0|true|false|
|6º|18|true|false|
|7º|25|true|false|
|8º|-1|false|true|
|9º|1|false|true|
|10º|17|false|true|
|11º|19|false|true|
|12º|24|false|true|
|13|26|false|true|

# 6. Conjunto de pruebas para la cobertura ***pairwise*** 

Con este nivel de cobertura, la cantidad de pruebas necesarias vendrá determinada por el producto de la primera máxima cantidad de valores que una variable puede representar por la segunda, por lo que habrá (13 x 2) **26 diferentes**. Esto se debe a que en ***each use*** deben utilizarse todos los valores definidos para las variables identificadas al menos en una ocasión. Aparece, de entre todas las opciones, el siguiente test suite:

|*NÚMERO*|*EDAD*|*TRABAJA*|*INDEPENDIZADO*|
| :-: | :-: | :-: | :-: |
|1º|-4|true|true|
|2º|-4|false|false|
|3º|15|true|false|
|4º|15|false|true|
|5º|23|true|false|
|6º|23|false|true|
|7º|70|true|false|
|8º|70|false|true|
|9º|0|true|false|
|10º|0|false|true|
|11º|18|true|false|
|12º|18|false|true|
|13º|25|true|false|
|14º|25|false|true|
|15º|-1|true|false|
|16º|-1|false|true|
|17º|1|true|false|
|18º|1|false|true|
|19º|17|true|false|
|20º|17|false|true|
|21º|19|true|false|
|22º|19|false|true|
|23º|24|true|false|
|24º|24|false|true|
|25º|26|true|false|
|26º|26|false|true|

Con este conjunto de pruebas, se habría utilizado todo par de valores entre las variables **edad** y **trabaja** junto con los de **edad** e **independizado** 1 vez. Por otro lado, las parejas (true, true) y (false, false) entre las variables **trabaja** e **independizado** serían usadas una única vez; pero las otras dos, es decir, (true, false) y (false, true) serán empleadas 12 veces cada una. 

# 7. Conjunto de pruebas para la cobertura ***de decisiones*** 

Como este nivel de cobertura se alcanza cuando todo conjunto de condiciones encontrado en el fragmento de código estudiado se evalúa a **true** y **false**, basta con seleccionar dos casos de prueba (cada uno devolviendo uno de esos valores) para cada bloque condicional que existente. Por tanto, al haberse definido 6 de ellos, habrá (6 x 2) **12 pruebas** como máximo. Sin embargo, debido a que el método pedido se fundamenta en 6 bloques condicionales, basados en operaciones lógicas AND entre los valores representados por las tres variables identificadas, y como entre una decisión impar y su posterior sólo cambia la evaluación de una variable (ocurre de la 1º a la 2º, de la 3º a la 4º y de la 5º a la 6º); únicamente serían estríctamente necesarias 6 pruebas (la prueba que hace verdadera la decisión impar hace lo opuesto para la par y viceversa). 

Aparece, de entre todas las opciones, el siguiente test suite:
|*NÚMERO*|*EDAD*|*TRABAJA*|*INDEPENDIZADO*|*DECISIÓN(ES)*|*EVALUACIÓN(ES) DECISIÓN*|
| :-: | :-: | :-: | :-: | :-: | :-: |
|1º|15|false|false|1 y 2|true y false|
|2º|15|false|true|1 y 2|false y true|
|3º|25|true|false|3 y 4|true y false|
|4º|25|true|true|3 y 4|false y true|
|5º|70|true|false|5 y 6|true y false|
|6º|70|true|true|5 y 6|false y true|

# 8. Conjunto de pruebas para la cobertura ***MC/DC*** 

Este nivel de cobertura se alcanza cuando cada posible valor de una condición determina la salida de la decisión al menos una vez. Como en el método pedido las 6 decisiones que lo estructuran se basan en operaciones lógicas AND entre las 3 variables identificadas, bastará con escoger los casos de prueba en los que las tres condiciones se evalúen a verdadero y falso simultáneamente (en esas situaciones todas las condiciones son dominantes, es decir, influyen en el resultado de la operación lógica). Esto se debe a que una operación AND es verdadera sólo cuando todos sus operandos lo son; y falsa cuando alguno lo es. En resumen, necesitamos dos pruebas por cada decisión, haciendo un total de **12 diferentes** como máximo.

Aparece, de entre todas las opciones, el siguiente test suite (cada decisión viene representada por una pareja de pruebas colocadas en orden):
|*NÚMERO*|*EDAD*|*TRABAJA*|*INDEPENDIZADO*|*DECISIÓN*|*EVALUACIÓN(ES) DECISIÓN*|
| :-: | :-: | :-: | :-: | :-: | :-: |
|1º|15|false|false|1|true|
|2º|25|true|true|1|false|
|3º|15|false|true|2|true|
|4º|25|true|false|2|false|
|5º|25|true|false|3|true|
|6º|70|false|true|3|false|
|7º|25|true|true|4|true|
|8º|70|false|false|4|false|
|9º|70|true|false|5|true|
|10º|25|false|true|5|false|
|11º|70|true|true|6|true|
|12º|25|false|false|6|false|

Este test suite podría reducir la cantidad de pruebas que comprende porque la 5º es idéntica a la 4º y la 7º a la 2º (pueden eliminarse). El resultado final es:
|*NÚMERO*|*EDAD*|*TRABAJA*|*INDEPENDIZADO*|*DECISIÓN*|*EVALUACIÓN DECISIÓN*|
| :-: | :-: | :-: | :-: | :-: | :-: |
|1º|15|false|false|1|true|
|2º|25|true|true|1 y 4|false y true|
|3º|15|false|true|2|true|
|4º|25|true|false|2 y 3|false y true|
|5º|70|false|true|3|false|
|6º|70|false|false|4|false|
|7º|70|true|false|5|true|
|8º|25|false|true|5|false|
|9º|70|true|true|6|true|
|10º|25|false|false|6|false|

# 9. Comentario sobre los resultados del apartado 4, 5 y 6

Como fue explicado en el punto 4, podrían realizarse todas las combinaciones de valores prueba para las variables identificadas con un total de 52 tests diferentes. No obstante, llevar a cabo tal cantidad de ellos no sería la opción óptima. Esto se debe a que a pesar de conseguir una cobertura total en el programa sometido al Testing, el coste temporal y espacial de la solución no saldría a cuenta.

Existen por tanto, otras alternativas para conseguir semejantes resultados con un esfuerzo menor (cobra importancia aquí el ideal **minimax**). Por un lado, con la estrategia orientada a conseguir la cobertura ***each use***, requerimos la implantación de 13 pruebas (marcadas por el gran número de valores a probar de la variable edad); mientras que por otro, para lograr la cobertura ***pairwise***, son necesarias el doble de ellas. 

Es lógico pensar que estas dos últimas estrategias sean menos fiables que la primera en términos de cobertura frente a fallos debido a que cuentan con menos pruebas a introducir al proyecto; pero existe también la posibilidad de que, debido a la naturaleza (en función de las clases de equivalencia y del propio código a testear) de los valores de las variables identificadas, algunas pruebas posean iguales efectos y consecuencias que otras, apareciendo la redundancia. 

Finalmente, a modo de conclusión sería bueno dejar claro que no por realizar mayor esfuerzo y cantidad de casos de prueba en un proyecto, se producirá una paralela reducción de la tasa de fallos del sistema. Es necesario emplear técnicas ingenieriles que garanticen lo segundo, minimizando de paso lo primero.