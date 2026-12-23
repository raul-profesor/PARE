---
lang: es
---

# Fundamentos de las LAN inalámbricas

Este capítulo cubre

+ Los retos de usar el aire como medio de comunicación
+ Las características de la radiofrecuencia
+ Los estándares de LAN inalámbricas tal como los define IEEE 802.11
+ Cómo conectar dispositivos inalámbricos usando distintos tipos de conjuntos de servicios

Ya es hora de sacar las comunicaciones de sus ataduras cableadas y explorar un nuevo medio de comunicación: el aire. Así como los cables de par trenzado de cobre y de fibra óptica de vidrio proporcionan un medio para transmitir mensajes codificados mediante electricidad y luz, el aire que os rodea (o, más precisamente, el espacio que os rodea y que casualmente está lleno de aire) proporciona un medio alternativo para transmitir mensajes mediante ondas electromagnéticas.

En este capítulo y en los tres que lo siguen trataré diversos aspectos de las LAN inalámbricas tal como las define IEEE 802.11, más conocido como Wi-Fi. Este capítulo comienza tratando los conceptos fundamentales de las LAN inalámbricas y la forma en que los dispositivos se comunican mediante ondas de radiofrecuencia.

Las LAN cableadas tal como las define IEEE 802.3, más conocido como Ethernet, han sido un tema principal de ambos volúmenes de este libro hasta este punto, y con buena razón: Ethernet es la tecnología dominante que se usa en las conexiones de red cableadas modernas. Ethernet define estándares en las Capas 1 y 2 del modelo TCP/IP: los cables físicos, los métodos para codificar las señales de datos a través de estos cables, el formato de trama Ethernet y otras funciones diversas.

Las LAN inalámbricas están definidas por IEEE 802.11. Al igual que Ethernet, 802.11 define estándares en las Capas 1 y 2 del modelo TCP/IP: las frecuencias precisas que se pueden usar para las LAN inalámbricas, cómo codificar las señales de datos en ondas electromagnéticas a través del aire, el formato de trama 802.11, etc.

A veces se abrevia *wireless LAN* como WLAN. Tanto *wired* como *wireless* empiezan por W, así que eso puede parecer confuso, pero a una LAN cableada normalmente se le llama simplemente LAN.

La figura 1 demuestra el papel similar de Ethernet y 802.11: ambos abordan cómo enviar un mensaje a otro dispositivo conectado al mismo medio físico. Gracias a la naturaleza modular del modelo TCP/IP, la Capa 3 y las superiores funcionan exactamente igual independientemente de qué protocolos de Capa 1/2 se usen.

![](img/wireless1.png)

/// figura
Ethernet y 802.11 cumplen funciones similares: cómo enviar un mensaje a otro dispositivo a través de un medio físico determinado. La Capa 3 y las superiores funcionan exactamente igual, independientemente de los protocolos de Capa 1/2 que se usen.
///

## ¿Qué es el Wi-Fi?

La mayoría de la gente conoce las LAN inalámbricas 802.11 con el nombre de Wi-Fi. Sin embargo, Wi-Fi no es un nombre oficial usado por el IEEE; es una marca registrada de la Wi-Fi Alliance, una organización que prueba y certifica equipos para verificar el cumplimiento de los estándares 802.11. Una organización cuyos productos superan el proceso de pruebas y certificación puede marcar sus equipos como «Wi-Fi Certified». El objetivo de este proceso es garantizar la interoperabilidad entre dispositivos de distintos fabricantes (aunque el hecho de que un dispositivo no tenga la certificación Wi-Fi no significa necesariamente que sea incompatible con otros dispositivos). En aras de la exactitud, evitaré el nombre Wi-Fi a menos que me refiera específicamente a las certificaciones de la Wi-Fi Alliance.

## Comunicaciones inalámbricas

### Los retos de las comunicaciones inalámbricas

Los cables Ethernet de cobre y de fibra óptica son medios delimitados: las señales quedan confinadas en los cables, lo que proporciona una vía controlada para la transmisión de datos. Este límite físico ofrece ciertas ventajas en cuanto a seguridad (sólo el dispositivo del otro extremo del cable recibe la señal) y en cuanto a la consistencia de la señal (la señal es menos susceptible a las interferencias).

En cambio, el aire que se usa para transmitir señales inalámbricas es un medio no delimitado. A diferencia de las conexiones cableadas, las señales inalámbricas se propagan libremente en el espacio abierto, irradiando en todas direcciones desde la fuente. La naturaleza no delimitada de las comunicaciones inalámbricas da lugar tanto a oportunidades como a retos. Por un lado, permite una mayor movilidad y flexibilidad, ya que los dispositivos no necesitan estar conectados físicamente mediante un cable de red. Sin embargo, también plantea diversos retos. He aquí algunos ejemplos clave:

+ Todos los dispositivos que se encuentran dentro del alcance de un dispositivo inalámbrico reciben las señales de ese dispositivo.
+ Los dispositivos inalámbricos deben competir por el tiempo al aire.
+ Las interferencias de señal pueden ser un problema importante.
+ Las comunicaciones inalámbricas están reguladas por diversos organismos internacionales y nacionales.
+ Se debe tener en cuenta el área de cobertura de la señal inalámbrica.

A continuación repasaré cada uno de estos retos. En primer lugar, todos los dispositivos que se encuentran dentro del alcance suficiente de un dispositivo inalámbrico reciben las señales de ese dispositivo. De hecho, a veces se compara la comunicación inalámbrica con la comunicación cableada a través de un hub Ethernet: todos los dispositivos conectados a un hub reciben todas las tramas de los demás dispositivos conectados al hub. La figura 2 muestra esta similitud.

Esto significa que la privacidad de los datos dentro de una LAN inalámbrica es una preocupación mayor que en una LAN cableada. Por este motivo, las comunicaciones suelen cifrarse, incluso dentro de una LAN; más adelante trataré con más detalle la seguridad de las LAN inalámbricas.

![](img/wireless2.png)

/// figura
Al igual que las tramas se inundan a todos los dispositivos conectados a un hub, todos los dispositivos dentro del alcance de un dispositivo inalámbrico reciben sus señales.
///

Otra consecuencia de usar un medio no delimitado es que los dispositivos deben funcionar en modo semidúplex; sólo un dispositivo puede transmitir a la vez, o sus señales colisionarán. Los dispositivos inalámbricos deben competir por el tiempo al aire (*airtime*): compiten por la oportunidad de transmitir datos a través de un medio compartido. Esta naturaleza semidúplex es un factor importante en por qué las redes inalámbricas a menudo no igualan las velocidades de las redes cableadas que usan switches (que funcionan en modo dúplex completo).

Mientras que los dispositivos cableados conectados a un hub usan el Acceso múltiple con detección de portadora y detección de colisiones (CSMA/CD) para detectar las colisiones y recuperarse de ellas, los dispositivos inalámbricos usan un protocolo similar llamado Acceso múltiple con detección de portadora y evitación de colisiones (CSMA/CA). La figura 3 muestra una versión simplificada del proceso CSMA/CA. Después de preparar una trama para su transmisión, el dispositivo escucha para comprobar si el canal está libre. Si el canal está ocupado, el dispositivo esperará un periodo de tiempo aleatorio (corto) antes de comprobarlo de nuevo. El dispositivo transmitirá la trama sólo cuando detecte que el canal está libre.

![](img/wireless3.png)

/// figura
El proceso CSMA/CA. Para evitar colisiones, un dispositivo escucha para asegurarse de que el canal está libre antes de transmitir una trama.
///

Aunque CSMA/CA intenta evitar las colisiones, si dos dispositivos llegan a transmitir simultáneamente, las tramas pueden colisionar igualmente, lo que da lugar a una señal incoherente. En tal caso, los dispositivos tendrán que retransmitir sus tramas.

El tercer reto de las comunicaciones inalámbricas es la interferencia de señal, que puede afectar significativamente al rendimiento de la red. Por ejemplo, las LAN inalámbricas de oficinas, casas o apartamentos vecinos que funcionan en los mismos rangos de frecuencia o en rangos que se solapan pueden causar interferencias. La interferencia puede alterar la claridad y la integridad de la señal, lo que provoca errores de transmisión de datos y reduce el rendimiento de la red en la LAN. Gestionar las interferencias es un aspecto crítico del diseño de redes inalámbricas y requiere una selección cuidadosa de los canales.

No son sólo las otras redes 802.11 las que pueden causar interferencias; otros dispositivos como hornos microondas, teléfonos inalámbricos y dispositivos Bluetooth que funcionan en el mismo rango de frecuencia pueden perturbar las comunicaciones de la LAN inalámbrica.

Otro reto surge del complejo panorama de las normativas nacionales e internacionales. Cada país tiene su propio organismo regulador, como la Comisión Federal de Comunicaciones (FCC) de Estados Unidos, que regula el uso de las radiofrecuencias y establece estándares para las comunicaciones inalámbricas. Estas normativas son necesarias para gestionar el espectro electromagnético y evitar interferencias entre los distintos tipos de servicios, como las señales de telefonía móvil, las comunicaciones por satélite y las LAN inalámbricas.

Aunque los organismos internacionales como la Unión Internacional de Telecomunicaciones (ITU) trabajan para coordinar la asignación del espectro de radiofrecuencia entre los países y garantizar un uso coherente, todavía hay diferencias entre países, y cumplir estas normativas es una obligación legal. Por este motivo, el equipo de red inalámbrica que se usa en un país podría estar legalmente prohibido en otro.

El último reto que consideraré es el área de cobertura de la señal de una LAN inalámbrica. Al igual que en las LAN cableadas se debe tener en cuenta la longitud del cable, en las LAN inalámbricas el área de cobertura es una consideración esencial. A medida que las señales inalámbricas se propagan por el espacio, pierden fuerza; esto se denomina pérdida de trayectoria en el espacio libre (FSPL). Además del FSPL, las señales pueden verse influidas por diversos factores, entre ellos la reflexión en las superficies, la difracción alrededor de los obstáculos, la dispersión debida a las irregularidades del medio y otros.

### ¿Hasta dónde llegan las señales inalámbricas?

La verdadera pregunta aquí es: «¿Hasta dónde puede llegar una señal inalámbrica y mantener la fuerza suficiente para que el receptor distinga eficazmente la señal del ruido de fondo y descodifique la información?». En interiores, esto suele ser de hasta 150 pies (46 metros). En exteriores, puede superar los 300 pies (91 metros), pero estas distancias varían enormemente en función de factores como la frecuencia de la señal, la potencia del transmisor, el tipo de antena y las condiciones ambientales, como las obstrucciones físicas.

### Comportamiento de las ondas

Las ondas electromagnéticas que se usan para codificar las señales inalámbricas se ven influidas por los medios que atraviesan y por los objetos que encuentran. En esta sección examinaré cinco fenómenos que deben tenerse en cuenta en el diseño de una LAN inalámbrica, como muestra la figura 4.

![](img/wireless4.png)

/// figura
Entre los fenómenos que afectan al comportamiento de las ondas electromagnéticas se encuentran la absorción por un medio, la reflexión en las superficies, la refracción (desviación) cuando las ondas atraviesan un medio, la difracción alrededor de los obstáculos y la dispersión por irregularidades.
///

La absorción se produce cuando una onda atraviesa un medio y se convierte en calor, lo que debilita la señal. Por ejemplo, una señal inalámbrica que atraviesa una pared puede sufrir una atenuación considerable, especialmente si la pared está hecha de un material denso. Esto puede impedir que los dispositivos al otro lado de la pared reciban una señal coherente.

La atenuación es el debilitamiento de una señal.

La reflexión se produce cuando una onda rebota en una superficie en lugar de atravesarla; es el mismo fenómeno que la luz reflejándose en un espejo. Las superficies metálicas son culpables habituales, ya que reflejan las ondas de radio en gran medida. La reflexión es la razón por la que la recepción inalámbrica suele ser mala en los ascensores; la señal rebota en el metal y muy poca penetra en el ascensor.

La refracción se produce cuando una onda pasa de un medio a otro con una densidad diferente, lo que altera la velocidad de la onda y hace que se desvíe. Un ejemplo cotidiano habitual de refracción es el desplazamiento aparente de la posición de un objeto sumergido en agua cuando se observa desde arriba; esto se debe a que las ondas de luz se desvían al pasar del agua al aire.

La difracción es la desviación y propagación de las ondas alrededor de los bordes de un obstáculo, como una pared. Esto permite la comunicación inalámbrica incluso cuando no hay una línea de visión despejada entre el transmisor y el receptor. En entornos urbanos, la difracción a menudo permite que las señales lleguen al nivel de la calle y a zonas interiores que no están a la vista directa de la torre de telefonía móvil o del punto de acceso inalámbrico.

El último fenómeno es la dispersión, que se produce cuando una onda encuentra una superficie o un medio con irregularidades que hacen que la onda se propague de forma errática. Las causas habituales de dispersión son el polvo, el smog, el vapor de agua y las superficies con textura. La dispersión puede causar atenuación de la señal, ya que dispersa la energía de la señal en diversas direcciones.

Al diseñar una LAN inalámbrica, es esencial tener en cuenta los distintos comportamientos de las ondas que afectan a las señales inalámbricas. La absorción por las paredes, la reflexión en las superficies, la refracción a través de distintos medios, la difracción alrededor de los obstáculos y la dispersión debida a las irregularidades influyen todos ellos en la cobertura y la fiabilidad de una red inalámbrica.

!!!tip "Consejo"
    No se espera que seáis capaces de diseñar una LAN inalámbrica que tenga en cuenta todos estos factores. Sin embargo, deberíais tener un conocimiento básico de cada uno de ellos.

## Radiofrecuencia

Para enviar una señal inalámbrica, un dispositivo aplica una corriente eléctrica alterna a una antena, que a su vez produce campos electromagnéticos fluctuantes que se irradian como ondas; éstas se denominan ondas electromagnéticas. Dos medidas clave de una onda electromagnética son su amplitud y su frecuencia.

### Amplitud y frecuencia

La amplitud y la frecuencia son dos características fundamentales de las ondas electromagnéticas. La amplitud mide la fuerza máxima de los campos eléctrico y magnético de una onda y está asociada a la cantidad de energía que transporta la onda; en términos básicos, una mayor amplitud significa una señal más fuerte. Si la amplitud de una señal es demasiado baja, el receptor no podrá distinguir un mensaje coherente de la señal. La figura 5 muestra dos ondas con distinta amplitud: la onda representada por la línea continua tiene una amplitud mayor que la de la línea de puntos.

![](img/wireless5.png)

/// figura
Las ondas de mayor amplitud transportan señales más fuertes, lo que se indica con una mayor intensidad de los campos eléctrico y magnético.
///

La figura 5 sólo muestra el campo eléctrico de cada onda, pero cada una tiene un campo magnético equivalente (de ahí el nombre de onda electromagnética) que oscila perpendicularmente al campo eléctrico.

La frecuencia mide la rapidez con la que oscila la intensidad de los campos eléctrico y magnético de la onda y se mide en hercios (Hz), el número de oscilaciones por segundo. Al igual que los bits y los bytes, los hercios se suelen medir en miles, millones, miles de millones y billones (o incluso más):

| Unidad | Nombre       | Ciclos por segundo  |
| ------ | ------------ | ------------------- |
| kHz    | kilohercio   | 1000                |
| MHz    | megahercio   | 1.000.000           |
| GHz    | gigahercio   | 1.000.000.000       |
| THz    | terahercio   | 1.000.000.000.000   |

/// tabla
Unidades de medida de la frecuencia
///

La figura 6 muestra dos ondas con distinta frecuencia: la onda representada por la línea de puntos tiene una frecuencia mayor que la de la línea continua. Fijaos en que, a pesar de tener frecuencias diferentes, las ondas tienen amplitudes idénticas.

![](img/wireless6.png)

/// figura
Las ondas de mayor frecuencia oscilan a un ritmo mayor. La frecuencia se mide en hercios (Hz), que es el número de oscilaciones por segundo.
///

Un concepto relacionado es el periodo, que es el tiempo que tarda una oscilación completa. La figura 7 muestra una onda con una frecuencia de 4 Hz y, por lo tanto, un periodo de 0,25 segundos: cada oscilación tarda 0,25 segundos.

![](img/wireless7.png)

/// figura
Una onda con una frecuencia de 4 Hz. Esto significa que completa cuatro oscilaciones completas cada segundo, lo que da lugar a un periodo de 0,25 segundos por oscilación.
///

En el contexto de las ondas de radio, la frecuencia determina la posición de una onda dentro del espectro electromagnético y tiene un gran efecto en el comportamiento de la señal a medida que se propaga por el aire y por otros medios. En las LAN inalámbricas, las frecuencias más altas suelen permitir velocidades de transferencia de datos mayores y están menos saturadas de otros dispositivos inalámbricos. Sin embargo, también son más susceptibles a la absorción por los obstáculos. Por otro lado, las frecuencias más bajas atraviesan mejor los obstáculos y, por lo tanto, pueden cubrir distancias mayores. Sin embargo, las frecuencias más bajas suelen permitir velocidades de transferencia menores y están más saturadas de otros dispositivos inalámbricos. En la siguiente sección examinaré los conceptos de espectro electromagnético, la posición de la radiofrecuencia en el espectro y las distintas bandas y canales que usan las LAN inalámbricas 802.11.

### Bandas y canales de RF

El espectro electromagnético es todo el rango de radiación electromagnética, como la radio AM y FM, la luz ultravioleta, los rayos X y los rayos gamma. La figura 8 muestra el espectro electromagnético y la posición de la radiofrecuencia dentro de él.

![](img/wireless8.png)

/// figura
El espectro electromagnético y ejemplos de distintos tipos de ondas. La radiofrecuencia va aproximadamente de 20 kHz a 300 GHz.
///

La figura 8 está diseñada para mostrar una progresión general de frecuencias más bajas a más altas a lo largo del espectro electromagnético. La posición de cada ejemplo no representa su valor de frecuencia exacto.

La radiofrecuencia (RF) es un segmento del espectro electromagnético definido generalmente como el rango que va aproximadamente de 20 kHz a 300 GHz. La RF se usa para diversos fines, desde la radio AM y FM hasta las microondas y el radar. Sin embargo, lo más relevante para este capítulo son las LAN inalámbricas 802.11. Dentro del rango de RF se usan tres bandas para las LAN inalámbricas: la banda de 2,4 GHz, la banda de 5 GHz y la más reciente banda de 6 GHz, incorporada a las LAN inalámbricas en 2020.

Una banda es un rango específico de frecuencias, como la banda de radio AM, la banda de radio FM y las bandas de LAN inalámbricas 802.11.

#### La banda de 2,4 GHz

La banda de 2,4 GHz abarca de 2,4 a 2,495 GHz y se usa ampliamente para las comunicaciones inalámbricas debido a su frecuencia más baja, que permite una mejor penetración a través de los obstáculos en comparación con las bandas de 5 GHz y 6 GHz. Sin embargo, esta banda también se usa para otras tecnologías, como Bluetooth, los hornos microondas, los teléfonos inalámbricos y muchas otras. Esto significa que a veces puede estar saturada, lo que provoca congestión e interferencias.

La banda de 2,4 GHz se divide en 14 canales individuales. Al igual que una banda, un canal es un rango específico de frecuencias: podéis pensar en un canal como una división más pequeña de una banda. Para que se produzca la comunicación inalámbrica, tanto el dispositivo transmisor como el receptor deben estar sintonizados en el mismo canal, lo que les permite «hablar» y «escuchar» en el mismo rango de frecuencias.

Cada canal tiene una frecuencia central definida y un ancho estándar de 20 MHz, aunque los estándares más antiguos usan 22 MHz. Los dispositivos inalámbricos se comunican usando estos canales, por lo que una selección cuidadosa del canal es crítica para minimizar las interferencias. La figura 9 muestra los 14 canales de la banda de 2,4 GHz (no tenéis que memorizar los valores de las frecuencias centrales).

![](img/wireless9.png)

/// figura
Canales de la banda de 2,4 GHz. Hay 14 canales en total. Debido a que muchos canales de la banda de 2,4 GHz se solapan, deberían usarse los canales 1, 6 y 11 para evitar interferencias.
///

!!!warning "Advertencia"
    No todos los canales de la banda de 2,4 GHz se pueden usar en todos los países. Por ejemplo, en Estados Unidos y Canadá normalmente sólo se permiten los canales 1 a 11, mientras que la mayoría de los países permiten del 1 al 13. El canal 14 está permitido en Japón, pero sólo cuando se usa un estándar 802.11 más antiguo.

Como muestra la figura 9, hay un solapamiento considerable entre los canales de 2,4 GHz. En una LAN inalámbrica que necesita varios AP para tener una cobertura completa, es importante usar canales que no se solapen para evitar interferencias. Si puntos de acceso adyacentes usan el mismo canal, los dispositivos no sólo tienen que competir por el tiempo al aire con otros dispositivos que usan el mismo punto de acceso, sino también con los dispositivos que usan los puntos de acceso vecinos. Se recomiendan los canales 1, 6 y 11, como se destaca en la figura 9. Sin embargo, en los países que permiten hasta el canal 13, también es posible una disposición que use los canales 1, 5, 9 y 13. La figura 10 muestra ambas disposiciones.

![](img/wireless10.png)

/// figura
Opciones de distribución de canales no solapados en la banda de 2,4 GHz. Cada hexágono representa el área de cobertura de un punto de acceso inalámbrico.
///

!!!tip "Consejo de examen"
    Las ideas clave que debéis retener son que la banda de 2,4 GHz utiliza canales que se solapan y que deberíais usar una distribución 1-6-11 para evitar interferencias (la distribución 1-5-9-13 también es posible en la mayoría de los países fuera de Estados Unidos y Canadá).

#### La banda de 5 GHz

La banda de 5 GHz, que abarca aproximadamente de 5,150 a 5,895 GHz (según el país), es la segunda banda de frecuencias usada ampliamente para las LAN inalámbricas. En comparación con la banda de 2,4 GHz, la de 5 GHz está generalmente menos saturada y no es tan propensa a las interferencias de los dispositivos domésticos comunes.

Sin embargo, las señales de la banda de 5 GHz no atraviesan las paredes y otras barreras tan bien como las de la banda de 2,4 GHz. Esto puede ser tanto una ventaja como un inconveniente. Por el lado bueno, significa que las señales de 5 GHz de habitaciones y edificios vecinos tienen menos probabilidades de causar interferencias. Por el lado malo, esto puede limitar el área de cobertura de las señales de 5 GHz.

A diferencia de la banda de 2,4 GHz, los canales de la banda de 5 GHz no se solapan cuando se usa el ancho estándar de 20 MHz, lo que simplifica el proceso de selección de canales al configurar varios puntos de acceso inalámbricos. Estos canales se pueden combinar para formar canales más anchos de 40, 80 o 160 MHz, que permiten velocidades de transferencia de datos mayores (aunque el resultado es que hay menos canales disponibles). La figura 11 muestra los distintos canales de 5 GHz y demuestra cómo se pueden combinar para crear canales más anchos. El número escrito en cada canal es el número de canal que lo identifica. Los incluyo sólo como referencia; no tenéis que memorizarlos.

![](img/wireless11.png)

/// figura
Canales de la banda de 5 GHz. Los canales de veinte MHz se pueden combinar en canales más anchos de 40, 80 o 160 MHz para permitir mayores velocidades de transferencia de datos.
///

!!!warning "Advertencia"
    Los canales disponibles en la banda de 5 GHz pueden variar mucho según el país, por lo que los canales mostrados en la figura 11 no son válidos en todos los lugares.

#### La banda de 6 GHz

La banda de 6 GHz es la incorporación más reciente a las bandas de frecuencias de las LAN inalámbricas 802.11 y abarca de 5,925 GHz a 7,125 GHz (nótese que sus extremos inferior y superior están ambos fuera del rango de 6 GHz). Esta banda proporciona aún más canales no solapados que la banda de 5 GHz. El ancho de canal estándar es de 20 MHz, pero los canales se pueden combinar para formar canales más anchos de 40, 80, 160 o incluso 320 MHz, lo que mejora las velocidades de transferencia de datos. La figura 12 muestra los distintos canales de la banda de 6 GHz.

![](img/wireless12.png)

/// figura
Canales de la banda de 6 GHz. Los canales de 20 MHz se pueden combinar en canales más anchos de 40, 80, 160 o 320 MHz para permitir mayores velocidades de transferencia de datos. Nótese que hay cierto solapamiento entre los canales de 320 MHz.
///

La banda de 6 GHz se adoptó en 2020 en el estándar 802.11ax, mejor conocido como Wi-Fi 6E, y también en el nuevo estándar 802.11be (Wi-Fi 7). Debido a su adopción relativamente reciente, la banda de 6 GHz no está tan extendida como las bandas de 2,4 y 5 GHz. Sin embargo, se espera que alivie la congestión que existe en las otras bandas y que proporcione velocidades de transferencia de datos aún mayores.

### Estándares IEEE 802.11

Así como existen diversos estándares Ethernet 802.3 diseñados para adaptarse a distintos entornos y objetivos de red, con otros nuevos en desarrollo continuo para satisfacer las demandas cambiantes (como mayores velocidades), lo mismo puede decirse de la familia de estándares 802.11. La tabla 2 enumera las principales generaciones de estándares de LAN inalámbricas 802.11, empezando por el estándar 802.11 original, que se publicó en 1997.

| Estándar 802.11 | Generación Wi-Fi | Velocidad máxima (Mbps) | Banda de RF (GHz) |
| --------------- | ---------------- | ----------------------- | ----------------- |
| 802.11          | -                | 1–2                     | 2,4               |
| 802.11b         | -                | 1–11                    | 2,4               |
| 802.11a         | -                | 6–54                    | 5                 |
| 802.11g         | -                | 6–54                    | 2,4               |
| 802.11n         | Wi-Fi 4          | 72–600                  | 2,4/5             |
| 802.11ac        | Wi-Fi 5          | 433–6933                | 5                 |
| 802.11ax        | Wi-Fi 6          | 574–9608                | 2,4/5             |
| 802.11ax        | Wi-Fi 6E         | 574–9608                | 6                 |
| 802.11be        | Wi-Fi 7          | 1376–46120              | 2,4/5/6           |

/// tabla
Estándares de LAN inalámbricas IEEE 802.11
///

A partir del estándar 802.11n, cada nueva generación se ha comercializado como Wi-Fi X, siendo 802.11n el Wi-Fi 4. Aunque no son nombres oficiales, a 802.11, 802.11b, 802.11a y 802.11g a veces se les llama retroactivamente Wi-Fi 0, 1, 2 y 3, respectivamente.

Las velocidades de transferencia máximas que aparecen en la tabla 2 son máximos teóricos en condiciones ideales y no reflejan necesariamente el rendimiento que se puede conseguir realmente. Debido a la complejidad de las comunicaciones inalámbricas y a los diversos factores externos que pueden tener efecto, en las aplicaciones reales las velocidades de transferencia efectivas serán menores.


#### Escenario de examen

He aquí un ejemplo de cómo el examen podría poner a prueba vuestros conocimientos sobre los estándares 802.11. 

**P:** ¿En cuál de los siguientes estándares 802.11 es necesaria una selección cuidadosa de los canales para evitar interferencias entre AP vecinos? (seleccionad dos)

+ A. 802.11a
+ B. 802.11b
+ C. 802.11g
+ D. 802.11ac

Para responder correctamente a esta pregunta, necesitáis saber dos cosas: qué banda de frecuencias requiere una selección cuidadosa de los canales para evitar interferencias y qué estándares 802.11 usan esa banda. La banda de 2,4 GHz consta de canales con un solapamiento considerable, por lo que deberían usarse los patrones de canales 1-6-11 o 1-5-9-13 para evitar interferencias entre AP vecinos. De las cuatro opciones de la pregunta, los dos estándares que usan la banda de 2,4 GHz son 802.11b y 802.11g, así que las respuestas correctas son B y C.

## Conjuntos de servicios

Ahora que ya he tratado los conceptos básicos de las ondas electromagnéticas, las bandas de frecuencia de RF y los estándares 802.11, voy a considerar cómo los dispositivos inalámbricos pueden usar estas herramientas para comunicarse. En los estándares 802.11, un conjunto de servicios es un grupo de dispositivos que funcionan en la misma LAN inalámbrica y comparten el mismo identificador de conjunto de servicios (SSID), una etiqueta legible por humanos que identifica el conjunto de servicios. Hay cuatro tipos principales de conjuntos de servicios:

| Tipo                                                | Sigla | Descripción                                                                                                              |
| --------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------ |
| Conjunto de servicios básico independiente          | IBSS  | Una red entre iguales (*peer-to-peer*) en la que los dispositivos se comunican directamente (sin punto de acceso)         |
| Conjunto de servicios básico                        | BSS   | Los dispositivos se conectan a través de un único punto de acceso, formando el bloque de construcción básico de una LAN inalámbrica |
| Conjunto de servicios extendido                     | ESS   | Varios BSS enlazados, que proporcionan conectividad sin interrupciones en un área más amplia                              |
| Conjunto de servicios básico en malla               | MBSS  | Una red de AP interconectados que proporciona una cobertura flexible                                                       |

/// tabla
Tipos de conjuntos de servicios
///

Cuando usáis 802.11 (Wi-Fi) para conectaros a una red inalámbrica desde vuestro teléfono inteligente o portátil, el nombre de red que seleccionáis es el SSID de esa red.

### Conjunto de servicios básico independiente

Un conjunto de servicios básico independiente (IBSS), también llamado red inalámbrica ad hoc, está formado por dispositivos inalámbricos (portátiles, teléfonos inteligentes, etc.) que se comunican directamente entre sí. La figura 13 muestra un IBSS sencillo con el SSID «Jeremy's IBSS», formado por un teléfono inteligente y dos portátiles.

![](img/wireless13.png)

/// figura
Un IBSS de tres dispositivos. Los dispositivos pueden comunicarse directamente entre sí y compartir recursos.
///

Un IBSS es útil para configuraciones de comunicación rápidas y temporales. Por ejemplo, un IBSS se puede usar para compartir archivos o para jugar (aunque las LAN party son en gran parte cosa del pasado). Sin embargo, un IBSS no escala más allá de unos pocos dispositivos. En la mayoría de las LAN inalámbricas querréis usar cierta infraestructura de red: los puntos de acceso inalámbricos.

### Conjunto de servicios básico

Un conjunto de servicios básico (BSS) constituye el bloque de construcción fundamental de una LAN inalámbrica 802.11. En un BSS, los clientes inalámbricos se conectan a un punto de acceso inalámbrico (abreviado como WAP o AP), que coordina la comunicación entre los dispositivos y actúa como puerta de enlace a otros recursos de red, como una LAN cableada o internet.

Un cliente es cualquier dispositivo que se conecta a una LAN inalámbrica a través de un AP. Los estándares 802.11 usan el término estación para referirse a cualquier dispositivo con capacidad inalámbrica (incluidos los clientes y los AP), pero es un término más técnico que no es habitual en el uso cotidiano. Los productos de Cisco los llaman clientes.

La figura 14 muestra un BSS formado por un AP y tres clientes, que se comunican todos usando el canal 1 de la banda de 2,4 GHz. Los clientes conectados a AP1 no pueden enviar tramas directamente entre sí (incluso si están dentro del alcance de las señales unos de otros); deben enviar sus tramas a AP1, que reenviará las tramas a su destino.

El área alrededor de un AP en la que los clientes pueden comunicarse con éxito con él, es decir, el área de cobertura del AP, se denomina área de servicio básico (BSA) o celda.

El SSID del BSS, «Jeremy's Wi-Fi», es un nombre legible por humanos que sirve como identificador de la red para los usuarios. Los SSID no tienen por qué ser únicos. En su lugar, un identificador de conjunto de servicios básico (BSSID) sirve para identificar de forma única el BSS. Aunque varios BSS pueden usar el mismo SSID para crear un conjunto de servicios extendido (ESS) y ampliar así la cobertura, cada BSS tendrá un BSSID único; trataré los ESS en la siguiente sección.

![](img/wireless14.png)

/// figura
Un BSS formado por un AP y tres clientes. Los clientes no pueden enviar tramas directamente entre sí; deben comunicarse a través del AP.
///

El BSSID es la dirección MAC de la radio del AP. Las direcciones MAC son asignadas de forma única al dispositivo por el fabricante; no habrá dos dispositivos con la misma MAC.

#### Varios BSS

Un único AP es capaz de proporcionar más de un BSS. Por ejemplo, una empresa puede crear un BSS para el personal y un BSS para los invitados, aplicando a cada uno políticas de seguridad diferentes. Sin embargo, todos los BSS del AP deben usar el mismo canal: el canal en el que está sintonizada su radio. Por este motivo, crear varios BSS no ayuda a aliviar una LAN inalámbrica congestionada; todos los clientes del AP, independientemente del BSS, comparten el mismo canal.

La figura 15 muestra un AP que proporciona dos BSS. Nótese que, a pesar de que ambos BSS comparten la misma radio, cada uno tiene un BSSID único; esto se consigue normalmente incrementando en 1 la dirección MAC de la radio por cada nuevo BSS.

![](img/wireless15.png)

/// figura
Un AP que proporciona dos BSS para los clientes. Ambos usan el mismo canal. Cada BSS requiere un BSSID único. Los hosts sólo pueden comunicarse dentro de su BSS.
///

Muchos AP modernos tienen varias radios, lo que les permite proporcionar BSS en canales diferentes (normalmente, uno en cada una de las bandas de 2,4 y 5 GHz).

#### Sistema de distribución

La mayoría de las LAN inalámbricas no son redes independientes. Más bien, las LAN inalámbricas son una forma de que los clientes inalámbricos se conecten a la infraestructura de red cableada, lo que les permite comunicarse con hosts de otros BSS, con hosts de la LAN cableada, con sitios remotos a través de la WAN, a través de internet, etc. El estándar 802.11 denomina sistema de distribución (DS) a la infraestructura de red cableada. Aunque los diagramas anteriores omitían el DS, es raro encontrar una LAN inalámbrica sin DS. Sin un DS, los clientes inalámbricos de un AP sólo pueden comunicarse entre ellos; no tienen ninguna puerta de enlace a otras redes.

Además de su radio inalámbrica, cada AP tiene un puerto Ethernet mediante el cual puede conectarse al DS (normalmente a través de un switch). El AP actúa como un puente que conecta los dos medios: traduce las tramas 802.11 de los clientes inalámbricos a tramas Ethernet para enviarlas por la LAN cableada, y viceversa. La figura 16 muestra un AP conectado a un DS (representado por un único switch). El AP asigna cada SSID inalámbrico a una VLAN de la red Ethernet cableada.

![](img/wireless16.png)

/// figura
El DS conecta cada BSS al resto de la red, lo que permite a los clientes inalámbricos comunicarse con hosts fuera de sus BSS.
///

### Conjunto de servicios extendido

En una red SOHO, normalmente basta con un único AP (típicamente, un componente de un router inalámbrico). Sin embargo, en la mayoría de las sedes empresariales (es decir, una oficina), el alcance de un único AP no es suficiente para proporcionar cobertura de señal a toda la sede. Para ampliar una LAN inalámbrica más allá del alcance de un único AP se usa un conjunto de servicios extendido (ESS).

Un ESS enlaza varios BSS a través de un DS. Cada BSS de un ESS se identifica por su propio BSSID (la dirección MAC del AP), pero todos funcionan usando el mismo SSID. La figura 17 muestra un ESS formado por tres BSS.

![](img/wireless17.png)

/// figura
Un ESS formado por tres BSS. Cada BSS comparte el mismo SSID, pero tiene un BSSID único. Un cliente puede desplazarse entre los BSS de forma transparente (*roaming*).
///

Fijaos en que cada BSS usa un canal no solapado distinto para evitar interferencias; concretamente, el patrón 1-6-11 que traté anteriormente.

Para el usuario, el ESS aparece como una única red inalámbrica. Usando el ejemplo de la figura 17, una vez que un usuario se conecta a «Jeremy's Wi-Fi», puede moverse libremente por todo el espacio de la oficina sin necesidad de reconectarse manualmente a la red. A medida que el usuario se aleja del AP actual y su señal se debilita, el dispositivo cliente decidirá automáticamente cambiar a un nuevo AP con una señal más fuerte, uniéndose a su BSS en lugar del anterior. Este proceso de paso de un BSS a otro dentro de un ESS se denomina *roaming* (itinerancia).

Para ofrecer una experiencia de *roaming* transparente y sin pérdida temporal de conectividad, la celda de cada AP debería solaparse con las vecinas en torno a un 10 % a un 15 % (algunos recomiendan un 20 %).

### Conjunto de servicios básico en malla

En la mayoría de los casos, cada AP tiene su propia conexión cableada al DS. Pero en entornos en los que no es práctico o resulta demasiado costoso tender un cable Ethernet hasta cada AP, un conjunto de servicios básico en malla (MBSS) proporciona una solución flexible. Un MBSS conecta varios AP de forma inalámbrica, formando una malla de AP que puede retransmitir datos entre los clientes inalámbricos y el DS sin que cada AP necesite una conexión cableada al DS. La figura 18 ilustra un MBSS.

![](img/wireless18.png)

/// figura
Un MBSS es una malla de conexiones inalámbricas entre dos tipos de AP, los RAP y los MAP, que les permite retransmitir datos hacia y desde los clientes inalámbricos.
///

En un MBSS, un AP conectado al DS es un punto de acceso raíz (RAP), y un AP no conectado al DS es un punto de acceso de malla (MAP).

Idealmente, cada AP de un MBSS debería tener dos radios sintonizadas en dos canales diferentes: una dedicada a proporcionar un BSS para dar servicio a los clientes inalámbricos y otra dedicada a retransmitir tramas entre los clientes inalámbricos y el DS a través de la malla. Un AP de una sola radio puede participar en un MBSS, pero con un rendimiento muy reducido; su única radio tiene que realizar ambas tareas.

## Modos operativos adicionales del AP

Los AP pueden funcionar en diversos roles especializados además de simplemente proporcionar un BSS a los clientes inalámbricos. Un AP que participa en un MBSS es un ejemplo; además de proporcionar un BSS a los clientes inalámbricos, el AP forma una malla con otros AP para retransmitir tramas entre ellos. En esta sección veré tres modos operativos especializados más del AP: repetidor, puente de grupo de trabajo y puente de exterior.

### Repetidor

Un repetidor es un AP que se usa para ampliar el alcance de una red inalámbrica. Un AP configurado como repetidor toma la señal de un AP principal y la retransmite a zonas fuera del alcance de la celda del AP principal. Este modo es especialmente útil en casas u oficinas grandes, donde la cobertura de un único AP podría no ser suficiente. La figura 19 muestra un AP en modo repetidor (AP2) que amplía la celda de AP1.

Los AP repetidores pueden recordaros a un MBSS. Aunque tanto los AP repetidores como los AP de un MBSS amplían la cobertura inalámbrica, dan servicio a topologías de red diferentes y funcionan de forma distinta. Un AP repetidor suele ser un dispositivo independiente que amplía el alcance de un único AP sin necesidad de configuración o infraestructura adicionales. En cambio, un AP de malla forma parte de una red en malla más grande, en la que cada AP enruta el tráfico de forma inteligente por la mejor ruta dentro de una malla de AP interconectados.

![](img/wireless19.png)

/// figura
AP2, en modo repetidor, amplía la celda de AP1 repitiendo (retransmitiendo) las señales inalámbricas que recibe.
///

!!!warning "Advertencia"
    Un AP repetidor puede reducir significativamente el rendimiento de una LAN inalámbrica. Al retransmitir la señal del AP principal, el repetidor ocupa tiempo al aire adicional por cada paquete, lo que reduce el caudal global de datos de la red, es decir, la velocidad a la que se pueden transferir los datos por la red.

### Puente de grupo de trabajo

No todos los dispositivos tienen capacidades inalámbricas. Si uno de estos dispositivos necesita conectarse a la red, pero no es viable tender un cable hasta el switch más cercano, se puede usar un AP que funcione como puente de grupo de trabajo (WGB) para conectar el dispositivo cableado a una LAN inalámbrica. El dispositivo cableado se conecta al WGB mediante un cable Ethernet, y el WGB funciona como un cliente del AP principal en nombre del dispositivo cableado, permitiéndole participar eficazmente en la LAN inalámbrica a pesar de no tener capacidades inalámbricas. La figura 20 muestra cómo funciona.

![](img/wireless20.png)

/// figura
AP2, en modo WGB, funciona como un cliente de AP1 para proporcionar acceso a la red a PC1, que no tiene capacidades inalámbricas.
///

Un WGB puede dar soporte a varios dispositivos cableados, no sólo a uno. Sin embargo, si el AP principal (AP1 en la figura 20) no es un AP de Cisco, el WGB tendrá que funcionar en modo Universal WGB (uWGB), que sólo admite un único dispositivo cableado.

### Puente de exterior

Tender cableado entre edificios a lo largo de un campus o de una ciudad puede resultar bastante caro. Una alternativa es conectar sitios remotos de forma inalámbrica con AP que funcionen como puentes de exterior. Los puentes de exterior conectan LAN separadas a grandes distancias y son ideales para entornos de campus o metropolitanos, ya que conectan edificios sin necesidad de cableado físico. La figura 21 muestra una configuración de puente de exterior punto a punto que conecta dos sitios. Sin embargo, también es posible una configuración punto a multipunto, en la que varios sitios se conectan a un sitio central.

![](img/wireless21.png)

/// figura
Los AP que funcionan como puentes de exterior pueden conectar LAN de forma inalámbrica a grandes distancias.
///

Los puentes de exterior usan antenas direccionales para concentrar la señal inalámbrica, lo que permite mantener la intensidad de la señal a distancias mayores de lo que normalmente sería posible.

Los puentes de exterior se pueden establecer a lo largo de muchos kilómetros. Sin embargo, la distancia máxima varía enormemente en función del hardware y de diversas condiciones externas; por ejemplo, es esencial que haya una línea de visión despejada entre los dos AP.

## Resumen

+ Las LAN inalámbricas (a veces abreviadas como WLAN) están definidas por la familia de estándares IEEE 802.11. Ésta define estándares en las Capas 1 y 2 del modelo TCP/IP.
+ Los cables de cobre y de fibra óptica son medios delimitados; las señales quedan confinadas en los cables, lo que proporciona una vía controlada para la transmisión de datos.
+ El aire que se usa para transmitir señales inalámbricas es un medio no delimitado; las señales se propagan libremente en el espacio abierto, irradiando en todas direcciones desde la fuente.
+ Todos los dispositivos dentro del alcance de un dispositivo inalámbrico pueden recibir sus señales, lo que convierte la seguridad en una preocupación importante.
+ Los dispositivos inalámbricos deben competir por el tiempo al aire. Si dos dispositivos transmiten al mismo tiempo, se produce una colisión. Los dispositivos inalámbricos usan el Acceso múltiple con detección de portadora y evitación de colisiones (CSMA/CA) para evitar colisiones.
+ Las señales inalámbricas son vulnerables a las interferencias, por ejemplo, de LAN inalámbricas vecinas, hornos microondas, teléfonos inalámbricos y dispositivos Bluetooth.
+ La complejidad de las normativas nacionales e internacionales hace que no siempre se puedan usar los mismos dispositivos en distintos países.
+ El área de cobertura es una consideración esencial en las LAN inalámbricas. A medida que las señales inalámbricas se propagan por el espacio, pierden fuerza; esto se denomina pérdida de trayectoria en el espacio libre (FSPL). Los dispositivos no podrán recibir la señal si es demasiado débil.
+ Las ondas electromagnéticas se ven influidas por los medios que atraviesan y por los objetos que encuentran.
+ La absorción se produce cuando una onda atraviesa un medio y se convierte en calor, lo que provoca la atenuación (debilitamiento) de la señal.
+ La reflexión se produce cuando una onda rebota en una superficie.
+ La refracción se produce cuando una onda pasa de un medio a otro con una densidad diferente, lo que altera la velocidad de la onda y hace que se desvíe.
+ La difracción es la desviación y propagación de las ondas alrededor de los bordes de un obstáculo.
+ La dispersión se produce cuando una onda encuentra una superficie o un medio con irregularidades que hacen que la onda se propague de forma errática.
+ Para enviar una señal inalámbrica, un dispositivo aplica una corriente eléctrica alterna a una antena, que a su vez produce campos electromagnéticos fluctuantes que se irradian como ondas; éstas se denominan ondas electromagnéticas.
+ La amplitud es la fuerza máxima de los campos eléctrico y magnético de una onda y está asociada a la cantidad de energía que transporta la onda; una mayor amplitud significa una señal más fuerte.
+ La frecuencia mide cuántas veces oscila la intensidad de los campos eléctrico y magnético de la onda y se mide en hercios (Hz), es decir, oscilaciones por segundo.
+ 1 kHz (kilohercios) = 1000 Hz, 1 MHz (megahercios) = 1.000.000 Hz, 1 GHz (gigahercios) = 1.000.000.000 Hz, 1 THz (terahercios) = 1.000.000.000.000 Hz.
+ El periodo es el tiempo que tarda una oscilación completa. Si la frecuencia es de 4 Hz (cuatro oscilaciones por segundo), el periodo es de 0,25 segundos.
+ En las LAN inalámbricas, las frecuencias más altas suelen permitir velocidades de transferencia de datos mayores y están menos saturadas de otros dispositivos inalámbricos, pero son más susceptibles a la absorción por los obstáculos (es decir, las paredes). Las frecuencias más bajas suelen permitir velocidades de transferencia de datos menores y están más saturadas, pero atraviesan mejor los obstáculos.
+ El espectro electromagnético es todo el rango de radiación electromagnética.
+ La radiofrecuencia (RF) es un segmento del espectro electromagnético definido como el rango que va aproximadamente de 20 kHz a 300 GHz. Las LAN inalámbricas usan tres bandas de RF: la banda de 2,4 GHz, la banda de 5 GHz y la banda de 6 GHz.
+ La banda de 2,4 GHz abarca de 2,4 a 2,4835 GHz y se divide en 14 canales con un ancho estándar de 20 MHz. No todos los canales se pueden usar en todos los países.
+ Hay un solapamiento considerable entre los canales de 2,4 GHz, por lo que los AP adyacentes deberían usar canales no solapados (1-6-11 o 1-5-9-13) para evitar interferencias.
+ La banda de 5 GHz abarca aproximadamente de 5,150 a 5,895 GHz (según el país). Los canales de esta banda no se solapan cuando se usa el ancho estándar de 20 MHz, lo que simplifica el proceso de selección de canales.
+ Los canales se pueden combinar para formar canales más anchos de 40, 80 o 160 MHz, que permiten velocidades de transferencia de datos mayores (aunque el resultado es que hay menos canales).
+ La banda de 6 GHz es la incorporación más reciente a las bandas de frecuencias de 802.11 y abarca de 5,925 GHz a 7,125 GHz, y proporciona aún más canales no solapados.
+ El ancho de canal estándar es de 20 MHz, pero los canales se pueden combinar para formar canales más anchos de 40, 80, 160 o 320 MHz.
+ Constantemente se están desarrollando nuevos estándares 802.11 para satisfacer las demandas cambiantes.
+ Las principales generaciones de estándares 802.11 y las bandas de RF que usan son 802.11 (2,4 GHz), 802.11b (2,4 GHz), 802.11a (5 GHz), 802.11g (2,4 GHz), 802.11n (Wi-Fi 4, 2,4/5 GHz), 802.11ac (Wi-Fi 5, 5 GHz), 802.11ax (Wi-Fi 6, 2,4/5 GHz y Wi-Fi 6E, 6 GHz) y 802.11be (Wi-Fi 7, 2,4/5/6 GHz).
+ Un conjunto de servicios es un grupo de dispositivos que funcionan en la misma LAN inalámbrica y comparten el mismo identificador de conjunto de servicios (SSID), una etiqueta legible por humanos para el conjunto de servicios.
+ Un conjunto de servicios básico independiente (IBSS), también llamado red inalámbrica ad hoc, está formado por clientes inalámbricos que se comunican directamente entre sí. Un IBSS es útil para configuraciones rápidas y temporales, pero no escala más allá de unos pocos clientes.
+ Un cliente inalámbrico es cualquier dispositivo que se conecta a una LAN inalámbrica.
+ En un conjunto de servicios básico (BSS), los clientes se conectan a un punto de acceso inalámbrico (WAP o AP), que coordina la comunicación entre los clientes inalámbricos y actúa como puerta de enlace a otros recursos de red, como una LAN cableada o internet.
+ Los clientes de un BSS deben comunicarse a través del AP, no directamente entre sí.
+ El área de cobertura de un AP se denomina área de servicio básico (BSA) o celda.
+ El SSID de un BSS no tiene por qué ser único. En su lugar, un identificador de conjunto de servicios básico (BSSID) sirve para identificar de forma única el BSS. El BSSID suele ser la dirección MAC de la radio del AP.
+ Un único AP puede proporcionar más de un BSS. Sin embargo, si el AP sólo tiene una radio, todos los BSS deben compartir el mismo canal.
+ La mayoría de las LAN inalámbricas sirven como una forma de que los clientes inalámbricos se conecten a la infraestructura de red cableada (una LAN Ethernet). El estándar 802.11 denomina sistema de distribución (DS) a la infraestructura de red cableada.
+ El AP asigna cada SSID inalámbrico a una VLAN de la LAN Ethernet cableada, actuando como un puente que conecta los dos medios.
+ Un conjunto de servicios extendido (ESS) enlaza varios BSS a través de un DS, ampliando el área de cobertura. Cada BSS comparte un SSID, pero tiene un BSSID único.
+ En un ESS, la celda de cada AP debería solaparse con las vecinas en torno a un 10 % a un 15 % para permitir que los clientes pasen de unos BSS a otros (*roaming*) sin perder la conectividad. Los BSS vecinos deberían usar canales no solapados.
+ Un conjunto de servicios básico en malla (MBSS) conecta varios AP de forma inalámbrica, formando una malla de AP que puede retransmitir datos entre los clientes inalámbricos y el DS sin que cada AP necesite una conexión cableada al DS.
+ En un MBSS, un AP conectado al DS es un punto de acceso raíz (RAP), y un AP no conectado al DS es un punto de acceso de malla (MAP).
+ Un repetidor es un AP que se usa para ampliar el alcance de una red inalámbrica. Un AP configurado como repetidor toma la señal de un AP principal y la retransmite a zonas fuera del área de cobertura del AP principal.
+ Un AP que funciona como puente de grupo de trabajo (WGB) permite que un dispositivo cableado sin capacidades inalámbricas se comunique a través de una LAN inalámbrica.
+ El dispositivo cableado se conecta al WGB mediante un cable Ethernet, y el WGB funciona como un cliente de un AP principal en nombre del dispositivo cableado.
+ Los AP que funcionan como puentes de exterior se pueden usar para conectar de forma inalámbrica LAN separadas geográficamente sin necesidad de cableado físico.
+ Los puentes de exterior usan antenas direccionales para concentrar la señal inalámbrica, lo que permite mantener la intensidad de la señal a distancias mayores de lo que normalmente sería posible.
