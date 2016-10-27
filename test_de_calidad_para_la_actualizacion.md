### <a href="" id="pruebas_que_debe_pasar_la_actualizacion">Pruebas que debe pasar la actualización.</a>

Comprobar:

-   El grub arranca todos los sistemas existentes en la máquina

-   Las aplicaciones que se lanzan al iniciar la sesión de usuario son las mismas antes que despues de actualizar.

-   Los datos se conservan

    -   iconos del escritorio

    -   fondo de escritorio

        -   si se ha cambiado debe conservarse éste

        -   sino se ha tocado se cambia el de por defecto de la V6 por el de la V7

    -   aplicaciones

        -   las instaladas anteriormente deben estar

            -   incluidas en la V6

            -   no incluidas en la V6

        -   todas las aplicaciones de la V7 deben estar añadidas

    -   correos electronicos

    -   configuración de red

    -   los repos deben ser de la V7

-   El manual está actualizado

-   Copias de seguridad hechas con backintime en V6 deben poder restaurarse en V7


