tipo de discos:

IDE: Integrated Drive Electronics
ATA
Serial-ATA

Arreglos de discos:
data striping: es una tecnica de divider de manera logica la informacion secuencial.
Mirroring: cuando hago replicacion de la info en otro disco, aunque no esten fisicamente juntos, tener infode un disco y hacer copia de esta en otro disco.
bit de paridad: bit agrgado al final de un string de un codigo binario que indica si el numero de bits en en el string:

bit de paridad par: 1 si el numero de unos en la cadena es impar
bit de paridad impar: 1 si la cantidad de unos es par
RAIDs
RAID 0: sin tolerancia a fallos. si falla uno, falla el arreglo entero, acceso paralelo, se ocupan minimo 2 discos para dividir la info.

RAID 1: Mirroring:guardar la misma info en los dos discos, no hay paridad, no hay striping, la info se escribe de forma identica en los 2 discos, al menos 2 discos. redundancia: tolerancia a fallas. 

RAID 2: no es muy usado, existe implemtacion. stripng de nivel de bit

RAID 3: striping a nivel de bit, pridad dedicada, rotacion sincronizada de los discos.

RAID 4: 