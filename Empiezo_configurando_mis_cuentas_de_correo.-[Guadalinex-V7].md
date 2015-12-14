 Empiezo configurando mis cuentas de correo 
=

En primer lugar, para empezar a disfrutar de las ventajas de nuestro administrador de correo Evolution, tienes que empezar a añadir tus cuentas de correo electrónico.

Si es la primera vez que utilizas Evolution, tienes que configurar antes el programa para que funcione correctamente, pero cuentas con la ayuda de un [asistente](https://github.com/junta-de-andalucia/guadalinex-V7/wiki/manual:14-_glosario_de_terminos:de_la_a_a_la_z#A|asistente-%5BGuadalinex-V7%5D) que te va guiando paso a paso en el proceso de configuración.

Entra en Evolution y te encontrarás automáticamente con la primera ventana del asistente de configuración dándote la bienvenida. Haz clic en el botón ***Adelante***.

   * **Restaurar desde un respaldo**: esta opción se usa para restaurar Evolution desde una [copia de seguridad](https://github.com/junta-de-andalucia/guadalinex-V7/wiki/manual:14-_glosario_de_terminos:de_la_a_a_la_z#C|copia_de_seguridad-%5BGuadalinex-V7%5D) previa. Si este no es tu caso, no marques la casilla de verificación de la opción ***Restaurar Evolution desde el archivo de respaldo*** y haz clic en el botón ***Adelante***. 

   * **Identidad**: en esta ventana debes rellenar los campos del ***Nombre completo*** y ***Dirección de correo*** del apartado ***Información requerida***. Los campos del siguiente apartado ***Información opcional*** no es obligatorio que los rellenes si no quieres, hazlo sólo en el caso de que quieras que esa información aparezca en los correos que tú envíes.

{manual:11-_navego_por_la_red_de_forma_rapida_y_segura:1_y_2_ventanas_asistente_evolution.gif?90|Restaurar e identidad}}

Y antes de seguir explicándote las diferentes ventanas del asistente, vamos a aclararte algunos conceptos del modo de funcionamiento de Evolution para que completes correctamente las ventanas que te faltan.

En este cliente de correo se hacen diferencias técnicas entre la ***Recepción de correo***, es decir, los correos electrónicos que recibes y que otras personas te envían, y el ***Envío de correo***, aquellos correos que tú envías a otros. 

Estas diferencias técnicas hacen referencia a que Evolution utiliza un servidor para la recepción de correo y otro servidor para el envío de correo. Estos dos servidores son como almacenes virtuales, uno donde se guardan los correos para enviarlos a otras personas, y otro donde se almacenan los correos nuevos que llegan a tu cuenta y que te envían otros.


<WRAP round info>Estos conceptos técnicos también puedes encontrártelos bajo los términos ***Correo entrante*** referido a la recepción de correo, y ***Correo saliente*** que hace referencia al envío de correo.</WRAP>


Así que para configurar correctamente tu Evolution, tienes que decirle a tu ordenador cual es el lugar donde se ubican estos dos servidores o almacenes virtuales. Si tus clientes de correo son de los más conocidos y utilizados, tipo yahoo, hotmail, gmail, etc..., no debes preocuparte, porque el programa te añade automáticamente el nombre de la ubicación del servidor en cuestión. Pero si son clientes de correo menos populares, tienes que buscar esa información sobre los servidores.

Para conseguir esta información, debes acceder a cada una de tus cuentas de correo que vas a incluir en Evolution (Yahoo, Hotmail, Gmail, Junta de Andalucía,etc...) y buscar estos datos, que varían según el tipo de cuenta de correo que tengas. Los datos puedes encontrarlos, una vez que has accedido a tu cuenta, en apartados relacionados con la configuración de la misma. Puede ser una pestaña que se llame por ejemplo ***Configuración***, ***Acceso POP y reenvío***, ***Reenvío y correo POP/[IMAP](https://github.com/junta-de-andalucia/guadalinex-V7/wiki/manual:14-_glosario_de_terminos:de_la_a_a_la_z#P|IMAP-%5BGuadalinex-V7%5D)***, etc... depende del nombre que le den en cada cuenta. Una vez que accedas a estos apartados, sueles encontrar instrucciones precisas y claras para configurar los dos servidores. Tómate tu tiempo para leerlas despacio y prestando atención, ya que el correcto funcionamiento de tu Evolution dependerá en gran medida de haber gestionado bien estos datos.

Y ahora que ya comprendes mejor el significado técnico de estos dos servidores, vamos a seguir con las ventanas del asistente de configuración de Evolution.

   * **Recepción de correo**: tienes que rellenar los datos del servidor que vas a emplear para poder acceder a los correos que te han enviado. Como estamos utilizando como ejemplo una cuenta de Gmail hemos buscado esa información, y el ***tipo de servidor*** para correos entrantes de Gmail es el protocolo IMAP y el ***servidor*** ya te lo da automáticamente el programa en cuanto eliges la opción ***IMAP***, se trata del servidor imap.gmail.com. Si no te lo incluye el programa debes buscarlo en las opciones de ***Configuración*** del cliente de correo concreto. 

Para el apartado de ***Seguridad*** escoge la opción que se especifica en el apartado de configuración de tu cuenta gmail.

{manual:11-_navego_por_la_red_de_forma_rapida_y_segura:recepcion_correo_asistente_evolution.gif?90|Recepción de correo}}

   * **Opciones de recepción**: en esta ventana puedes configurar las opciones de comprobación de correo, seleccionando cada cuanto tiempo quieres que Evolution compruebe si has recibido correos nuevos y te lo notifique. Y también puedes seleccionar opciones de almacenamiento de los correos, por ejemplo, si quieres que todos tus correos se queden guardados en el servidor, o que Evolution los borre pasado un cierto período de tiempo que tú puedes elegir.

{manual:11-_navego_por_la_red_de_forma_rapida_y_segura:opciones_de_recepcion_asistente_evolution.gif?90|Opciones de recepción}}

   * **Envío de correo**: aquí debes especificar los datos del servidor que vas a utilizar para guardar los correos que quieres enviar a otras personas. En nuestro ejemplo de la cuenta de Gmail el ***tipo de servidor*** es [SMTP](https://github.com/junta-de-andalucia/guadalinex-V7/wiki/manual:14-_glosario_de_terminos:de_la_a_a_la_z#P|SMTP-%5BGuadalinex-V7%5D) y el nombre del ***servidor*** es smtp.gmail.com. En este caso, también te lo da automáticamente el programa.

Para el apartado de ***Seguridad*** escoge la opción que se especifica en el apartado de configuración de tu cuenta Gmail. 

{manual:11-_navego_por_la_red_de_forma_rapida_y_segura:envio_de_correo_asistente_evolution.gif?90|Envío de correo}}

   * **Gestión de cuentas**: puedes dejar el nombre de la cuenta tal cual lo tienes, en el caso de nuestro ejemplo, guadalinexv7@gmail.com, o puedes darle otro nombre a esa cuenta para identificarla mejor o más rápidamente, por ejemplo, llamarla ***Trabajo***, ***Familia***, ***Amigos***, etc...

   * **Hecho**: esta es la última ventana del asistente de configuración de Evolution, al igual que en las ventanas anteriores tenías que hacer clic en el botón ***Adelante*** para pasar a la siguiente, aquí no te puedes olvidar de hacer clic en el botón ***Aplicar*** para que se guarden todos los datos de tu configuración.

{manual:11-_navego_por_la_red_de_forma_rapida_y_segura:gestion_de_cuentas_y_hecho_asistente_evolution.gif?90|Gestión de cuentas}}

Te hemos explicado como añadir una cuenta al programa para empezar a utilizarlo, pero el mismo proceso que hemos seguido de rellenar todos los datos en las ventanas del asistente tendrás que hacerlo con cada una de las cuentas que quieras añadir posteriormente.

