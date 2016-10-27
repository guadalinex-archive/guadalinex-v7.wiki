##### <a href="" id="introduccion">Introducción</a>

Tal como se ha venido haciendo estos últimos años, es necesario definir una serie de pruebas básicas que Guadalinex debe superar antes de llegar al usuario. Para asegurar la calidad el equipo que se encarga de realizar las pruebas debe ser distinto del que se encarga del desarrollo.

##### <a href="" id="sugerencias_y_comentarios">Sugerencias y comentarios</a>

\* Promover una jornada de testing masivo en universidades.

\* Contactar con el equipo de Calidad de Ubuntu para un posible curso

\* Cuaderno de pruebas para nuestros betatesters voluntarios.

-   Plantilla de pruebas, de resultados esperados

-   Deben disponer de una forma de comunicación ágil con el grupo de calidad

-   Se puede buscar algún tipo de incentivo para aumentar la colaboración

\* Pruebas con DNIe y @firma. Estas pruebas las tenemos que realizar nosotros siempre que cambie el entorno (ya sea actualización de cliente, de java, de librerías implicadas)

\* Importante a la hora del empaquetamiento Guada, es emplear la nomemclatura correcta, para seguir bien es standard y no tener paquetes con las mismas características pero diferente nombre. Definir bien esta nomemclatura (entre el equipo de desarrollo) ya que hay casos en los que queda confuso. Calidad debe conocer esta nomenclatura y poder comprobar nuestros paquetes.Actualmente está en la forja.

\* La lista de comprobaciones debe estar más detallada con nombres de aplicaciones y ejemplos de lo que se espera de ellas. Repasar la última lista de comprobaciones.

\* Estudiar el uso de Mago para pruebas automáticas. (importante evitar las regresiones) <a href="http://mago.ubuntu.com/re" class="uri" class="urlextern" title="http://mago.ubuntu.com/re">http://mago.ubuntu.com/re</a>

\* Estudio de la presencia de “ubuntu”, “canonical” y urls en el código fuente (script que revisa el repositorio de paquetes fuente)

-   Por el momento hay un script hecho pero no obtiene ningún resultado significativo. Vamos a comprobar un caso que sabemos que contiene una coincidencia para localizar estos posibles

##### <a href="" id="nuevas_pruebas_para_el_test_de_calidad">Nuevas Pruebas para el test de calidad</a>

(<a href="http://forja.guadalinex.org/webs/guadalinexv6/doku.php?id=test_de_calidad" class="uri" class="urlextern" title="http://forja.guadalinex.org/webs/guadalinexv6/doku.php?id=test_de_calidad">http://forja.guadalinex.org/webs/guadalinexv6/doku.php?id=test_de_calidad</a>)

Pruebas con arranque USB Añadir comprobaciones con ext4 Añadir comprobaciones con Windows7 Incluir revisiones de las ayudas de Gnome y del manual

-   Comprobar concienzudamente que está bien todo lo relacionado a cambiar del artwork donde aparece Ubuntu por Guadalinex.

-   Comprobar el update-manager no salte con una nueva versión.

-   La primera vez que se accedía al Gestor de Actualizaciones aparecía “Ubuntu 9.04” , comprobar que no vuelva a aparecer

-   Comprobar qué ocurre al arrancar con un disco marcado para chequeo

-   Nuevos formatos de video, flash en HD

-   Bluray

-   Comprobar que las utilidades básicas de administración no solo están, sino que funcionan.

-   Comprobar que Firefox busca con Google por defecto.Y sus marcadores estén bien y no aparezca “Jesus Navas”.

-   Comprobar que dispositivos multifunción USB, como puede ser un teléfono (almacenamiento, modem) funcionan como todo lo que pretenden ser.

-   Comprobar que el agente de Hermes para iPod lanza gtkpod, que rhythmbox no sirve para cargar música al iPod.

-   Comprobar que el software libre para Windows incluido en el DVD funciona correctamente y que son últimas versiones estables.

-   Comprobar instalación con los distintos medios/modalidades DVD, USB, Wubi.

-   Pruebas para el Asistente de configuración (si se añade)

-   Comprobar que Ubuntu One no se nos escapa por algún lado

<!-- -->

-   Añadir revisiones de la funda y la galleta de los discos impresos (hacer una lista con las cosas que tienen que aparecer por defecto y como mínimo)


