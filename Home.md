# JavaDoc
***
## Descripción
* Javadoc es una utilidad para la generación de documentación de APIs en formato HTML a partir de código fuente Java
* La mayoria de los IDE´s usan Javadoc para generar documentacion de manera automatica de las clases que tienen sus programas.
* En pocas palabras solo basta con la ejecución de unos comando y la documentación de nuestro codigo se generaria automaticamenet.

***

## Indicadores de JavaDoc
* **@author nombreDelAutor.**

Indica quién escribió el código al que se refiere el comentario. Si son varias personas se escriben los nombres separados por comas o se repite el indicador, según se prefiera. Es normal incluir este indicador en el comentario de la clase y no repetirlo para cada método, a no ser que algún método haya sido escrito por otra persona. 

* **@version númeroVersión.**

Si se quiere indicar la versión. Normalmente se usa para clases, pero en ocasiones también para métodos. 

* **@param nombreParámetro.**

Para describir un parámetro de un método. 

* **@return.**

Describe el valor de salida de un método. 

* **@see nombre.**

Cuando el trozo de código comentado se encuentra relacionada con otra clase o método, cuyo nombre se indica en nombre.

* **@throws nombreClaseExcepción.**

Cuando un método puede lanzar una excepción ("romperse" si se da alguna circunstancia) se indica así. 

* **@deprecated.**

Indica que el método (es más raro encontrarlos para una clase) ya no se usa y se ha sustituido por otro.

* **@exception.**

Es la excepción que se puede llegar a generar. Es un sinónimo para @exception.
