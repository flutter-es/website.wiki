## Como traductor
1.  Instálate el repositorio en local y hazlo funcionar:
    1. Asegúrate de tener [Ruby](https://www.ruby-lang.org/en/documentation/installation/) instalado; necesitas la versión 2.4.3 o superior:<br>
    1. Asegúrate de tener [Bundler](http://bundler.io/) instalado; si no se instala así:<br>
`gem install bundler`
`ruby --version`
    1. Instala todas las dependencias:<br>
`bundle install`
    * En macOS, si encuentra errores mientras se contruyen las extensiones nativas de Ruby, vea [Instalación de Nokogiri](http://www.nokogiri.org/tutorials/installing_nokogiri.html#mac_os_x) para consejos sobre solución de problemas.
    * En windows si encuentra problemas recomendamos hacer la instalación desde la consola de ubuntu integrada.
1. Solicita ser colaborador (ver como en [Wiki Home](https://github.com/flutter-es/website/wiki ))

1. Elige una página que no exista en la carpeta es_ES para traducir. (cada página es un fichero .md)

1. Crea un issue [aquí](https://github.com/flutter-es/website/issues/new) con un nombre descriptivo, algo como "traducción de nombredelapagina.md"

1. Asígnate la tarea en la misma página de creación del issue a la izquierda (Assignees)

1. Asigna el issue al proyecto "Proyecto de traducción de flutter " en Projects, para así poder hacer el seguimiento automatizado de To Dos en [Proyecto de traducción](https://github.com/flutter-es/website/projects/1)

1. Actualiza tu rama master `git pull` estando en la rama master.

1. Crea una rama con un nombre adecuado `git branch traducción_nombredepagina`

1. Copia el fichero que vas a traducir dentro de la carpeta es_ES y haz las modificaciones en la rama creada.

1. Prueba tus cambios ejecutando el sitio localmente:<br>
`bundle exec jekyll serve` (o `jekyll serve -w --force_polling`)

1. Antes de enviarlo, ejecuta el enlace de validación:<br>
`rake checklinks`

1. Haz `git commit -a -m “descripción de los cambios”`.

1. Haz `git push origin nombredelarama` para subir la rama con los cambios al repositorio.

1. Crea un pull request [aquí](https://github.com/flutter/website/compare/master...flutter-es:master), asegúrate de elegir en `base: master` en lugar de `base fork:flutter/website` y en `compare:` la rama que acabas de subir. **NOTA: para que el pull request temine cerrando el issue creado agrega en la descripción del mismo close #333 (donde 333 es el numero asignado al issue)**

1. Agrega el pull request al proyecto "Proyecto de traducción de flutter"

1. Solicita revisión a otros colaboradores para que les llegue una notificación, durante la revisión te pueden solicitar correcciones, haz commits nuevos sobre la misma rama y súbelos al repositorio para corregirlas.

1. Cuando al menos 2 colaboradores hayan aceptado los cambios, se podrá hacer merge a la rama master e integrar la traducción.

1. Es conveniente eliminar la rama creada una vez realizado el merge.

**Transcurridos unos 10 o 15 minutos Travis CI hará su magia y los cambios aparecerán publicados en nuestra web**

## [Flutter-es](https://flutter-es.firebaseapp.com/)

## Como revisor

1. Solicita ser colaborador (ver como en [Wiki Home](https://github.com/flutter-es/website/wiki ))

1. Pasaté por nuestros  [Pull Request](https://github.com/flutter-es/website/pulls) y revisa la traducción que quieras en busca de errores ortográficos o para dar una versión mas ajustada de la misma. 