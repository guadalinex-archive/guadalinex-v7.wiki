##### <a href="" id="cambios_llevado_a_cabo_en_guadalinex-eadmin">Cambios llevado a cabo en Guadalinex-eadmin</a>

Para la versión GV7, se ha tenido que especificar las versiones de ciertos paquetes del cual depende, estos paquetes son:

-   opensc

<!-- -->

-   libopensc

<!-- -->

-   opensc-dnie

Esto es provocado por que lucid tiene paquetes más actuales los cuales no funcionan correctamente con el DNIe, por ello también debemos añadirle a posterior una epoc version a dichos paquetes.


