Puntos críticos para una buena integración de la accesibilidad son:

<a href="" id="sintesis_de_voz">1. Síntesis de voz.</a>
-------------------------------------------------------

Actualmente hay muchos problemas con Pulseaudio. Si se puede configurar y adaptar todo con ALSA sería genial. Si no puede ser habría que tirar de últimas versiones y parches propuestos para mejorar la compatibilidad con Pulseaudio. Gnome-speech esta siendo reemplazado por Speech dispatcher, ya es el motor por defecto en Karmic para la síntesis de voz. Habría que probar con las voces de Festival, teniendo en cuenta que éstas solamente funcionan con OSS y tal vez configurarlo o estudiar su comportamiento con Speech dispatcher. Además de Festival, sería estupendo que se pudiera incluir Espeak como sintetizador de voz debido a su reducido tamaño, velocidad, idiomas y continuo desarrollo.

<a href="" id="braille">2. Braille</a>
--------------------------------------

BRLTTY: Estaría genial si se puede incluir la última versión disponible en la web, ya que mejora y soluciona algunos problemas que tenía Orca cuando se reiniciaba el soporte braille. Liblouis: Se trata de una librería para convertir a braille literario. Se trata de un formato de braille que usa 6 puntos, más cómodo para la lectura de textos y suele ser el braille que se lee en publicaciones en papel. Tal vez se podría estudiar incluir este componente dependiendo del espacio. Inicio automático de braille en el arranque si se selecciona perfil de accesibilidad. Aunque esto no está en Ubuntu (desconozco razones) sería de ayuda que el demonio de BRLTTY se pudiera iniciar automáticamente en el arranque cuando el usuario selecciona el perfil de accesibilidad.

<a href="" id="orca">3. Orca</a>
--------------------------------

Incluir las últimas versiones disponibles de la rama de GNOME que se vaya a instalar. 2.28.3… En el perfil de accesibilidad sería de ayuda configurar una combinación de teclas para lanzar Orca en caso de que este se cierre. (control + alt + o)

Esto también sería útil para la síntesis de voz en caso de que se use Speech Dispatcher. Añadir algunas teclas comandos a Orca personalizados para ayudar a los usuarios que están comenzando.

<a href="" id="el_escritorio">4. El escritorio</a>
--------------------------------------------------

Instalar el tema de alto contraste para GNOME en caso de seleccionar el perfil de accesibilidad.

Usar aplicaciones accesibles. Firefox 3, Evolution, Openoffice.org 3…


