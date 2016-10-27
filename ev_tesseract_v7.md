#### <a href="" id="tesseract_reconocedor_optico_de_caracteres">Tesseract : Reconocedor óptico de caracteres</a>

\* Aplicación desarrollada por HP (1985-1995) y en 2005 se encargó Google de liberarla (con licencia Apache) y mantener su desarrollo.

\* Se utiliza desde consola

\* Tiene la posibilidad de instalar un diccionario de idiomas para entrenar el OCR.

##### <a href="" id="como_se_emplea">¿Cómo se emplea?</a>

\* Es necesario tener la imagen escaneada en formato tiff (sin compresión), si no se tiene en formato tiff se convierte con el comando:

``` code
$ convert %archivo_origen% %archivo_destino.tif%
```

\* Lanzar el OCR Tesseract con el comando (tesseract añade por defecto la extensión txt a los archivos de salida):

``` code
$ tesseract %archivo.tif% %archivo_modotexto%
```

##### <a href="" id="paquetes_necesarios_a_instalar_disponibles_en_los_repositorios_de_ubuntu_lucid">Paquetes necesarios a instalar (disponibles en los repositorios de Ubuntu Lucid)</a>

\* tesseract-ocr (3 MB)

\* tesseract-ocr-spa (2.3 MB)


