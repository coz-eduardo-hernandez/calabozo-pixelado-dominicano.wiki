
Hay cosas que usualmente no deben usarse pero en algunas situaciones pueden ser la mejor opción. No es necesario seguir lo recomendado aquí, pero el hacerlo hará más fácil trabajar con el código y es apreciado

* Evita los 'singleton' y localizadores de servicios
* Evita las clases anónimas
* Intenta no usar clases imitadas ('mocks') en las pruebas. Por ejemplo, es mejor implementar una interface con una clase vacía que usar una imitación de la interface