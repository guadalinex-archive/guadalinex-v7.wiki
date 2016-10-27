<a href="" id="evaluacion_de_orca">Evaluación de Orca</a>
---------------------------------------------------------

19/Marzo/2010

-   Versión:

``` code
2.29.92-0ubuntu1
```

-   Descripción:

``` code
Orca es una aplicación de accesibilidad del grupo de desarrollo de gnome, que cumple la función de lector de pantalla,
el cual se guía por las acciones del teclado, mouse o una interfaz brille. Esta aplicación también provee un magnificador de pantalla
```

-   Ventajas de la inclusión por defecto en GV7:

``` code
Ya está prevista la inclusión por defecto para otras competencias como braile, lector de pantalla,... con lo que no 
supone añadir una nueva aplicación (si un nuevo paquete).
Además es el más completo de las distintas aplicaciones evaluadas
```

-   Inconvenientes de la inclusión por defecto en GV7:

``` code
Habría que crear un nuevo paquete el cual modificara algunas configuraciones que trae por defecto el magnificador,
ademas de añadir el archivo desktop y un script para lanzar el orca con esta funcionalidad.
orca -n -e magnifier
```

-   Mejoras respecto a la versión incluida en GV6:

``` code
Aparentemente no existe ninguna ventaja nueva en cuanto a la funcionalidad de magnificador.
```

-   URL:

``` code
http://live.gnome.org/Orca
```


