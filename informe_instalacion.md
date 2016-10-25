Informe Instalador Guadalinex V6
================================

A continuación se van a estudiar los casos antes los cuales se encuentra un usuario a la hora de instalar Guadalinex, estos casos han sido divididos en 4:

-   **Caso 1**: Instalación de Guadalinex en un equipo que contiene dos particiones y un sólo sistema operativo:

    -   Windows

    -   Partición de Datos (DATA)

-   **Caso 2**: Instalación en un equipo que tiene el particionado distribuido de la siguiente forma:

    -   Windows

    -   Guadalinex V6

    -   Partición Extendida: DATA y espacio libre

-   **Caso 3**: Instalación en un equipo con 3 particiones y dos sistemas operativos distintos:

    -   Windows

    -   Guadalinex

    -   Partición Extendida de Datos (DATA)

<!-- -->

-   **Caso 4**: Equipo con una sólo Guadalinex (una o varias particiones)

CASO 1
------

Partimos de un usuario que en su pc trae dos particiones:

-   Windows Vista

-   Partición de Datos (DATA)

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-solo.png" class="media wikilink2" title="windows-solo.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-solo.png" class="mediacenter" width="500" height="400" /></a>

### Las posibilidades que se le dan son:

#### Instalarlo junto a los otros, eligiendo entre ellos en cada inicio

Nota: Esta es la opción por defecto en la cual desplazamos la barrita asignándole el espacio que queramos. a la partición que queramos. *SE CREARÁ UNA SÓLA PARTICIÓN CON TODO EL SISTEMA* (no como en versiones anteriores de Guadalinex que separaba el /home)

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-solo.png" class="media wikilink2" title="windows-solo.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-solo.png" class="mediacenter" width="500" height="400" /></a>

#### Utilizar todo el disco

Nota: En caso de tener otro disco duro se podrá elegir en cual se desea instalar Guadalinex.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-todoeldisco.png" class="media wikilink2" title="windows-todoeldisco.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-todoeldisco.png" class="mediacenter" width="500" height="400" /></a>

#### Especificar particiones manualmente (avanzado)

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manualmente.png" class="media wikilink2" title="windows-manualmente.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manualmente.png" class="mediacenter" width="500" height="400" /></a>

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manual2.png" class="media wikilink2" title="windows-manual2.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manual2.png" class="mediacenter" width="500" height="400" /></a>

***Siguiendo el procedimiento aconsejado en la introducción del programa de instalación :***

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/info-sobreinstalacion.png" class="media wikilink2" title="info-sobreinstalacion.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/info-sobreinstalacion.png" class="mediacenter" width="300" height="250" /></a>

Nos quedaría la siguiente tabla de particiones: Nota: Para instalar se ha usado la partición DATA (/dev/sda2 ntfs de 42228 MB) , quedando de la siguiente forma:

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manual3.png" class="media wikilink2" title="windows-manual3.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manual3.png" class="mediacenter" width="500" height="400" /></a>

***IMPORTANTE:*** El instalador la particiona y formatea y aunque deshagamos los cambios se pierde la información se pierde quedando así:

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manualdeshechocambios.png" class="media wikilink2" title="windows-manualdeshechocambios.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/windows-manualdeshechocambios.png" class="mediacenter" width="500" height="400" /></a>

CASO 2
------

Para este caso partimos de un equipo que tiene las siguientes particiones:

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted.png" class="media wikilink2" title="gparted.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted.png" class="mediacenter" width="500" height="400" /></a>

Sólo vamos a estudiar dos tipos de instalaciones que es donde varía del CASO1:

#### Instalarlo junto a los otros, eligiendo entre ellos en cada inicio

Nos encontramos que sistema de instalación identificas los Sistemas Operativos instalados y se va al último para reducir su espacio manualmente mediante la barra deslizadora: Nota: En el caso de que la partición DATA esté vacía el instalador la tomará como espacio libre a continuación del último Sistema Operativo instalado

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/junto-a-otros.png" class="media wikilink2" title="junto-a-otros.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/junto-a-otros.png" class="mediacenter" width="500" height="400" /></a>

#### Usar el mayor espacio contínuo libre

El instalador automáticamente selecciona el espacio libre y se lo otorga a la nueva instalación de Guadalinex V6 en su totalidad. Nota: Hay que destacar que la barra deslizadora su situará en el último Sistema Operativo reduciendo éste y dando al usuario la posibilidad de reducir aun más éste. La partición de Guadalinex V6 tenía una capacidad de 14GB y ahora como máximo tiene 11.5GB. Si se reduce el tamaño de éste aumente el tamaño de la partición DATA.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/mayor-espacio-continuo.png" class="media wikilink2" title="mayor-espacio-continuo.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/mayor-espacio-continuo.png" class="mediacenter" width="500" height="400" /></a>

CASO 3
------

Para este caso de estudio partimos de la siguiente tabla de particiones:

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-3particiones.png" class="media wikilink2" title="gparted-3particiones.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-3particiones.png" class="mediacenter" width="500" height="400" /></a>

Sólo vamos a explicar el caso de la instalación junto a otros Sistemas Operativos, debido que es la única que implica un cambio con respecto al CASO1:

#### Instalarlo junto a los otros, eligiendo entre ellos en cada inicio

Cabe resaltar que en este tipo de instalación que el máximo espacio que le podemos dar a la nueva instalación de Guadalinex V6 a través de la barra desplazadora es el mayor espacio libre que hay en la partición DATA, ***respetando*** los datos existente en dicha partición.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/juntoaotros.png" class="media wikilink2" title="juntoaotros.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/juntoaotros.png" class="mediacenter" width="500" height="400" /></a>

CASO 4
------

Partimos de un equipo que sólo contiene Guadalinex, con tres particiones:

-   /

-   /home

-   swap

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-guada.png" class="media wikilink2" title="gparted-guada.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-guada.png" class="mediacenter" width="500" height="400" /></a>

Sólo vamos a explicar el caso de la instalación junto a otros Sistemas Operativos, debido que es la única que implica un cambio con respecto al CASO1:

#### Instalarlo junto a los otros, eligiendo entre ellos en cada inicio

La barra deslizadora automáticamente escoge la partición /home para reducir, como se muestra en la imagen: Nota: vemos al final del gráfico en naranja la memoria swap

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/juntoaotros-guada.png" class="media wikilink2" title="juntoaotros-guada.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/juntoaotros-guada.png" class="mediacenter" width="500" height="400" /></a>


