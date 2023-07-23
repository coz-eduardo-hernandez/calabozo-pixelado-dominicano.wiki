
Hay cosas que usualmente no deben usarse pero en algunas situaciones pueden ser la mejor opción. No es necesario seguir lo recomendado aquí, pero el hacerlo hará más fácil trabajar con el código y es apreciado

* Evita los 'singleton' y localizadores de servicios
* Evita las clases anónimas
* Evita instanceof
* La reflexión es para cuando no hay forma de saber cuál sera la clase a usar, y para probar métodos no públicos
* Si vas a usar múltiples veces un switch para una misma variable o para un mismo tipo de clase, considera reemplazarlos por el patrón de visitante
* Si vas a usar un enum, no uses funciones en ellos, a menos de que sea para implementar el patrón de visitante o todos los enum usan las mismas funciones

## Pruebas

* Prefiere @BeforeEach sobre @BeforeAll. @BeforeAll comparte valores con todas las pruebas, lo que es especialmente importante con variables estáticas 
* Intenta no usar clases imitadas ('mocks') en las pruebas. Por ejemplo, es mejor implementar una interface con una clase vacía que usar una imitación de la interface
* Organiza las pruebas en bloques de código, siendo el primero la configuración específica para esa prueba, luego lo que vas a probar, y finalmente la evaluación siempre que puedas. A veces romper esto es necesario para hacer la prueba más fácil de entender
* Si necesitas más de cuatro pruebas, y la ruta de código de la función a probar se divide en al menos dos puntos, deberías dividir la función a probar antes de hacer las pruebas. De esa manera sólo tienes que probar cada división que hagas, no las combinaciones entre ellas. Sin embargo, si estás refactorizando código complejo vas a tener que escribir las pruebas antes de refactorizar
* Si hay algo que es imposible probar (por ejemplo, si una constante retornada es correcta) puede ser mejor modificar la clase base para que puedas probar la función, si este cambio resulta en una clase mejor diseñada. Si estás refactorizando, cambiar la clase base para poder probar algo y restaurarlo tras la refactorización también puede ser útil
