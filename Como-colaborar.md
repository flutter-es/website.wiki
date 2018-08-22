## Configuración inicial
1.  Instálate el repositorio en local y hazlo funcionar:
    1. Asegúrate de tener [Ruby](https://www.ruby-lang.org/en/documentation/installation/) instalado; necesitas la versión 2.4.3 o superior:<br>
`ruby --version`
    1. Asegúrate de tener [Bundler](http://bundler.io/) instalado; si no se instala así:<br>
`gem install bundler`

    1. Instala todas las dependencias:<br>
`bundle install`
    * En macOS, si encuentra errores mientras se contruyen las extensiones nativas de Ruby, vea [Instalación de Nokogiri](http://www.nokogiri.org/tutorials/installing_nokogiri.html#mac_os_x) para consejos sobre solución de problemas.
    * En windows si encuentra problemas recomendamos hacer la instalación desde la consola de ubuntu integrada.

1. Instala la herramienta para servir localmente (configurar solo una vez)<br>
`npm install -g superstatic`

1. (Opcional) Si planeas hacer deploy a un proyecto firebase, instala este paquete (configurar solo una vez)<br>
`npm install -g firebase-tools`
 
1. Solicita ser colaborador (ver como en [Wiki Home](https://github.com/flutter-es/website/wiki ))

## Como traducir
1. Echa un vistazo al progreso del trabajo en https://github.com/flutter-es/website/milestones

1. Elige un issue que no esté asignado y asígnatelo,  el título del issue refleja la ubicación del archivo en inglés

1. Actualiza tu rama master `git pull` (estando en la rama master).

1. Crea una rama con el nombre del issue sustituyendo las '/' por '_', por ejemplo `git branch widgets_styling`

1. Ubícate (sino lo estás) en la rama recién creada.

1. Si has cogido un issue marcado con la etiqueta _traducción_, copia el fichero que vas a traducir dentro de la carpeta es_ES, incluido la carpeta si no está en el ráiz. (En algunos casos también tendrán assets que copiar). Si has cogido un issue marcado con la etiqueta _corrección_ se tratará de un fichero que ya existe en la carpeta es_ES. 

1. Haz las modificaciones en el fichero anterior , siempre dentro de la rama creada.

1. Haz `git commit -a -m “traducción de nombre_de_la_rama ...”`.

1. Prueba tus cambios ejecutando el sitio localmente, (comprueba también el responsive) Ejecuta solo uno de estos comandos:<br>
   * `tool/serve.sh`
   * `bundle exec jekyll serve --incremental --watch --livereload --port 4002`

1. Antes de darla por terminada, ejecuta el la validación de enlaces:<br>
`rake checklinks`

1. Haz `git push origin nombre_de_la_rama` para subir la rama con los cambios al repositorio.

1. Crea un pull request [aquí](https://github.com/flutter-es/website/compare/master...flutter-es:master), eligiendo en 
**compare: la rama que acabas de subir ,  agrega en la descripción del mismo close #333 (donde 333 es el numero asignado al issue)**, _asegúrate que estas en flutter-es/website y no en flutter/website_

1. Agrega el pull request al proyecto "Proyecto de traducción de flutter"

1. Solicita revisión al resto de colaboradores para que les llegue una notificación, durante la revisión te pueden solicitar correcciones, haz commits nuevos sobre la misma rama y súbelos al repositorio para corregirlas.

1. Cuando al menos 2 colaboradores hayan aceptado los cambios, se podrá hacer merge a la rama master e integrar la traducción.

1. Borra la rama en creada en github una vez realizado el merge.

**Transcurridos unos 10 o 15 minutos Travis CI hará su magia y los cambios aparecerán publicados en nuestra web**

> IMPORTANTE: nunca incluyas en tu rama más ficheros que los necesarios para traducir el issue elegido, tampoco hagas merge de la rama master a tu rama. Si por algún motivo tu PR da un error de build de Travis CI coméntalos por nuestros canales de la comunidad para ver que ocurre.

## [Flutter-es](https://flutter-es.firebaseapp.com/)

## Como revisar

1. Solicita ser colaborador (ver como en [Wiki Home](https://github.com/flutter-es/website/wiki ))

1. Pasaté por nuestros  [Pull Request](https://github.com/flutter-es/website/pulls) y revisa la traducción que quieras en busca de errores ortográficos o para dar una versión mas ajustada de la misma. 