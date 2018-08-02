1. Bajate el repositorio y hazlo funcionar en local como se describe en el [README](https://github.com/flutter-es/website/tree/master/es_ES)

2. Solicita ser colaborador (ver como en [Wiki Home](https://github.com/flutter-es/website/wik ))

3. Elige una página que no exista en la carpeta es_ES para traducir. (cada página es un fichero .md)

4. Crea un issue [aquí](https://github.com/flutter-es/website/issues/new) con un nombre descriptivo, algo como "traducción de nombredelapagina.md"

5. Asignate la tarea en la misma página de creación del issue a la izquierda (Assignees)

6. Asigna el issue al projecto "Proyecto de traducción de flutter " en Projects, para así poder hacer el seguimiento automatizado de To Dos en [Projecto de traducción](https://github.com/flutter-es/website/projects/1)

7. Crea una rama con un nombre adecuado por ejemplo "traduccion_nombredepagina"

8. Copia el fichero que vas a traducir dentro de la carpeta es_ES y haz las modificaciones en la rama creada.

9. Haz `git push origin nombredelarama` para subir la rama con los cambios al repositorio.

10. Crea un pull request [aquí](https://github.com/flutter/website/compare/master...flutter-es:master), asegúrate de elegir en `base: master` en lugar de `base fork:flutter/website` y en `compare:` la rama que acabas de subir.
> NOTA: para que el pull request temine cerrando el issue creado agrega en la descripción del mismo close #333 (donde 333 es el numero asignado al issue)

11. Agrega el pull request al proyecto "Proyecto de traducción de flutter"

12. Solicita revisión a otros colaboradores para que les llegue una notificación
> Durante la revisión te pueden solicitar correcciones, haz commits nuevos sobre la misma rama y súbelos al repositorio para corregirlas.
13. Cuando al menos 2 colaboradores hayan aceptado los cambios, se podrá hacer merge a la rama master e integrar la traducción.

14. Es conveniente eliminar la rama creada una vez realizado el merge.

**Transcurridos unos 10 o 15 minutos Travis CI hará su magía y los cambios aparecerán publicados en nuestra web **

## [Flutter-es](https://flutter-es.firebaseapp.com/)

