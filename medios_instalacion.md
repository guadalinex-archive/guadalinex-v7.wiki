##### <a href="" id="introduccion">Introducción</a>

El medio de distribución habitual hasta el año pasado ha sido el CD. Con Guadalinex V6 y tras comprobar que el sistema base y todas las aplicaciones usuales ocupaban alrededor de 1Gb optamos por usar el DVD como medio principal para la distribución.

Dado que la capacidad del DVD es muy superior al gigabyte requerido se aprovechó dicho espacio restante para incluir una serie de extras. Añadimos al contenido del DVD los suplementos y aplicaciones para windows. También tuvimos en cuenta que no todo el mundo quiere todo (ni siquiera pueden descargarse un dvd completo), y de hecho, así lo atestiguan las descargas \[1\].

Por otra parte, intentamos llegar al máximo número de usuarios, por lo que el soporte debe ser asequible, esto es, que podamos fabricarlos en masa y que sea de uso mayoritario, que la mayor parte de los usuarios acepte ese medio de instalación.

##### <a href="" id="sugerencias_y_comentarios">Sugerencias y comentarios</a>

-   Distribuir por Torrent

-   DVD como sistema de distribución principal

-   CD descargable (instalación base y aplicaciones básicas)

-   USB directo, sin pasar por grabar DVD

-   desde Guadalinex: requiere front-end (o 'algo' para facilitar su grabación en el usb) en Ubuntu existe usb-creator-gtk. Esta aplicación puede generar un USB arrancable en solo dos clicks de ratón y permite generarlo con un espacio de datos persistente.

-   desde windows: (<a href="http://unetbootin.sourceforge.net/" class="uri" class="urlextern" title="http://unetbootin.sourceforge.net/">http://unetbootin.sourceforge.net/</a>), (<a href="http://www.linuxliveusb.com/" class="uri" class="urlextern" title="http://www.linuxliveusb.com/">http://www.linuxliveusb.com/</a>)

-   usb instalado no live (estudiar)

-   Instalador desde windows (estudiar si no estamos virtualizando Guadalinex)

-   Wubi instala la “partición” Linux en un fichero del filesystem ntfs e incluye Linux como opción en el arranque; no se arranca Linux bajo Windows

\* Versión 64bits:

-   Evaluar si realmente merece la pena (preguntar a los peticionarios del foro para qué la quieren concretamente, buscar/hacer una comparativa de rendimiento)

-   Como opción, proporcionar un kernel con soporte para más de 3Gb de RAM (bigmem)

-   Documentar los motivos por los que es necesaria o innecesaria la versión de 64 bits para todos aquellos usuarios que lo piden insistentemente.

\* Versión Minima:

-   Potenciar la mínima y dejar de lado la versión en cd

    -   + hacer el cd es complicado. Las decisiones sobre qué aplicaciones dejar fuera son difíciles

    -   - requiere bandaancha, un uso intensivo de la red

<!-- -->

-   Actualización desde la versión anterior:

    -   La actualización se desarrolla tras la salida de la versión definitiva. No se debería retrasar mucho y habría que avisar (junto con la noticia de versión final) de esa posibilidad.

##### <a href="" id="conclusiones">Conclusiones</a>

\[1\] Cifras actuales de descarga de las distintas versiones:

``` code
guadalinex-v6-desktop-final.iso   49259
guadalinex-v6-desktop-cd.iso        15718
guadalinex-v6-desktop-final-distribucion-solo.iso   6116
guadalinex-v6-suplemento.iso        3119  
aplicaciones-libres-windows.iso     4942
```


