Las luces se controlaran a través del registro de corrimiento el cual recibe un número convertido en Byte el cuál contiene 8 bits pero solo trabajaremos con 6bits  de esos bits, se usara el comando ShiftOut que tiene Arduino para enviar este data al registro de corrimiento y pueda encender las luces según sea necesario.
Hay diferentes comandos para encender las distintas luce, estos son:

**Frontales**
*  para encenderlas es **lf:1;** y para apagarlas es **lf:0;**

**Traseras**
* Para encenderlas es **lb:1;** y para apagarlas es **lf:0;**

**Direccional izquierda**
*  Para encenderla es **lr:1;** y para apagarla es **lf:0;**

**Direccional izquierda**
* Para encenderla es **ll:1;** y para apagarla es **lf:0;**

En el [Data y Motores](https://github.com/Njdream/Formula-E-CE-Tec-Part1/blob/master/Data%20y%20Motores.txt) se encuentra la manera en que enviamos la Data según cada luz

**IMPORTANTE** la manera de encender las luces en orden será segun hayamos utilizado MSBFIRST que sería el bit más significativo al de menos significativo (de izquierda a derecha) o LSBFIRST que sería del bit menos significativo al más significativo (de derecha a izquierda)

[click para volver a NodeMCU](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/NodeMCU)