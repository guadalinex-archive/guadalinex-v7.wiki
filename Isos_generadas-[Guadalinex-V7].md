
Isos generadas
=====

Las isos generadas se encuentran en la maquina virtual gensys

 * Si tenemos puertos abiertos contra distromatic-2:

 scp -P 2232 gensys@distromatic-2:/var/gensys/live-helper/guadalinexv7/binary.iso .

 * Si no 
 En distromatic-2:
 
 scp gensys@gensys:/var/gensys/live-helper/guadalinexv7/binary.iso /tmp/
 
En tu máquina:

 scp distromatic@distromatic-2:*tmp/binary.iso .
