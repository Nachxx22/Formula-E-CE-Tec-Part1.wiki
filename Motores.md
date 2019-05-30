La programación de los motores se basa en los comandos digitalWrite el cual se encargara de mandar una señal digital a través de uno de los [pines](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/Pines) del NodeMCU que hará encender el motor, dependiendo si queremos que avance, retroceda, gire a la derecha o gire a la izquierda sera el pin que tengamos que prender.

Mientras que tanto el analogWrite se encargara de mandar una señal analógica la cual llevara una cierta potencia para poder arrancar el motor y que empiece a moverse el carro, la velocidad de este dependerá de cuanta potencia haya sido puesta en el analogWrite. Es importante saber cual pin estemos usando debido a  que el definido como EnA es para los motores de potencia, mientras que el definido como EnB es solamente para las direccionales.

**IMPORTANTE** revisar la pagina [Pines](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/Pines) para saber como están definidos cada uno de los pines y su funcionalidad. y también en [Data y Motores](https://github.com/Njdream/Formula-E-CE-Tec-Part1/blob/master/Data%20y%20Motores.txt) aparece como se debe usar el LOW o HIGH dependiendo de lo que queramos que haga 

Para poder utilizar los motores de potencia será el comando **pwm:valor;**  , siendo valor el numero que tengamos pensado como la potencia que le queremos mandar a los motores.
1. cuando esta es positiva y mayor que 0 irá para adelante
1. Cuando sea igual que 0 se detendrá y se apagaran los motores
1. Cuando el numero sea negativo y menos que 0 el carro ira hacia atrás

[click para volver a NodeMCU](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/NodeMCU)