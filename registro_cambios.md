El registro de cambios es para los jugadores, por eso no incluye cambios internos

Se usa `git log --abbrev-commit <SHA1-ID de la última confirmación de la liberación anterior>..HEAD` para mostrar todos los mensajes de confirmación. git log también tiene las opciones `--author=<autor>`, `--committer=<persona que confirmó>`, `--pretty=online` y `--grep=<contenido de mensaje` que ayudan a filtrar la información

Los mensajes se organizan en las siguientes categorias:

* Mecánicas 
* Gráficas: cambios visuales
* Audio
* Menu
* Distribución
* Arreglos: errores arreglados
* Errores conocidos