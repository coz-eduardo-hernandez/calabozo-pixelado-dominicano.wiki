Hay al menos tres ramas: upstream, master y working_coz
* **master** es la que debe usarse como base para el desarrollo y las liberaciones. El historial nunca se reescribe, así que nunca se usa `git push --force` a esta rama
* **upstream** representa la confirmación de Shattered Pixel Dungeon en la que master se basa. Sólo cambia para sincronizarse con el origen cuando se va a actualizar la rama 'master'
* **working_coz** es una rama de desarrollo. Es pública para que otros puedan ver en que se está trabajando, pero no se debe basar más trabajo en esta. El historial de confirmaciones se reescribira frecuentemente

Eres bienvenido a crear tus propias ramas de desarrollo en este repositorio, hacerla pública, y empujar los cambios con frecuencia. De esta manera se puede evitar trabajar en la misma tarea y se puede dar retroalimentacióno temprana. Los cambios pueden después unirse a la rama 'master'

## Actualizando la rama 'master' de CPD desde SPD
Está planeado hacerse antes de cada liberación, aunque puede que lo haga una vez cada dos semanas, para que no haya cambios en el origen que duren más de ese tiempo sin unirse

1. Sincroniza tu rama local 'upstream' con la rama 'master' remota de SPD
2. Cambia a la rama 'master'y hala con `git merge --squash upstream` la rama local 'upstream' a la rama 'master'. Si anticipas muchos conflictos, es mejor unir las confirmaciones una a la vez y usar 'git rebase --interactive <primera confirmación unida>^' y aplastarlas ('squash'). La confirmación creada debe tener el mensaje "sync: unión de rama 'upstream' hasta la confirmación \<identificación SHA-1 de siete dígitos>"
3. Corre las pruebas unitarias (si hay alguna). Otros tipos de pruebas puede que se agregen en el futuro
4. Arregla cualquier problema encontrado por las pruebas
5. Empuja las ramas 'upstream' y 'master' locales las remotas
6. Si hay algún problema con las pruebas mismas, no el código funcional, arreglalas y envía los arreglos a la rama 'master' remota

### Procesos comunes de unión

Hay partes de SPD con los que se siempre se hace el mismo proceso:
* Los archivos en core/src/main/java/com/coz/calabozopixeladodominicano/ui/changelist es una lista de cambios de SPD. Por eso, no son directamente aplicables a este projecto, si no que es mejor agregar la lista de cambios manualmente
* Los cambios que tengan que ver con talentos no son aplicables
* Los cambios que tengan que ver con noticias no son aplicables

## Actualizando tu rama local de desarrollo desde 'master'
Idealmente tu rama de desarrollo no tiene cambios no confirmados. Si los tiene, tendrás que esconder los cambios y arreglar los problemas de unión al momento de revelarlos

1. Hala la rama 'master' remota a la rama 'master' local
2. Esconde los cambios locales de la rama de desarrollo
3. Usa la rama 'master' local como la nueva base de la rama de desarrollo. Arregla los conflictos manualmente como sea necesario
4. Corre las pruebas automatizadas disponibles
5. Arregla los problemas encontrados por las pruebas
6. Revela los cambios escondidos y arregla los conflictos manualmente como sea necesario
