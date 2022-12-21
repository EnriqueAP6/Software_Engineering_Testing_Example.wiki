# 1. Acciones perfectivas y correctivas detectadas

Tras la ejecución y consulta de los análisis generados por las herramientas PMD, FindBugs y Checkstyle, pudimos hacer una síntesis de posibles mejoras a implementar en el proyecto. Estas permiten clasificarse en correctivas (objetivo: localizar y eliminar defectos que potencialmente pueden causar fallos) o perfectivas (objetivo: mejorar o añadir funcionalidad debido a cambios en los requisitos de un producto software).

**CAMBIOS CORRECTIVOS**
1. Implementar el constructor de la clase CuentaBancaria.
1. Incorporar llaves de apertura y cierre a todos los bloques condicionales "if" (tanto en la clase CuentaBancaria como en la Cliente).
1. Eliminar la última asignación (línea 12) del método main() de la clase Main por ser causa de un **Dead store to local variable**.
1. Asignar los **números mágicos** (valores numéricos literales) a nuevas variables (tanto en la clase Main como CuentaBancaria).
1. Cambio en la asignación sucesiva sin uso intermedio de la variable "tipo" en el método pedido, devuelveTipoCuenta(), de la clase CuentaBancaria.


**CAMBIOS PERFECTIVOS**
1. Añadir documentación a todas las clases del proyecto. **RECHAZAR**
1. Emplear el modificador "final" para todos los argumentos de los setters de la clase Cliente y del constructor de la clase ExcepcionEdadNoValida (además de ciertas variables de las otras dos clases restantes, Main y CuentaBancaria). 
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

En ese caso,  los **puntos 1, 3 y 5** se pasarán por alto por los siguientes motivos:
* Punto 1: Las herramientas sugieren la documentación tanto de paquetes como de métodos y variables. Sin embargo, tras la investigación acerca de las diferentes formas que esto podía llevarse a cabo y la duda de cuál de ellas emplear para hacer desaparecer los avisos de error, pensamos que esta tarea no es viable temporalmente para el corto plazo del que disponemos antes de la entrega del proyecto.
* Punto 3: A pesar de que la realización de un renombrado del paquete al que pertenecen todas las clases es una acción trivial y veloz, consideramos apropiado mantener la especificación del grupo y el artefacto en él. Es por ello que no se tendrá en cuenta a la hora de confeccionar el plan de mantenimiento.
* Punto 5: Por último, también se rechazará la supresión de tabulaciones innecesarias o el acortamiento de sentencias porque su búsqueda puede llegar a ser costosa en comparación con el casi nulo beneficio como resultado. La mayor parte del código marcadas por contar con caracteres excesivos está formado por las decisiones de los bloques condicionales que construyen el método pedido dentro de la clase CuentaBancaria; y estas se ven más claramente así que desplegadas a lo largo de varias líneas.


# 5. Asignación a cada desarrollador de las tareas que suponen los cambios previstos

Los miembros de esta pareja hemos acordado repartirnos los cambios a realizar según su tipo. De esa manera, los **cambios correctivos serán realizados por Enrique Albalate Prieto** y los **perfectivos por Álvaro García Caballero**.

La **asignación** de las tareas a cumplir no se corresponde uno a uno con los puntos definidos en la elicitación de cambios propuestos, quedando establecidas así **(deberán cumplirse en este mismo orden)**:
* [Punto 1 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/1) 
* [Punto 2 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/2)
* [Punto 3 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/3)
* [Puntos 4 y 5 cambios correctivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/4)
* [Punto 2 cambios perfectivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/5)
* [Punto 4 cambios perfectivos](https://github.com/EnriqueAP6/-ISO2-2022-B05-P3/issues/6)

# 6. Plan de mantenimiento 

Tal como fue descrito con anterioridad, todos los cambios que deben producirse en el proyecto para completar el trabajo de mantenimiento encomendado no nos ocuparán durante demasiado tiempo. Después de comprobar las zonas del código que deberán sufrir una alteración, estimamos que no se dedicará más de 15-20 minutos a una tarea específica. Esto hace viable la idea de concluir con esta práctica en unas cuantas horas de desempeño.

Durante ese tiempo, se harán **commits** de cada uno de los cambios materializados por la persona encargada, así que los 4 primeros tendrán la autoría de Enrique Albalate Prieto y los 2 restantes de Álvaro García Caballero. Se realizarán de **forma secuencial y ordenada** para evitar posibles conflictos entre retoques. 

# 7. Aprobación del plan de mantenimiento

Teniendo en cuenta el plan expuesto y las situaciones personales de los dos integrantes de la pareja, el proceso de mantenimiento comenzará el día **21/12/2022** y concluirá esa misma fecha si las previsiones de coste temporal por tarea son acertadas.

# 8. Informe de ejecución del plan de mantenimiento

Con el objetivo de cumplir con el plan de forma controlada, se creará una **rama del repositorio denominada "Mantenimiento"** a partir del proyecto testeado previamente. Además, desde ella nacerán **otras 6 ramas** que servirán para añadir los conjuntos de cambios representados en los respectivos **issues** asignados (llevarán el número de issue determinado). 

# 9. Valoración del resultado de los cambios


# 10. Comparativa entre el estado inicial y final