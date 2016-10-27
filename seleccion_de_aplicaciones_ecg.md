##### <a href="" id="introduccion">Introducción</a>

La inclusión de aplicaciones en Guadalinex viene dada por los siguientes criterios:

-   Orientación al usuario no técnico, sin capacidades especiales, que simplemente quiere usar el ordenador

-   Repetición de funcionalidades. Una sola aplicación para cada funcionalidad

-   Preferencias por aplicaciones que usen los frameworks y librerías incluidos

-   Estabilidad

-   Traduccion al español

##### <a href="" id="sugerencias_y_comentarios">Sugerencias y comentarios</a>

\* Los criterios para incluir de serie una aplicación deben ser:

-   Para el CD: lo imprescindible, visores para todos los tipos de fichero

-   Para el DVD: aplicaciones varias y visores/editores simples

-   Para suplementos: editores complejos para expertos

\* Comprobar la manera de usar el Software Center de Ubuntu, para incluir nuestras propias selecciones

-   Lote de software científico-técnico (aplicaciones para usuarios en carreras técnicas)(maxima, qtiplot,octave,LaTeX,QCAD, etc)

-   Paquete Las PYMES (Contalinex, Facturlines, Recilinex ,Nominalinex, etc ) (hay que valorar el esfuerzo de empaquetado)

-   Gestor de fotos gthumb o viewnior (supersimple) y en lugar de f-spot.

-   Edición de video: ¿pitivi, openshot, cinelerra? De base hay que elegir algo simple que permita cortar un video y quizás convertirlo a otro formato. Cinelerra sería como el Gimp, interesante, pero demasiado avanzado. Openshot y pitivi son los más sencillos, la diferencia está en que pitivi utiliza gstreamer y openshot usa mlt (un framework de edición de video).

-   Mistelix (autoría sencilla de dvds)

-   vmlc

-   Amsn y pidgin. Si pidgin incluye las funcionalidades de Amsn, se podría eliminar éste.

-   amsn es muy parecido al típico messenger. La transición de uno a otro es sencilla

-   emesene?

-   gwibber, para la gestión de facebook, twitter, … . Redes sociales.

\* Accesibilidad

-   Eviacam <a href="http://sourceforge.net/projects/eviacam/" class="uri" class="urlextern" title="http://sourceforge.net/projects/eviacam/">http://sourceforge.net/projects/eviacam/</a>

-   Rainlendar (calendario en el Escritorio) (<a href="http://www.rainlendar.net/cms/index.php" class="uri" class="urlextern" title="http://www.rainlendar.net/cms/index.php">http://www.rainlendar.net/cms/index.php</a> )

\* Sobre la sugerencia “fsck al apagar el equipo”, un fsck al apagar no tiene sentido ni validez. La razón de hacerla al principio es detectar los posibles fallos del sistema de archivos antes de montar las particiones. Además, a nadie le gusta esperar por algo que no ha pedido: Si quiero apagar, quiero apagar, no esperar a que acabe el fsck. Por la misma razón, cuando quiero usar el ordenador, quiero usarlo, no esperar a que termine un chequeo que suele ser innecesario (en sistemas ext4). El único inconveniente es que si montas un FS inconsistente y trabajas con él, te lo cargar con mucha probabilidad. Eso si que es algo que no quiere el usuario.Abogo por recetas que permitan al usuario cambiarlo si lo estima necesario y prudente.→ Pero gráficamente, porque ahora la opción es mediante terminal instalando una pequeña aplicación. También está la opción de hacerlo a gusto del consumidor, que de la opción de escoger cuándo se desea activar o bien se desactive, porque ya con ext4. Si no al menos información al usuario a la hora de arrancar el PC de que se esta llevando a cabo dicho chequeo.Tipo barra de progreso con comentario. Otro comportamiento podría ser eliminar los fsck innecesarios. Cuando el sistema requiera inevitablemente un fsck que lo haga (y que se muestre bien clarito en pantalla que se está llevando a cabo ahora mismo, y que evidentemente es crucial). Estudiar tunefs (revisar man tunefs )

-   Cambiar el sistema de copias de seguridad backintime. Mirar el sistema que utiliza la distro de Guadalinfo para copias de seguridad.

-   Mantener F-spot.

-   Firefox actualmente es el único navegador que podemos incluir, que se certifica para aplicaciones de gobierno electrónico (@firma, dni)

-   Juanto con todo lo necesario para @firma (garantizando que no se rompe con actualizaciones de Ffox ni java).

-   Incluir chromium en los repos de Guadalinex?

\* Compartir archivos en red local

-   Meiga

\* Juegos

-   calidad ante cantidad (ubuntu esta reduciendo el numero de juegos)

-   gbrainy

-   frozen bubble

-   cliente de GenteGuada

-   rentoy (juego de cartas Andaluz)

-   FroyenBubble z LBreakout2

-   Planet penguin racer

-   Numpty Physics

\* Herramientas para la gestión de ebooks

-   Calibre (<a href="http://calibre-ebook.com/" class="uri" class="urlextern" title="http://calibre-ebook.com/">http://calibre-ebook.com/</a>)

    -   muchas referencias ( y buenas) a calibre en el foro

-   Tellico (algo pasado)

\* Mapas mentales

-   vym

-   freemind

-   Xmind (pesa mucho) (<a href="http://www.xmind.net" class="uri" class="urlextern" title="http://www.xmind.net">http://www.xmind.net</a>)

-   Labyrinth (gnome)

\* wiican <a href="https://launchpad.net/wiican" class="uri" class="urlextern" title="https://launchpad.net/wiican">https://launchpad.net/wiican</a>

\* Editor de correo: valorar Evolution vs Thunderbird (estabilidad, multiplataforma, integración)

\* Moviles

-   Incluir Blueman (<a href="http://blueman-project.org/" class="uri" class="urlextern" title="http://blueman-project.org/">http://blueman-project.org/</a>) para la conectividad de dispositivos bluetooth.

-   bt

-   Sincronicación y copia de agenda: wammu, gnokii, conduit (?), gnome-phone-manager

\* Valorar Specto, notificador de cambios en web, imágenes, rss <a href="http://specto.sourceforge.net/" class="uri" class="urlextern" title="http://specto.sourceforge.net/">http://specto.sourceforge.net/</a>

\* Colecciones

-   GCstar

\* VirtualBox ose

-   usuario objetivo? No esta claro que sea una funcionalidad básica

-   ya está en los repos

\* Utilidades de línea de comandos

-   photorec (aplicacion terminal para recuperar archivos borrados accidentalmente)

-   vim, joe …

\* Hardinfo

-   informes del sistema

\* Estudiar gnome-do por defecto (yo lo incluiría en la discusión en Aspecto, Gráficos y Documentación)

\* Reproductores de audio

-   Audacious

-   Banshee

-   Incluir utilidades: pavucontrol

\* Comprobar si se puede reproducir videos de youtube de serie con vlc y greasemonkey.

\* Herramientas scanner

-   ocrfeeder + motor gocr (evaluar los motores disponibles)

    -   Guadalinfo lo tiene empaquetado e incluyen los 3 motores disponibles: tesseract, gocr y ocrad, ya que cada uno de ellos hace mejor un tipo de cosas.

\* Gloobus para visualizar ficheros rápidamente.

-   Probar rendimiento en un pc normal, ultraportatil…

\* Herramientas 2.0 para publicar en Facebook, Twitter, Blogger…

-   Gwibber

-   BloGTK

\* ¿Cómo hacer llegar las aplicaciones no conocidas a los usuarios? Popularizar aplicaciones

-   No intrusivo

-   Mostrar una aplicación, funcionalidad y un pequeño párrafo con la descripción

-   Mensaje del día, sugerencias,

-   Debe poder eliminarse una vez ya no me interese la información

-   Applet de panel tipo pececito con fortune de tips asociado

-   Tanto para aplicaciones conocidas como para funcionalidades menos conocidas de aplicaciones incluidas

\* Extensiones de nautilus

-   No hay que pasarse ya que consumen gran cantidad de recursos

-   deben ser selectivas, es decir, por tipo de fichero, aplicación


