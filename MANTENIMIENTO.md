# 1. Acciones perfectivas y correctivas detectadas

Tras la ejecución y consulta de los análisis generados por las herramientas PMD, FindBugs y Checkstyle, pudimos hacer una síntesis de posibles mejoras a implementar en el proyecto. Estas permiten clasificarse en correctivas (objetivo: localizar y eliminar defectos que potencialmente pueden causar fallos) o perfectivas (objetivo: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software).

**CAMBIOS CORRECTIVOS**
* Implementar el constructor de la clase CuentaBancaria.
* Incorporar llaves de apertura y cierre a todos los bloques condicionales "if" (tanto en la clase CuentaBancaria como en la Cliente).
* Eliminar la última asignación (línea 12) del método main() de la clase Main por ser causa de un **Dead store to local variable**.
* Asignar los **números mágicos** (valores numéricos literales) a nuevas variables (tanto en la clase Main como CuentaBancaria).
* Cambio en la asignación sucesiva sin uso intermedio de la variable "tipo" en el método pedido, devuelveTipoCuenta(), de la clase CuentaBancaria.


**CAMBIOS PERFECTIVOS**
* Añadir documentación a todas las clases del proyecto.
* Emplear el modificador "final" para todos los argumentos de los setters de la clase Cliente y del constructor de la clase ExcepcionEdadNoValida. **RECHAZAR**
* Renombrar el nombre del paquete en el que se encuentran las clases utilizando caracteres estándar como ^[a-z]+(\.[a-z][a-z0-9]*)*$. **RECHAZAR**
* Renombrar el nombre de los getters y setters de la clase Cliente para que no contengan el caracter "_", el de todos los getters que devuelvan valores booleanos desde "getX()" a "isX()"; y el nombre de la clase Main hacia uno más largo.
* Acortar líneas con una longitud superior a 80 caracteres (ejemplo: línea 9 de la clase Cliente o línea 15 de la clase CuentaBancaria) junto con la eliminación de cualquier tabulación innecesaria después de un caracter no blanco antes del salto de línea.  **RECHAZAR**

