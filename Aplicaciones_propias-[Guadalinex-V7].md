 Introducción 
=====

Durante estos últimos años hemos ido dando soluciones a problemas concretos (notificaciones, migración, repositorios...) que no se tenían en cuenta en la distribución madre.

A revisar:

 * Instalador
 * Hermes http:forja.guadalinex.org/webs/hermes/doku.php
 * Grubaker
 * GRU
 * AMIGU http:forja.guadalinex.org/webs/amigu/
 * Watermain
 * Nautilus-md5sum - https:*launchpad.net/nautilus-md5sum
 * Nautilus-fontinstall - https:*launchpad.net/nautilus-fontinstall
 * Gsam - http:forja.guadalinex.org/repositorio/projects/gsam/
 * GenteGuada (cliente)
 * Generador de informes de diagnóstico
 * guadalinex-eadmin
 * vpn
 * Manejador de apt:*
 * Mountsystray
 * Web de primer inicio
 * Ejemplos incluidos
 
Nuevas:
 * Nanny

Futuribles:
 * Pista del día
 * Asistente de ajustes
 * Unamano - http:forja.guadalinex.org/webs/unamano/doku.php
 * Complemento de Firefox para lanzar gobby
 * Aplicación de soporte local que genere el informe de diagnóstico.
 * Selector de perfiles de accesibilidad (estuvo en V5)
 * Terminal/Nautilus como root (en rojo!)

 Sugerencias y comentarios 
=====
Hermes
   * En el area de notificación podría incluírse la opción, al pinchar sobre el dispositivo, de examinar dispositivo o desmontar. No sólo desmontar al hacer clic porque puede que el usuario no quiera que se desmonte (pero no se indica).

Grubaker
   * Remodelación por el uso de GRUB2, cambia casi todo. ¿No existe un editor para GRUB2? Algunas pistas aquí:
     http:www.guia-ubuntu.org/index.php?title=Grub

Generador de informes de diagnóstico
   * Modificarlo para los nuevos cambios Grub2, device-kit...
   * ¿Interface gráfica? para que el usuario seleccione unas opciones que el técnico le requiera y no tenga que crear todo el informe.
   * Portar a python.
   * [Revisar y Guardar] [Revisar y Enviar] [Cancelar]

Amigu
   * Revisar funcionamiento con Windows 7.
   
 guadalinex-eadmin
 * Nuevo cliente de firma. libjss. Varios clientes y clientes antiguos.
 * dni-e (autenticación y firma)
 * Necesitamos plataforma de pruebas
   * Disponemos de urls de plataformas temporales,pero de las que no conocemos versión concreta  (actualmente funciona en v6)
 * Ver si nos implica crear un nuevo firefox-@firma
 * Bloquear una versión de java certificada

VPN
 * modificar la interfaz y trasladarlo a python
 * Afinar los tiempos de ipsec.
 
 Instalador
 * Particionamiento
 * Volver a separar /home del raíz (Particionado Guiado). Ver si es interesante seguir creando partición swap.
 * Estilo de la barra de particiones cuando el espacio disponible es muy grande
 * Indicar más intuitivamente el desplazable para seleccionar cuánto espacio seleccionar en particionamiento automático.
 * Flujo para el particionamiento avanzado. ¿Dónde quieres el sistema? ¿y los datos?
 
*Firefox * Usar google como buscador, sustituir yahoo.
 * Indicar que el sistema operativo es "Guadalinex Lince" en internet (como aparece en access.log de apache)
 * Revisar los marcadores
