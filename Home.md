Welcome to the -ISO2-2022-B05-P3 wiki!
#RESOLUCIÓN DEL PROBLEMA
## PSEUDOCÓDIGO DEL MÉTODO IDENTIFICADO
      
    algoritmo String devuelveTipoCuenta (Cliente cliente, int edad, boolean trabaja, boolean independizado)
    {
	  
        si cliente.setEdad(edad) lanza excepción EdadNoEntero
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
