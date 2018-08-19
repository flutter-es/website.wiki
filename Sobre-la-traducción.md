Algunos consejos para una mejor traducción 

* Usa un español neutro, evita usar localismos

* Trata al lector de tú. Ejemplo: _Flutter lets you reuse your ..._ => Flutter te permite reutilizar tu ... 

* Instala en tu editor algún plugin de verificación ortográfica en español 

* No traduzcas términos que pertenezcan al SDK de Flutter; Row, Column, ...

* **Manejo de Anclas**. Cuando se presente un enlace con la marca de ancla `".../#cualquier_texto"`, se debe cambiar el texto del enlace por su correspondiente en español, así por ejemplo: 
   `[Handling Gestures](/cookbook/#handling-gestures)` ,
al traducirlo se debe cambiar el ancla de acuerdo con el nombre que aparece en el índice (Cookbook), que para el ejemplo es "Manejando Gestos", quedando así: 
   `[Manejando Gestos](/cookbook/#manejando-gestos)`.<br><br>
Debido a que el índice dice "Manejando Gestos", el ancla se convierte en: "manejando-gestos" (letra minúscula y guión para espacios en blanco).  Al probar el ancla dando clic en el enlace, lo redirige hacia la página índice y se ubica directamente en el título "Manejando Gestos" del Cookbook.

* Listado de 'jerga' informática, como regla general _no traduciremos_ aquellos términos que usamos tal cúal cuando conversamos en español.

Término| Traducción | Observaciones
--- | --- | ---
*Scroll ó Scrolling* | _no traducir_ 
*Tap* | _no traducir_ | Si está dentro de una frase como "... tap the button ...", es aceptable traducirlo como  "... pulsa el botón ..."
*release* | _no traducir_
*Hot reload* | _no traducir_
*Widget* | _no traducir_
*Material Design* | _no traducir_
*framework* | _no traducir_
*environment* | _entorno de desarrollo_ | en el contexto de configuración del mismo
*features* | _funcionalidades_
*layout* | _no traducir_
*stateful* | _no traducir_
*app* | _aplicación_ | Es válido usar app también.
*UI* | _Interfaz de usuario_ | Es válido dejarlo como UI sobre todo cuando no hacerlo provoque títulos demasiado largos
*standard* | _no traducir_ | Cuando hace referencia al tipo de animación
*hero* | _no traducir_ | Cuando hace referencia al tipo de animación
*staggered* | _no traducir_ | Cuando hace referencia al tipo de animación
*debug* | _depurar_
*cookbook* | _no traducir_ | Es el nombre de un apartado completo de la web y de uso común
*recipes* | _recetas_ | En las páginas dentro de cookbook

**Esta lista se irá actualizando y aumentando periódicamente**



