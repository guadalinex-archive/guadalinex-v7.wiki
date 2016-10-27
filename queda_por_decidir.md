<a href="" id="de_alpha_a_beta">De Alpha a Beta</a>
===================================================

\* ¿Dejamos ubuntu software Center o volvemos a *añadir o quitar*. En caso de dejar USC hacemos branding?

-   “Añadir o quitar”, era gnome-app-install, el cual ya no está disponible en Lucid. Este además, era el instalador de suplementos.

-   Para esta versión no vamos a incluir Software Center. Tenemos que estudiar la viabilidad futura, ya que gnome-app-install no está siendo mantenido.

<!-- -->

-   Revisar texto de la primera pantalla que sale al arrancar el live, la que te permite lanzar el instalador o el sistema live

<!-- -->

-   Campo maintainer en los paquetes ponía “Junta de Andalucia grupo-sadesi@guadalinex.org”. Se cambia a “Guadalinex Team packmaster@guadalinex.org”

<!-- -->

-   Justificación: Junta de Andalucia es la propietaria y por ello aparece en el archivo copyright. El equipo guadalinex es el que se encarga de realizar las modificaciones del paquete, por ello aparece en mantainers. La dirección debe ser local para poder modificarla sin depender de Launchpad.

<!-- -->

-   El driver del chip Broadcom de wifi no estaba incluido. Hay dos drivers, uno libre y otro privativo, que se descargan desde el repositorio de Lucid. El libre se ha probado y no funciona correctamente. Incluremos el driver propietario, comprobado que se permite su redistribución.

<!-- -->

-   No aparecen los términos montar o desmontar → Si es usb “Extraer unidad de forma segura” o “Expulsar” si es un cd. En nuestro caso en el mount systray aparece control de dispositivos extraibles ya que dependiendo de la configuración de las propiedades cuando se pulsa sobre uno extrae o explora. Revisar Mount Systray.

<!-- -->

-   Añadir nautilus-fontinstall

<!-- -->

-   Inconvenientes técnicos al incluir el dock inferior (Cairo). Para pasar de un tema a otro habría que quitar el panel y poner el dock o viceversa. Esto requiere un desarrollo. Se ha incluido el dock y se hará una receta.

<!-- -->

-   xournal no tiene traducciones, solo aparece en ingles. Lo metemos? Candidato para suplementos?

    -   Ha sido traducido recientemente. Añadimos la traducción.

<!-- -->

-   Evaluar el nombre del desktop para gwibber, de momento le asignamos “Redes Sociales (gwibber)”, ~~además hay que estudiar que en la nueva versión de gwibber se le añade otro desktop (Sistema-Preferencias)~~

<!-- -->

-   ~~El gestor de arranque/parada de servicios venia incluido en gnome-system-tools que ha desaparecido. Se propone <a href="http://gtk-apps.org/content/show.php?content=114727" class="uri" class="urlextern" title="http://gtk-apps.org/content/show.php?content=114727">http://gtk-apps.org/content/show.php?content=114727</a> como sustituto~~ Añadimos “Boot Up Manager” para cubrir esta funcionalidad.

<!-- -->

-   Nombre de menu para el pdf mod. Actualmente tiene: propiedades de ficheros pdf

<!-- -->

-   Lista definitiva de apps y juegos

<!-- -->

-   GDM

    -   fanfarrias correctamente

<!-- -->

-   Comprobar el diálogo de primer arranque. Sale antes de que el escritorio esté listo.

<!-- -->

-   Entrada de menu para Mistelix

<!-- -->

-   Lanzadores del panel superior → se suprimen

-   Que descripcion le ponemos al dock. Aparece en aplicaciones al inicio. → Barra de iconos animada (Cairo)

-   ¿Orígenes de software?–&gt; Eliminar del menú. Esta funcionalidad la provee watermain

-   Screensaver behaviour.–&gt; Aumentar el tiempo.

-   Instalador:

    -   Repasar slide-show

    -   Pantalla de particionamiento. Comprobar como se instala en un netbook → Funciona correctamente en 8'9 pulgadas o superior.

    -   Atención: donde pone CDs debe poner “discos”

<!-- -->

-   Manual → Documentar la automatización de la captura del Wiki a HTML estático.

<!-- -->

-   ¿Tiramos del repo actualizado o del congelado? –&gt; Tiramos de las actualizaciones. Existe el factor de riesgo que las actualiaciones rompan algo que ya funcionaba.

-   Botón rojo con fondo transparente.

-   Aplicaciones que irán a los <a href="./suplementos" class="wikilink1" title="suplementos">suplementos</a>

-   xchat no está incluido? –&gt; pidgin provee su funcionalidad


