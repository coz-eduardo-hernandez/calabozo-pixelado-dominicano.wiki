
* The source filename is the name of its top-level class, plus .java
* One top-level class per file
* 4 space indentation
* 120 character line limit, except for package and import statements which are limitless
* 

* Copyright information at the top
* No wildcard imports
* Class and interface names use camelcase
* Functions use camelcase with the first letter as lowercase

* Encapsulación (miembros privados)
* Use Underscores in Numeric Literals
* Using Enhanced For Loops Instead of For Loops with a Counter
* A method is marked with the @Override annotation whenever it is legal, except if

## Diferentes con las convenciones
Aunque Oracle tiene [convenciones](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) usadas casi universalmente, hay ciertas cosas que prefiero sobre esas convenciones

* _ al final del nombre de las variables y funciones privadas
Razón: convencionalmente en Java se evitan los guiones bajos para que los nombres sean más cortos, sin embargo es más importante saber rápidamente si una variable pudo ser modificada por una clase base

* Los nombres de las variables están en minúscula, separando las palabras con un guión bajo '_'
Razón: convencionalmente en Java se evitan los guiones bajos para que los nombres sean más cortos, pero es frecuente que una variable y una función tengan un nombre con las mismas palabras. Esto evita usar la variable cuando se quiere la función si se olvidan los paréntesis. Además, al diferenciarlos tan aparentemente la mente permite entender más rapidamente el código que se lee

https://betterprogramming.pub/useful-tips-for-naming-your-variables-8139cc8d44b5
