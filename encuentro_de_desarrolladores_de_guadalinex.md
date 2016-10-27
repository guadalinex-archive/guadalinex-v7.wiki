<a href="" id="encuentro_de_desarrolladores_de_guadalinex_v7">ENCUENTRO DE DESARROLLADORES DE GUADALINEX (V7)</a>
=================================================================================================================

16/Marzo/2010

<a href="" id="objetivos">Objetivos:</a>
----------------------------------------

-   concretar/repartir las tareas para esta nueva edición de Guadalinex

-   filtrar y priorizar las mejoras y cambios propuestos en el Encuentro de Colaboradores

-   debatir cualquier duda

Referencias:

-   <a href="./encuentro_de_colaboradores_de_guadalinex" class="wikilink1" title="encuentro_de_colaboradores_de_guadalinex">Encuentro de Colaboradores de Guadalinex</a>

### <a href="" id="medios_de_distribucion_instalacion">MEDIOS DE DISTRIBUCION/INSTALACION</a>

El DVD contiene el sistema operativo extendido, un suplemento de software para Guadalinex y software libre para Windows.

Vistas las cifras de descarga, se propone:

-   Priorizar el DVD como medio oficial. Versión extendida (sin suplementos, sin aplicaciones de windows) (U+30)

-   Tener presente el CD para publicarlo poco después

-   Actualización V6→V7 (U+35)

-   Sacar el suplemento más adelante por separado, y aumentar su difusión (U+40)

-   Actualizar la sección de software libre para Windows (U+40)

Cifras de descargas a día de hoy:

-   guadalinex-v6-desktop-final.iso 61883

-   guadalinex-v6-desktop-cd.iso 19286

-   guadalinex-v6-desktop-final-distribucion-solo.iso 7690

-   guadalinex-v6-suplemento.iso 3845

-   aplicaciones-libres-windows.iso 5811

#### <a href="" id="version_usb">Versión USB:</a>

-   Parece ser que la copia directa a usb no siempre funciona ('dd')

-   Usaremos unetbootin, que funciona en windows y linux

-   Incluir UnetBootin en programas para windows.

-   Añadir recetas sobre cómo grabar un pendrive.

#### <a href="" id="version_64_bits_o_mucha_memoria">Versión 64 bits o &quot;mucha memoria&quot;.</a>

-   Las versiones de Ubuntu de 64 bits contienen más bugs que las de 32 (indemostrable) (Bug Tracking de Launchpad <a href="https://bugs.launchpad.net/ubuntu/+bugs?field.tag=amd64" class="uri" class="urlextern" title="https://bugs.launchpad.net/ubuntu/+bugs?field.tag=amd64">https://bugs.launchpad.net/ubuntu/+bugs?field.tag=amd64</a>)

-   Las versiones de 64bits pueden carecer de drivers para ciertos dispositivos

-   El reconocimiento de más de 3 GB de RAM no es razón para usar la versión de 64 bits. El kernel de lucid lleva activado el soporte PAE por defecto.

-   Por tanto:

    -   Nos centraremos en la versión 32bits para U+30

    -   A posteriori intentaremos generar una versión 64bits usando el mismo sistema de generación

### <a href="" id="actualizacion">ACTUALIZACION</a>

-   Intentaremos acortar el plazo desde la liberación de la versión estable, aunque la actualización desde V6 requiere dos saltos de Ubuntu y por tanto necesita más arreglos particulares.

### <a href="" id="liberacion">LIBERACION</a>

-   Publicaremos por Torrent, además de los medios habituales.

### <a href="" id="otros">OTROS:</a>

-   Versión mínima e instalador para Windows quedan postergados para cuando tengamos más recursos.

### <a href="" id="seleccion_de_aplicaciones">SELECCION DE APLICACIONES</a>

-   Comprobar que se avisa al usuario cuando hay chequeo de disco en el arranque

-   La selección de aplicaciones se hará en reunión aparte.

<!-- -->

-   Comparativa Pidgin/Empathy: <a href="http://www.workswithu.com/2009/09/15/pidgin-vs-empathy-feature-comparison/" class="uri" class="urlextern" title="http://www.workswithu.com/2009/09/15/pidgin-vs-empathy-feature-comparison/">http://www.workswithu.com/2009/09/15/pidgin-vs-empathy-feature-comparison/</a>

### <a href="" id="hardware">HARDWARE</a>

Revisar el paquete de e-admin

``` code
 Comprobar que los drivers de DNIe y CERES puedan convivir
 Posibilitar el login mediante DNIe
```

Valorar la actualización de Hermes (sobre todo si HAL se cae) incluyendo un asistente de acciones

### <a href="" id="aplicaciones_propias">APLICACIONES PROPIAS</a>

#### <a href="" id="instalador">Instalador:</a>

``` code
Comparar features del instalador de Lucid y el de Guadalinex
Letreros en las opciones desactivadas del particionador
Sería necesaria una sesión especial sobre el instalador
Cuidado con las particiones de rescate de Windows.
```

#### <a href="" id="hermes">Hermes:</a>

``` code
Si Hal persiste habría comprobar que funciona
Si no, valorar su actualización
```

#### <a href="" id="grubaker">Grubaker</a>

``` code
Ahora pasamos a Grub2. El modelo de configuración es diferente.
Valorar la actualización a Grub2
```

#### <a href="" id="gru">GRU</a>

``` code
Valorar la actualización a Grub2. No debe ser complejo.
```

#### <a href="" id="amigu">AMIGU</a>

``` code
Comprobar la compatibilidad con Windows7
Actualizar
```

#### <a href="" id="watermain">WATERMAIN</a>

``` code
Migrar a V7.
Repartir el sources.list en archivos separados: normal, edu, testing...    
```

#### <a href="" id="nautilus-md5sum">NAUTILUS-MD5SUM</a>

``` code
Probarlo y actualizarlo
```

#### <a href="" id="nautilus-fontinstall">NAUTILUS-FONTINSTALL</a>

``` code
Probarlo y actualizarlo
```

#### <a href="" id="gsam">GSAM</a>

``` code
Probarlo y actualizarlo
```

#### <a href="" id="genteguada">GENTEGUADA</a>

``` code
Probarlo y actualizarlo
```

#### <a href="" id="generador_de_informes_de_diagnostico">GENERADOR DE INFORMES DE DIAGNOSTICO</a>

``` code
Revisar que los comandos que lanza son válidos todavía
Añadir datos de discos (udisks, fdisk...) datos de grub2, sources.lists, @firma, java, 
Incluir algunos datos de "apport" si ha cascado una aplicación
Script de diagnóstico para firma electrónica
```

#### <a href="" id="guadalinex-eadmin">GUADALINEX-EADMIN</a>

``` code
Revisar entero
Refrescar paquetes de drivers CERES y DNIe
Cuidado con las versiones de Java compatibles
Monitorizar actualizaciones de java y asegurar su funcionamiento futuro 
```

#### <a href="" id="vpn">VPN</a>

``` code
Actualizar y comprobar
```

#### <a href="" id="manejador_de_apt_apturl">MANEJADOR DE APT (apturl)</a>

``` code
Mantenemos el de Ubuntu
```

#### <a href="" id="desmontador_de_unidades_mount-systray">DESMONTADOR DE UNIDADES (mount-systray)</a>

``` code
Comprobar que funciona con HAL
```

#### <a href="" id="primer_inicio">PRIMER INICIO</a>

``` code
Incluir opción para elegir tema clásico o nuevo/actual (V7)
```

#### <a href="" id="ejemplos">EJEMPLOS</a>

``` code
Narración de un paseo por el escritorio
Actualizar los ejemplos a las versiones de las aplicaciones incluidas (openoffice)
```

#### <a href="" id="nanny">NANNY</a>

``` code
Probar con Lucid
 
 
```

### <a href="" id="usabilidad">USABILIDAD</a>

-   Añadir Sabayón para seleccionar perfiles de accesibilidad

-   Submenú en Sistema para tweaks. Añadir en este submenú:

    -   Activar SSH (gSAM)

    -   Tiempo de espera para pedir de nuevo la clave de root (por defecto siempre la pida)

<!-- -->

-   Terminal/Nautilus como root (en rojo!)

-   Submenú de Asistencia Técnica:

    -   Enlace a la web <a href="http://www.guadalinex.org/ayuda" class="urlextern" title="http://www.guadalinex.org/ayuda">www.guadalinex.org/ayuda</a>

    -   Informe de Diagnóstico

    -   Nautilus de Administración (en rojo, apuntando a ”/”)

    -   Terminal de Administración (en rojo, con advertencias en la barra de título)


