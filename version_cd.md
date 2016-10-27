<a href="" id="cambios_llevado_a_cabo_sobre_la_version_final_para_generar_la_version_cd">Cambios llevado a cabo sobre la versión Final para generar la versión CD</a>
=====================================================================================================================================================================

En esta sección expondremos los cambios llevados a cabo para realizar la versión CD.

Se ha suprimido del DVD lo siguiente:

-   Amsn

-   Audacity

-   Backintime

-   Build-Essential

-   Bum

-   Cheese

-   Compiz

-   Ekiga

-   F-Spot

-   Gcstar

-   Gimp

-   Guadalinex-user-manual

-   Gwibber

-   Hardinfo

-   Joe

-   Lemurae

-   Linux-headers-generic

-   Me-TV

-   Minicom

-   Mistelix

-   Numptyphysics

-   Openoffice.org-base

-   PDFmod

-   Rhythmbox

-   Telnet

-   Tomboy

-   Traceroute

-   Tsclient

-   Tsocks

-   Varias fuentes de texto

-   Ubuntu-docs

-   Unrar-free

-   Vim

-   Vncviewer

-   Wine

-   Xchm

-   Varios temas de cursores

-   Xnest

-   Bcmwl-modaliases

-   Bcmwl-kernel-source

-   Broadcom-sta-common

-   Gnome-blog

-   Quadrapassel

-   Gnomine

-   Gbrainy

-   Vym

-   DVB-apps

-   Pitivi

-   Xournal

Se han llevado a cabo también cambios en paquetes ya que estaban erroneos u obsoletos con lo cual instalaban paquetes no requeridos por el Sistema. Estos son:

-   **ca-certificates-java**: Se ha cambiado la dependencia, ya que dependía de openjdk, teniendo Guadalinex instalado Sun-Java que provee las funcionalidades de éste.

-   **guadalinex-eadmin**: Tenía como dependencia una librería de desarrollo (libssl-dev) la cual no es necesaria

-   **manpages-dev**: Ha sido eliminado de las dependencias ya que no tenia sentido que estuviera por defecto instalado.

Aún andamos intentando afinar dentro de lo posible la versión CD, ya que hasta el momento el tamaño de la imagen es de **823MB**, con lo cual no es suficiente para poder grabarlo en un CD.


