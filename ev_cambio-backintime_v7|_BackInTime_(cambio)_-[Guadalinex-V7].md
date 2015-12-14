Para evaluar el cambio de la aplicación para Backup de Guadalinex V6 (BackInTime) haremos la pruebas con un equipo con Ubuntu Lucid Lynk Beta1, el cual tiene el siguiente sistema de ficheros:

{ gparted-backups.png?500x400 }}


Nota: El directorio /home ha sido rellanado con imágenes iso, videos, documentos, etc.


Se van a evaluar las siguientes aplicaciones:


 * [Deja Dup] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Deja_Dup-%5BGuadalinex-V7%5D) (Barajada por Ubuntu)
 * [Back In Time] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Back_In_Time-%5BGuadalinex-V7%5D) (Barajada por ubuntu / en Guadalinex V6)
 * [UniSon]  (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/UniSon-%5BGuadalinex-V7%5D) 
 * [SimpleBackup] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/SimpleBackup-%5BGuadalinex-V7%5D) 
 * [Luckybackup] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Luckybackup-%5BGuadalinex-V7%5D) 
 * [Flyback] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Flyback-%5BGuadalinex-V7%5D) (Propuesta en el ECG) **(NO SE HA PODIDO PROBAR)**
 * [TimeVault] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/TimeVault-%5BGuadalinex-V7%5D) (Propuesta en el ECG) **(NO SE HA PODIDO PROBAR)**


Para la evaluación se van a seguir los siguientes criterios:
 * Aplicación mas sencilla de utilizar
 * Programación de horarios para efectuar el backup
 * Posibilidad de restaurar backup's de BackInTime (Aplicación de GuadalinexV6)
 * Tiempo en realizar y restaurar backup's
 * Peso backups
 * Directorios de destino/origen a la hora de guardar/realizar backup's


Conclusión
===

Teniendo en cuenta los criterios anteriores y sobre todo el proceso de restauración los dos candidatos son:
 * SimpleBackup
 * Back In Time

Entre estos dos los puntos fuertes de cada uno son:
 * SimpleBackup
   
   Facilidad de uso 
   Mas posibilidades para programar (horas, minutos, etc..)

 * Back In Time
   
   Fiabilidad a la hora de restaurar 
   Rapidez a la hora de hacer / restaurar el backup


Debido a que SimpleBackup da problemas en el momento de restaurar archivos y carpetas, no es fiable 100%. El candidato a Guadalinex V7 es __**Back In Time**__
