Mantener las nuevas capacidades de Shattered Pixel Dungeon (SPD) a una bifurcación con muchos cambios no es trivial. Por eso más que un proceso de unir los cambios desde SPD es un proceso de portabilidad desde SPD

Hay al menos tres ramas: upstream, master y working_coz
* master es la que debe usarse como base para el desarrollo y las liberaciones. El historial nunca se reescribe, así que no se usa git rebase, squash o cherry-pick
* upstream representa la confirmación de Shattered Pixel Dungeon en la que master se basa. Sólo cambia para sincronizarse con el origen
* working_coz es una rama de desarrollo. Es pública para que otros puedan ver en que se está trabajando, pero no se debe basar más trabajo en esta. El historial de confirmaciones se reescribira frecuentemente

Eres bienvenido a crear tus propias ramas de desarrollo en este repositorio, hacerla pública, y empujar los cambios con frecuencia. De esta manera se puede evitar trabajar en la misma tarea y se puede dar retroalimentacióno temprana. Los cambios pueden después unirse a la rama 'master'

## Monitorizando cambios
* Planeado hacerse una vez cada dos semanas, para que no haya cambios en el origen que duren más de ese tiempo sin unirse
1. Sincroniza la rama remota 'upstream' con el origen

## Actualizando la rama 'master' desde 'upstream'

* Planeado hacerse tras sincronizar 'upstream' con el origen, tomará como mínimo dos días

1. Hala de la rama remota 'upstream' a tu rama local 'upstream'
2. Hala la rama local 'upstream' a la rama 'master'. Esto creará una confirmación de unión, que debe tener el mensaje "sync: unión de rama 'upstream' hasta la confirmación \<identificación SHA-1 de site dígitos>
3. Corre las pruebas unitarias (si hay alguna). Otros tipos de pruebas puede que se agregen en el futuro
4. Arregla cualquier problema encontrado por las pruebas
5. Empuja la rama 'master' local a la remota
6. Si hay algún problema con las pruebas mismas, no el código funcional, arreglalas y envía los arreglos a la rama remota

### Procesos comunes de unión

Hay partes de SPD con los que se siempre se hace el mismo proceso:
* Los archivos en core/src/main/java/com/coz/calabozopixeladodominicano/ui/changelist es una lista de cambios de SPD. Por eso, no son directamente aplicables a este projecto, si no que es mejor agregar la lista de cambios manualmente
* Los cambios que tengan que ver con talentos no son aplicables
* Los cambios que tengan que ver con noticias no son aplicables

## Actualizando tu rama local de desarrollo desde 'master'
* Idealmente tu rama de desarrollo no tiene cambios no confirmados. Si los tiene, tendrás que esconder los cambios y arreglar los problemas de unión al momento de revelarlos

1. Hala la rama 'master' remota a la rama 'master' local
2. Esconde los cambios locales de la rama de desarrollo
3. Usa la rama 'master' local como la nueva base de la rama de desarrollo. Arregla los conflictos manualmente como sea necesario
4. Corre las pruebas automatizadas disponibles
5. Arregla los problemas encontrados por las pruebas
6. Revela los cambios escondidos y arregla los conflictos manualmente como sea necesario
