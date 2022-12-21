# 1. Acciones perfectivas y correctivas detectadas

Tras la ejecución y consulta de los análisis generados por las herramientas PMD, FindBugs y Checkstyle, pudimos hacer una síntesis de posibles mejoras a implementar en el proyecto. Estas permiten clasificarse en correctivas (objetivo: localizar y eliminar defectos que potencialmente pueden causar fallos) o perfectivas (objetivo: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software).

**CAMBIOS CORRECTIVOS**
1. Implementar el constructor de la clase CuentaBancaria.
1. Incorporar llaves de apertura y cierre a todos los bloques condicionales "if" (tanto en la clase CuentaBancaria como en la Cliente).
1. Eliminar la última asignación (línea 12) del método main() de la clase Main por ser causa de un **Dead store to local variable**.
1. Asignar los **números mágicos** (valores numéricos literales) a nuevas variables (tanto en la clase Main como CuentaBancaria).
1. Cambio en la asignación sucesiva sin uso intermedio de la variable "tipo" en el método pedido, devuelveTipoCuenta(), de la clase CuentaBancaria.


**CAMBIOS PERFECTIVOS**
1. Añadir documentación a todas las clases del proyecto.
1. Emplear el modificador "final" para todos los argumentos de los setters de la clase Cliente y del constructor de la clase ExcepcionEdadNoValida (además de ciertas variables de las otras dos clases restantes, Main y CuentaBancaria). **RECHAZAR**
1. Renombrar el nombre del paquete en el que se encuentran las clases utilizando caracteres estándar como ^[a-z]+(\.[a-z][a-z0-9]*)*$. **RECHAZAR**
1. Renombrar el nombre de los getters y setters de la clase Cliente para que no contengan el caracter "_", el de todos los getters que devuelvan valores booleanos desde "getX()" a "isX()"; y el nombre de la clase Main hacia uno más largo.
1. Acortar líneas con una longitud superior a 80 caracteres (ejemplo: línea 9 de la clase Cliente o línea 15 de la clase CuentaBancaria) junto con la eliminación de cualquier tabulación innecesaria después de un caracter no blanco antes del salto de línea.  **RECHAZAR**



# 2. Análisis exploratorio del impacto de cada uno de los posibles cambios

La materialización de cada uno de los **cambios correctivos** propuestos supondría el eliminación de fuentes de errores que desemboquen en fallos del sistema. En concreto, podrían ayudar a limitar zonas de código y uso de métodos (**puntos 1 y 2**), a mantener la máxima utilidad de toda sentencia escrita (**punto 3**) o a asegurar la coherencia durante el empleo de valores literales necesarios siendo encapsulados en ciertas variables nacidas con ese objetivo (**punto 4 y 5**).

Por otro lado, respecto a los **cambios perfectivos** propuestos, su puesta en marcha simplemente mejoraría de forma ligera el rendimiento en la utilización de ciertas variables (**punto 2**) y permitiría reducir el tiempo requerido por otros programadores para comprender el código (**puntos 1, 3, 4 y 5**).



# 3. Criterio de prioridad para determinar el orden en el que deben abordarse los cambios

Después de debatirlo, llegamos a la conclusión de que, por su propia naturaleza, los cambios correctivos debían llevarse a cabo antes que los perfectivos. En adición, considerando a los primeros como iguales en importancia (alta), su implementación se realizará en el orden en el que aparecieron y están citados más arriba. Por último, al resto de los cambios perfectivos se les aplicará el mismo criterio (todos contarán con importancia baja) , a excepción del punto 2, que obtendrá algo más de relevancia por conseguir optimizar en cierta manera el sistema (importancia media).



# 4. Análisis de viabilidad de los posibles cambios

Este análisis debe comenzarse diciendo que cualquiera de los cambios a realizar tras su exploración no resultarán excesivamente complejos, aunque diferirán en tiempo requerido y ganancia o mejora del proyecto retornada. Por esa misma razón, todo cambio correctivo se pondrá en práctica sin excepción, algo que no puede afirmarse sobre los perfectivos.

En ese caso,  los **puntos 2, 3 y 5** se pasarán por alto por los siguientes motivos:
* Punto 2: Las herramientas sugieren el uso del modificador final en los parámetros de los getters de la clase cliente junto con algún otro de las demás clases que forman el sistema. Sin embargo, no logramos ver la utilidad de esta modificación y pensamos incluso que puede deberse a un malentendido por parte de ellas.
* Punto 3: A pesar de que la realización de un renombrado del paquete al que pertenecen todas las clases es una acción trivial y veloz, consideramos apropiado mantener la especificación del grupo y el artefacto en él. Es por ello que no se tendrá en cuenta a la hora de confeccionar el plan de mantenimiento.
* Punto 5: Por último, también se rechazará la supresión de tabulaciones innecesarias o el acortamiento de sentencias porque su búsqueda puede llegar a ser costosa en comparación con el casi nulo beneficio como resultado. La mayor parte del código marcadas por contar con caracteres excesivos está formado por las decisiones de los bloques condicionales que construyen el método pedido dentro de la clase CuentaBancaria; y estas se ven más claramente así que desplegadas a lo largo de varias líneas.


# 5. Asignación a cada desarrollador de las tareas que suponen los cambios previstos

Los miembros de esta pareja hemos acordado repartirnos los cambios a realizar según su tipo. De esa manera, los cambios correctivos serán realizados por Enrique Albalate Prieto y los perfectivos por Álvaro García Caballero.

La asignación de las tareas a cumplir no se corresponde uno a uno con los puntos definidos en la elicitación de cambios propuestos, quedando establecidas así:
* [Punto 1 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/1) 
* [Punto 2 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/2)
* [Punto 3 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/3)
* [Puntos 4 y 5 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/4)
* [Punto 1 cambios perfectivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/5)
* [Punto 4 cambios perfectivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/6)


