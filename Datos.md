Los datos que vayan a dar no son completamente exactos, debido a las entradas que fueron un poco complicadas de trabajar y no son al 100% para conseguir la información correcta que seria 100% analógica de las 2 baterías

El comando para la fotocelda es **datos:luz;** la cuál dará:
1. 1023 si hay luz
1. 0 si hay luz

**IMPORTANTE** No funciona correctamente

El comando para la batería es **bateria:;** 
* la cual dará el porcentaje de batería que queda de las baterías doble AA que suman 6 voltios entre sí y la parte negativa de las 9 voltios, este resultado lo da a través de un analogRead y también por una aritmética que dice si el 100% es 1023, calcula el porcentaje según lo que nos dé el analogRead. No da los exactos correctos ya que la entrada analogica al parecer no da números muy buenos para la aritmética, pero fue la única que logramos que funcionara mejor

[click para volver a NodeMCU](https://github.com/Njdream/Formula-E-CE-Tec-Part1/wiki/NodeMCU)