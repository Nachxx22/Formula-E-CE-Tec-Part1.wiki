**Restricciones**
* Python debe ser la versión 3.7 para poder funcionar correctamente el cliente si no ocasionara problemas por las diferentes librerías utilizadas
* Arduino tiene que tener instalado la librería de ESP8266 para poder utilizar el NodeMCU correctamente
* La batería y la fotocelda no dan un dato muy correcto debido a que las entradas que se utilizan del NodeMCU no son totalmente analógicas y no pueden hacer la lectura del voltaje correctamente
* Los patrones no se harán al 100% correcto, esto refiriéndose a que sea visualmente notables la mayoría de los patrones debido a que el carro tiene una potencia para acelerar limitada y también para girar, además de que después de diferentes pruebas llegamos a la conclusión que dependiendo del piso el carro se moverá más rápido o más lento esto debido al tipo de piso, ya sea liso, o un poco más poroso le complicara el trabajo a los motores de mover las llantas correctamente

**Recomendaciones**

* Utilizar un Arduino Uno debido a que este tiene muchas más entradas analógicas para poder hacer las lecturas correctamente de la fotocelda y de las baterías por separado y así no ocasionar que se lea parte del voltaje de la de 9 voltios y todo el voltaje de las baterías que suman 6 voltios
* Conseguir un carro con mejor potencia y llantas mejores para que no suceda el problema de que los patrones no se pueden hacer correctamente al 100% debido al suelo
*  Conseguir un lugar liso donde se puedan realizar las pruebas de los patrones, y de velocidad para que no se tenga que estar probando en diferentes lugares hasta encontrar uno correcto y luego tener que cambiar todas las potencias cada vez que se cambia de lugar de pruebas
