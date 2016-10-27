<a href="" id="grupos_de_usuarios">Grupos de Usuarios</a>
=========================================================

Los grupos son conjuntos de usuarios que tienen los mismos <a href="./manual-14-_glosario_de_terminos-de_la_a_a_la_z#p" class="wikilink1" title="manual:14-_glosario_de_terminos:de_la_a_a_la_z">privilegios</a> sobre el sistema concedidos por el <a href="./manual-14-_glosario_de_terminos-de_la_a_a_la_z#a" class="wikilink1" title="manual:14-_glosario_de_terminos:de_la_a_a_la_z">administrador</a>.

El sistema te da por defecto una serie de grupos ya creados que tienen privilegios sobre determinados elementos, para que si quieres hacer uso de ellos sólo tengas que ir añadiendo usuarios a estos grupos predefinidos.

Cuando instalas Guadalinex se crea automáticamente un usuario que pertenece al grupo ***Users*** predefinido por el sistema, pero cuando después vas creando usuarios se genera a la misma vez un grupo nuevo que lleva el mismo nombre que el del usuario. Por ejemplo, si creas un usuario con el nombre de *Carlos*, el sistema automáticamente crea también un grupo nuevo de usuarios llamado *Carlos*.

Aunque existen varias formas de agrupar a los usuarios en Guadalinex, te recomendamos que utilices esta fórmula en la que cada usuario tiene su propio grupo principal, de esta manera se conserva la confidencialidad de la información, ya que los directorios de cada usuario solo pueden ser consultados por ese usuario. Después siempre tendrás tiempo de agregar a los usuarios que quieras a un grupo para que dicho grupo tenga acceso, por ejemplo, a determinadas carpetas o archivos.

Si sigues otras maneras de agrupar usuarios, por ejemplo, reunirlos a todos en el grupo principal denominado *Users* puedes encontrarte con el hecho de que los directorios personales de los usuarios de un grupo son accesibles a todo ese grupo, y tendrás que valorar si esa libertad de acceso es la que te conviene a ti y a los usuarios del grupo.

<a href="" id="crear_grupos_principales">Crear grupos principales</a>
---------------------------------------------------------------------

En primer lugar para entrar en la ventana desde la cual puedes gestionar grupos de usuarios haz clic en el panel superior del escritorio en el menú **Sistema→Administración→Usuarios y Grupos**.

A continuación tienes que hacer clic en el botón ***Gestionar grupos*** y en la ventana que te aparece volver a hacer clic en ***Añadir***.

El sistema te pedirá tu contraseña para convertirte en administrador y poder crear grupos. Introducela.

Se te abrirá una ventana donde tienes que rellenar datos acerca del ***Nombre del grupo***, el ***ID del grupo*** dejas el que haya asignado el sistema por defecto y seleccionas del listado los usuarios que quieres que formen parte del grupo marcando la <a href="./manual-14-_glosario_de_terminos-de_la_a_a_la_z#c" class="wikilink1" title="manual:14-_glosario_de_terminos:de_la_a_a_la_z">casilla de verificación</a> correspondiente.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/crear_grupos.gif" class="media" title="manual:8-_quienes_son_los_usuarios_de_mi_sistema:crear_grupos.gif"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/crear_grupos.gif" title="Crear grupos de usuarios" alt="Crear grupos de usuarios" class="media" width="90" /></a>

<a href="" id="modificar_y_borrar_grupos_de_usuarios">Modificar y borrar grupos de usuarios</a>
-----------------------------------------------------------------------------------------------

Posteriormente a la creación del grupo cuando quieras modificar, añadir o eliminar a un usuario de ese grupo tienes que hacer clic en el botón ***Gestionar grupos***, seleccionas un grupo de la lista y haces clic en el botón ***Propiedades***, luego sólo tienes que marcar la casilla de verificación del usuario que quieras añadir y desmarcar la casilla del usuario que quieras eliminar del grupo.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/modificar_grupos.gif" class="media" title="manual:8-_quienes_son_los_usuarios_de_mi_sistema:modificar_grupos.gif"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/modificar_grupos.gif" title="Modificar grupos de usuarios" alt="Modificar grupos de usuarios" class="media" width="90" /></a>

Si quieres borrar grupos de usuarios completos tienes que hacer clic en el botón ***Gestionar grupos***, seleccionar en el listado el grupo que quieres eliminar y seguir haciendo clic en el botón ***Eliminar*** que está colocado en la parte derecha de la ventana. Podrás observar que después de hacer esto el grupo de usuarios ya no aparece en el listado.

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/borrar_grupo.gif" class="media" title="manual:8-_quienes_son_los_usuarios_de_mi_sistema:borrar_grupo.gif"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/manual/8-_quienes_son_los_usuarios_de_mi_sistema/borrar_grupo.gif" title="Borrar grupos de usuarios" alt="Borrar grupos de usuarios" class="media" width="90" /></a>

------------------------------------------------------------------------

**Anterior**: <a href="./manual-8-_quienes_son_los_usuarios_de_mi_sistema_-usuarios" class="wikilink1" title="manual:8-_quienes_son_los_usuarios_de_mi_sistema_:usuarios">Usuarios</a>

**Siguiente**: <a href="./manual-8-_quienes_son_los_usuarios_de_mi_sistema_-permisos_y_privilegios" class="wikilink1" title="manual:8-_quienes_son_los_usuarios_de_mi_sistema_:permisos_y_privilegios">Permisos y privilegios</a>


