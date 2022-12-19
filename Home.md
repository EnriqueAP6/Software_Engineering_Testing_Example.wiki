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
|**edad**|(-∞,0) [0,18) [18,25] (25,+∞)|-4, 15, 23, 70|||---|
|**trabaja**|[Cliente estudia aún] [Cliente ya trabaja]|true, false|---|---|---|
|**independizado**|[Cliente vive con sus padres] [Cliente vive de forma independiente]|true, false|---|---|---|


