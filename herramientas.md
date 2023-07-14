## Git
* Si git se queja de objetos sueltos (loose objects), esto significa que hay confirmaciones que no están en una secuencia apuntadas por ninguna rama. Esto puede pasar por muchas razones, siendo una de ellas las reservas (stashes). Git usualmente los objetos sueltos tras dos semanas, pero si no estás trabajando con esas confirmaciones, puedes borrarlas para suprimir el mensaje con `git reflog expire --expire-unreachable=now --all` y luego `git gc --prune=now`
* Si hay conflictos durante un 'rebase', después de resolverlos puedes usar `git rebase --continue` para seguir adelante o `git rebase --abort` para cancelar
* Si marcaste un archivo en conflicto como resuelto por error, `git checkout -m <nombre de archivo>`restaura el conflicto
* Si usas `git config --global diff.algorithm patience` las comparaciones serán más lentas (aprox. 30%) pero serán mejores. También está `--indent-heuristic` pero está activada por defecto
* Puedes usar `git config merge.conflictstyle diff3` para obtener el contexto durante los conflictos

## Android Studio
* Si estás acostumbrado a usar Vim, puede agregar el complemento de IdeaVim
* Si agregas un nuevo directorio y no aparece en el proyecto, necesitas seleccionar File -> Invalidate Caches... -> Invalidate and Restart. Esto borrará la estructura del proyecto, reiniciará Android Studio, y regenerará la estructura
* assert está deshabilitado en dispositivos físicos Android, excepto en emuladores así que para probar el programa es recomendado que uses una plataforma de escritorio o un dispositivo emulado
* Si ya has descargado todas las dependencias de construcción (lo que debe hacer pasado si compilaste exitosamente) puedes deshabilitar que Gradle revise si hay alguna dependencia que descargar en View -> Tool Windows -> Gradle y presionando el ícono correspondiente. Para construcciones incrementales esto puede acelerar la compilación en más de un 50%

## Vim diff
* Puedes usar vim para comparar y unir código con `git config --global diff.tool vimdiff` y `git config --global merge.tool vimdiff`
* Para invocar esta herramienta usa `git mergetool .` en el directorio superior
* Puede ser que quieras deshabilitar los respaldos de los conflictos con `git config --global mergetool.keepBackup false`. Alternativamente, al terminar de resolver los conflictos puedes eliminar todos los archivos que no son parte del repositorio con `git clean -f` 
* Puedes usar el algoritmo 'patience' y la heurística de indentación con `set diffopt+=algorithm:patience,indent-heuristic`