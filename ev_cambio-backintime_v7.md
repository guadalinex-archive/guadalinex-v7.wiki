Para evaluar el cambio de la aplicación para Backup de Guadalinex V6 (BackInTime) haremos la pruebas con un equipo con Ubuntu Lucid Lynk Beta1, el cual tiene el siguiente sistema de ficheros:

<a href="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-backups.png" class="media" title="gparted-backups.png"><img src="https://github.com/guadalinex-archive/guadalinex-v7/wiki/media/gparted-backups.png" class="mediacenter" width="500" height="400" /></a>

Nota: El directorio /home ha sido rellanado con imágenes iso, videos, documentos, etc.

Se van a evaluar las siguientes aplicaciones:

-   <a href="./ev_deja-dup" class="wikilink1" title="ev_deja-dup">Deja Dup</a> (Barajada por Ubuntu)

-   <a href="./ev_backintime" class="wikilink1" title="ev_backintime">Back In Time</a> Back In Time (Barajada por ubuntu / en Guadalinex V6)

-   <a href="./ev_unison" class="wikilink1" title="ev_unison">UniSon</a>

-   <a href="./ev_simplebackup" class="wikilink1" title="ev_simplebackup">SimpleBackup</a>

-   <a href="./ev_luckybackup" class="wikilink1" title="ev_luckybackup">Luckybackup</a>

-   <a href="./ev_flyback" class="wikilink1" title="ev_flyback">Flyback</a> (Propuesta en el ECG) **(NO SE HA PODIDO PROBAR)**

-   <a href="./ev_timevault" class="wikilink1" title="ev_timevault">TimeVault</a> (Propuesta en el ECG) **(NO SE HA PODIDO PROBAR)**

Para la evaluación se van a seguir los siguientes criterios:

-   Aplicación mas sencilla de utilizar

-   Programación de horarios para efectuar el backup

-   Posibilidad de restaurar backup's de BackInTime (Aplicación de GuadalinexV6)

-   Tiempo en realizar y restaurar backup's

-   Peso backups

-   Directorios de destino/origen a la hora de guardar/realizar backup's

### <a href="" id="conclusion">Conclusión</a>

Teniendo en cuenta los criterios anteriores y sobre todo el proceso de restauración los dos candidatos son:

-   SimpleBackup

-   Back In Time

Entre estos dos los puntos fuertes de cada uno son:

-   SimpleBackup

``` code
  Facilidad de uso 
  Mas posibilidades para programar (horas, minutos, etc..)
```

-   Back In Time

``` code
  Fiabilidad a la hora de restaurar 
  Rapidez a la hora de hacer / restaurar el backup
```

Debido a que SimpleBackup da problemas en el momento de restaurar archivos y carpetas, no es fiable 100%. El candidato a Guadalinex V7 es ***Back In Time***


