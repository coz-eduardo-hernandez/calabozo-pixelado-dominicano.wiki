## Convenciones
Estas son instrucciones que muchos programadores de Java usan:

### Generales
En general sigue las [convenciones de Oracle](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)

También el [estándar del código seguro para Java](https://wiki.sei.cmu.edu/confluence/display/java/SEI+CERT+Oracle+Coding+Standard+for+Java) tiene muchas recomendaciones aplicables en general, a pesar de ser dirigido a otro público

* El nombre del archivo de código fuente es el nombre de su clase de nivel superior, más .java
* Indentación de 4 espacios
* Límite de 120 caracteres por línea, excepto para declaraciones de package e import que no tienen límite
* Usa StringBuffer en vez de concatenar texto
* Enum > grupos de constantes
* toArray > elementAt

### Encabezados
* Copyright information at the top
* No wildcard imports

### Clases
* Una sola clase superior por archivo
* Class and interface names use camelcase
* Functions use camelcase with the first letter as lowercase
* Usa clases finales siempre que puedas
* Documenta usando Javadoc todas las clases
* Describe la clase diciendo que es la clase (que representa)
* Para referirte a una instancia de la clase, usa 'this

### Variables
* Agrupa las variables según si son estáticas o de la instancia, en ese orden
* Sub-agrupa las variables según el acceso en públicas, protegidas, paquete (sin modificador) y privadas, en ese orden
* Usa variables finales siempre que puedas
* Sólo las variables finales estáticas de tipos primitivos pueden ser públicas
* Las variables finales estáticas se escriben en palabras mayúscula separadas por guiones bajos
* Use Underscores in Numeric Literals
* Si tienes un grupo de constantes del mismo tipo, usa un enum
* Si tienes un grupo de constantes relacionadas pero de tipos diferentes, encapsúlalas dentro de una clase final, con acceso limitado al paquete si es posible
* Cololario de lo dicho arriba: no uses interfaces o clases abstractas para guardar constantes

### Funciones
* Los constructores son las primeras funciones
* Luego del constructor, agrupa las funciones según su relación entre ellas. Su acceso o si son estáticas es irrelevante
* Cada función debe hacer una sola cosa
* Funciones get/set usan el nombre de la variable correspondiente
* A method is marked with the @Override annotation whenever it is legal, except if?
* Documenta con javadoc los métodos públicos, y métodos protegidos
* No es necesario documentar las funciones de acceso (getter, setter) puras, ni main()
* Los métodos privados pueden tener comentarios, pero no es requerido
* La primera línea de javadoc empieza con un verbo, y es un resumen del resultado de la función
* Describe la función diciendo que hace, no como ni por qué
* Documenta los efectos colaterales
* Documenta detalles de la implementación que no son iguales que la descripción
* En javadoc usa @param para todos los argumentos
* En javadoc usa @return excepto con constructores
* En javadoc usa @throws para todas las excepciones
* En javadoc, el orden es @param, @return, @throws
* En javadoc coloca una línea vacía entre los grupos de @param, @return y @throws
* En javadoc @param debe tener dos espacios tras el nombre de la variable
* En javadoc @param debe documentar que ocurre si se pasan diferentes valores, incluyendo null. Es aceptable decir que la función no maneja null
* En javadoc @returns debe describir el tipo de la variable, y si es un objeto o clase, mencionarla

### Instrucciones
* Using Enhanced For Loops Instead of For Loops with a Counter a menos de que enlentezca al programa
* Patrón de visitante > switch
* Usa break en el último caso de una declaración switch

### Comentarios
* Usa tercera persona en los comentarios
* Usa un asterisco al principio de cada línea en un comentario de Javadoc
* La primera línea de javadoc es un párrafo separado
* No uses @link en la primera línea de javadoc, si no @code
* A partir de la segunda línea, usa @link para la primera vez que te refieres a una clase o método. Usa @code para las referencias subsecuentes
* No uses @code para null, true o false
* Una línea por oración
* Entre párrafos, coloca una línea con <p>
* No uses @author, @version, @since, @see, o @deprecated
* No es necesario documentar los paquetes
* No es necesario documentar las pruebas

### Pruebas
Las reglas anteriores son más flexibles para las pruebas. Lo importante es que las pruebas revisen todos los effectos de (casi) todas las rutas de código en condiciones parecidas a cuando el programa corre

* No intentes probar interfaces, ni clases abstractas
* Si una clase tiene un solo constructor, no lo pruebes directamente
* El nombre de la prueba debe reflejar lo que se prueba y el resultado esperado. A veces una sola palabra puede reflejar ambos
* No bases el nombre de la prueba en el nombre de la función a probar. Lo importante es qué hace la función como interface, no implementación. Si el nombre de la función a probar dice que hace, entonces está bien usar el mismo nombre
* Está permitido usar guión bajo '_' en los nombres de las pruebas
* Examina una sola función por prueba
* Examina una sola ruta de código por prueba
* Es adecuado probar sólo uno de los "getters" y los "setters" por cada variable, ya que para probar uno es necesario utilizar el otro
* No tienes que probar todos los efectos secundarios, pero prueba al menos uno
* No repliques la lógica de la función a probar para el resultado esperado. Usa un valor fijo
* Para las pruebas, usa org.junit.jupiter.api.Assertions.* no la palabra clave assert. En dispositivos físicos Android assert está deshabilitado

I would add that, whatever your documentation guidelines, they should be described in the Javadoc of package-info.java at the highest appropriate level in the project, or in overview.html

## Estilo diferente a lo convencional
Aunque Oracle tiene [convenciones](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) usadas casi universalmente, hay ciertas cosas que prefiero sobre esas convenciones

* usa guión bajo '_' al final del nombre de las variables y funciones privadas

Razón: convencionalmente en Java se evitan los guiones bajos para que los nombres sean más cortos, sin embargo es más importante distinguir al instante si una variable pudo ser modificada por una clase base. Aunque los ambientes integrados de desarrollo permiten ver el nivel de acceso de una variable en segundos, es más eficiente no tener que buscar esa información. También, aunque limitar las variables públicas a finales estáticas se elimina el riesgo de usar variables que deben ser privadas como públicas, no se elimina el riesgo de que una clase base haya modificado una variable protegida; en realidad lo importante no es saber que variables son privadas, sino cuáles son protegidas, lo cual se sabe por eliminación si se diferencian las variables pública y las privadas, pero las privadas se usan en menos código así que son un mejor candidato al sufijo

* Los nombres de las variables están en minúscula, separando las palabras con un guión bajo '_'

Razón: convencionalmente en Java se evitan los guiones bajos para que los nombres sean más cortos, pero es frecuente que una variable y una función tengan un nombre con las mismas palabras. Esto evita usar la variable cuando se quiere la función si se olvidan los paréntesis. Además, al diferenciarlos tan aparentemente la mente permite entender más rapidamente el código que se lee

* Si no usas el patrón de visitante, no uses funciones en los enum

Razón: aunque los valores enumerados tienen la ventaja de asegurar que una variable nunca tendra un valor inesperado, cuando se les agregan funciones hay que hacerlo en la misma declaración del enum. No es posible separar los valores enumerados en diferentes archivos, y además de por sí ya hay un nivel de identación. Usar funciones en un enum no permite separar los datos (valores enumerados) de la conducta, ni usar clases abstractas como interface. Es mejor poner los valores enumerados en una clase final en su propio archivo, y de ser posible con acceso limitado a su paquete

https://betterprogramming.pub/useful-tips-for-naming-your-variables-8139cc8d44b5
