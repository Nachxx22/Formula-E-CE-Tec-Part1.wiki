NodeMCU


**Potencia del motor trasero**
* El pin D3 se define como In1 que una vez encendido hará que el carro retroceda, el pin D2 (In2) tiene que estar apagado
* El pin D2 se define como In2 que una vez encendido hará que el carro avance,el D3 (In1) tiene que estar apagado
* El pin D4 se define como EnA que una vez encendido recibirá un numero el cual sera la potencia que tenga para avanzar o retroceder, esto debido a que es una salida analógica, este no puede recibir una potencia negativa.
* **IMPORTANTE** Para que el carro se detenga tiene que estar In1, In2 apagados y EnA con una potencia de 0
> 
> 
**Dirección del motor delantero**
* El pin D1 se define como In3 que una vez encendido hará que el motor delantero gire hacia la derecha, el pin D0 (In4) tiene que estar apagado
* El pin D0 se define como In4 que una vez encendido hará que el motor delantero gire hacia la izquierda, el pin D1 (In3) tiene que estar apagado
* El pin D5 se define como EnB recibirá una potencia predeterminada para no correr riesgos de dañar el motor de direcciones, esta potencia definirá que tanto girara el motor dependiendo la dirección dada por los Pines D1 (In3) Y D0 (In4)
* **IMPORTANTE** Para que el carro vaya en dirección recta los pines In3, In4 tienen que estar apagados y EnB con una potencia de 0

**Fotoresistencia Y Luces**
* Para la Fotoresistencia se usara el pin D7 definido como ldr el cual hará una lectura analógica para ver cuanta luz esta recibiendo la Fotoresistencia
* Para las luces o Leds se utilizara los pines D6 definido como ab y D8 definido como clk los cuales servirán para enviar la variable data la cual esta convertida en un Byte para poder enviar correctamente los bits necesarios, los cuales en este caso se enviaran 8 bits pero se trabaja solo con 6 bits debido a que el carro cuenta solo con 6 luces