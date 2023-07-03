## Git
* Si git se queja de objetos sueltos (loose objects), esto significa que hay confirmaciones que no están en una secuencia apuntadas por ninguna rama. Esto puede pasar por muchas razones, siendo una de ellas las reservas (stashes). Git usualmente los objetos sueltos tras dos semanas, pero si no estás trabajando con esas confirmaciones, puedes borrarlas para suprimir el mensaje con `git reflog expire --expire-unreachable=now --all` y luego `git gc --prune=now`

## Android Studio
* Si estás acostumbrado a usar Vim, puede agregar el complemento de IdeaVim