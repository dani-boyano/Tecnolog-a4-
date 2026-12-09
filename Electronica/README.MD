# Electrónica básica
En este apartado se relatará el funcionamiento y prácticas de distintos componentes electrónicos anlógicos básicos, así como información y contenido audio visual referente a ellos.

<details>
  <summary><b>Índice de contenidos</b></summary>

1. [Resistencias fijas](#1-resistencias-fijas)
2. [Resistencias variables](#2-resistencias-variables)
3. [Condensadores](#3-condensadores)
4. [Diodos](#4-diodos)
5. [LED](#5-led)
6. [Transistores](#6-transistores)
7. [Relés](#7-relés)

</details>

## 1. Resistencias fijas
En este apartado se expondrá el uso, el funcionamiento e información referente a las resistencias fijas.
| Imagen real | Símbolo eléctrico |
| :---: | :---: |
| <img height="240" alt="Resistencias fijas de película metálica" src="https://github.com/user-attachments/assets/f9d13394-ea8a-4688-8824-f12e95a8c3c5" /> | <img height="240" alt="Símbolo eléctrico de resistencia" src="https://github.com/user-attachments/assets/18c5b2ab-0e26-44c6-9fab-5e103dcadc21" /> |
| <sub>Foto: **Afrank99** ([Wikimedia Commons](https://wikimedia.org))<br>Licencia [CC BY-SA 2.5](https://creativecommons.org)</sub> | <sub>Diagrama: **Kbolino / Jjbeard** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público</sub> |

### Práctica
En esta práctica se identificarán los valores en función a su colorimetría exterior.
En mi caso, me toco al azar un resistencia con los colores, rojo, rojo y marrón.
Gracias a esta tabla, podemos identificar el valor en Omhios, en cuyo caso es de 220 Ω.

<details>
  <summary><b>Tabla de código de colores</b></summary>

| Color | Números (1.ª cifra) | Números (2.ª cifra) | Multiplica |
| :--- | :---: | :---: | :---: |
| Oro | — | — | · 0,1 |
| Negro | 0 | 0 | · 1 |
| Marrón | 1 | 1 | · 10 |
| Rojo | 2 | 2 | · 10² |
| Naranja | 3 | 3 | · 10³ |
| Amarillo | 4 | 4 | · 10⁴ |
| Verde | 5 | 5 | · 10⁵ |
| Azul | 6 | 6 | · 10⁶ |
| Morado | 7 | 7 | · 10⁷ |
| Gris | 8 | 8 | · 10⁸ |
| Blanco | 9 | 9 | · 10⁹ |

</details>

### ¿Para qué sirve?
Estos dispositivos electrónicos nos permiten proteger diferentes aparatos de un voltaje agresivo para ellos, estas no nos permiten modificar manualmente su valor de resistencia, por lo tanto esta resistencia es siempre constante e igual.
### Aplicaciones de uso
Se usan en diversos circuitos para proteger ciertos componentes de la corriente innecesaria, evitando el deterioro de los mismos. (EJ: lo ponemos en serie a un diodo LED, haciendo de intermediario entre la batería de 9V y él, evitando su detrioro)
### Funcionamiento interno
En su interior se encuentran materiales semiconductores por los cuales los electrones son obligados a cruzar, perdiendo así parte de energía eléctrica disipándose en forma de calor. En función de cuál sea el material del cual esté comformado su interior, ofrecerá más o menos oposición a la corriente.
### Variedades
| Tipo de resistencia | Función |
|---|---|
| **De película de carbón** | Utiliza una capa de carbón para limitar el paso de la corriente eléctrica. |
| **De película metálica** | Ofrece mayor precisión y estabilidad que las de carbón. |
| **De alambre enrollado en cerámica** | Soporta grandes potencias y temperaturas elevadas. |
| **SMD** | Son pequeñas resistencias que se sueldan directamente sobre las placas electrónicas. |
| **De óxido metálico** | Soporta temperaturas elevadas y se utiliza en circuitos de potencia. |
| **De película gruesa** | Utiliza una capa resistiva gruesa y es habitual en componentes electrónicos. |

<br>

## 2. Resistencias variables
En este apartado se expondrá el uso, el funcionamiento e información referente a las resistencias variables.

| Imagen potenciómetro | Símbolo eléctrico | Imagen NTC y PTC | Símbolo eléctrico | Imagen LDR | Símbolo eléctrico |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img height="160" alt="Potenciómetro rotativo" src="https://github.com/user-attachments/assets/f71dd1b6-c6ed-4ba0-92be-5179789811c2" /> | <img height="160" alt="Símbolo eléctrico de potenciómetro" src="https://github.com/user-attachments/assets/126106e2-dc99-4bef-841a-317f5a24cfe9" /> | <img height="160" alt="Termistor NTC" src="https://github.com/user-attachments/assets/39b9596f-60b1-48a6-96e2-0f101c773f21" /> | <img height="160" alt="Símbolo eléctrico de termistor PTC" src="https://github.com/user-attachments/assets/16365947-bd04-4fa1-93b1-ce7a387719dc" /> | <img height="160" alt="Fotorresistencia LDR" src="https://github.com/user-attachments/assets/2f3a4102-57bc-4db0-80e1-93453ee2f0bc" /> | <img height="160" alt="Símbolo eléctrico de fotorresistencia LDR" src="https://github.com/user-attachments/assets/8cd1c907-1891-45ea-8285-568c5f4aea9c" /> |
| <sub>Foto: **Evan-Amos** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público (CC0)</sub> | <sub>Diagrama: **Wikimedia Commons** ([Archivo](https://wikimedia.org))<br>Licencia [CC BY-SA](https://creativecommons.org)</sub> | <sub>Foto: **Amirhossein Jafari** ([Wikimedia Commons](https://wikimedia.org))<br>Licencia [CC BY-SA 4.0](https://creativecommons.org)</sub> | <sub>Diagrama: **Dorfjung** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público</sub> | <sub>Foto: **o0ryu0o** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público</sub> | <sub>Diagrama: **Wikimedia Commons** ([Archivo](https://wikimedia.org))<br>Dominio público</sub> |

### Práctica
En esta práctica se midieron los diferentes valores en distinto estados con dos tipos de resistencias variables.

1.**LDR**, con esta fotorresitencia variable se mide el valor de omnhios que emite tras alterar las condiciones de luz, cercándolo o alejándolo de la ventana

2.**Potenciómetros**, con esta resistencia variable, medimos la emisión de omnhios al girar la varilla

### ¿Para qué sirve?
Estas modifican la cantidad de resistencia ejercida de forma controlada, en función de acciones exteriores, se usan pricipalmente para activar, cortar o regular el suministro de coriente y por tanto el funcionamieto.
### Aplicaciones de uso
Se usan en detectores ambientales como los del alumbrado público, para ajustar el volúmen o el brillo de las pantallas, también pueden usarse como reguladores de velocidad en motores eléctricos, etc
### Funcionamiento interno
Todas basan su funcionamiento en modificar la dificultad que encuentran los elctrones, al atravesar la resistencia en cuestión, esto se puede hacer de dos maneras:

**1.Variación física mecánica del circuito**
La longitud física de sobre una pista conductora se modifica mediante un cursor móvil, como en  el caso de los potenciómetros.

**2.Variación física del material**
Un estímulo externo, modifica la conductividad del material de forma reversible, como en el caso de los LDR o los NTC.

### Variedades
| Tipo | Función |
|---|---|
| **LDR** | Su resistencia disminuye cuando aumenta la cantidad de luz que recibe. |
| **Potenciómetro** | Permite variar manualmente la resistencia eléctrica para regular la tensión o la intensidad. |
| **NTC** | Su resistencia disminuye cuando aumenta la temperatura. |
| **PTC** | Su resistencia aumenta cuando aumenta la temperatura. |
| **VDR** | Su resistencia disminuye cuando aumenta la tensión eléctrica, protegiendo los circuitos frente a sobretensiones. |

<br>

## 3. Condensadores
En este apartado se expondrá el uso, el funcionamiento e información referente a los condensadores.

| Imagen real | Símbolo eléctrico |
| :---: | :---: |
| <img height="200" alt="Condensadores electrolíticos" src="https://github.com/user-attachments/assets/eda16d6e-133c-4b0a-b27a-18697324142f" /> | <img height="200" alt="Símbolo eléctrico de condensador" src="https://github.com/user-attachments/assets/01f66a1a-7ef0-414b-ae42-187f942eb3af" /> |
| <sub>Foto: **Evan-Amos** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público (CC0)</sub> | <sub>Diagrama: **jjbeard** ([Wikimedia Commons](https://wikimedia.org))<br>Dominio público</sub> |

### Práctica
En este ejercicio apreciamos cómo el condensador guarda energía restante y cómo actúa en función de transformala a energía lumínica, también observamos que como consecuencia estos diodos se irán descargando en un tiempo determinado en función del voltaje requerido por su color.

| Imagen montaje | Vídeo práctica |
| :---: | :---: |
| <img height="180" alt="Montaje práctico en protoboard" src="https://github.com/user-attachments/assets/e97e147e-fa52-49e8-aae8-dbc8b2bababd" /> | <a href="https://youtu.be/Yus0Y2mmQgc" target="_blank"><img height="180" alt="Ver vídeo de la práctica en YouTube" src="https://github.com/user-attachments/assets/93e30e7c-0ac1-4c94-a50f-13fbf36f01d8" /></a> |
| <sub>Foto: **Lorenzo Latorre**<br>Dominio público (Montaje propio)</sub> | <sub>Vídeo: **Lorenzo Latorre** ([Ver en YouTube](ENLACE_DE_TU_VIDEO_YOUTUBE))<br>Dominio público (Montaje propio)</sub> |

**Resultados;**
Tiempos de descarga:
6.68s naranja
8.24s azul
_(4 mediciones en las mismas condiciones, el tiempo mostrado es la media de las cuatro)_
### ¿Para qué sirve?
Estos almacenan energía eléctrica de manera temporal para liberarla a continuación, también estabilizan los voltajes y permiten bloquear la corriente continua, permitiendo a la alterna circular.
### Aplicaciones de uso
Luces interiores de coches que se apagan de forma degradada, cambios de sonido fluidos en los equipos de música, protección de picos bruscos de corriente en las placas, etc 
### Funcionamiento interno
Están formadas por dos placas metálicas conductoras aisladas por un material aislante entre medias, al aplicar un voltaje, los electrones
se acumulan en una placa creando así el polo negativo abandonando la otra placa y creando ua tensión entre ambas placas. Debido a que el aislante no permite el paso directo entre los polos, la energía restante queda almacenada el tiempo tarde en cambiar de placa el electrón.
### Variedades
| Tipo de condensador | Función |
|---|---|
| **Electrolítico** | Tiene una gran capacidad y se utiliza para almacenar energía y estabilizar la tensión. |
| **Cerámico** | Se utiliza para filtrar señales eléctricas y eliminar interferencias. |
| **De película plástica** | Ofrece estabilidad y se utiliza en circuitos de filtrado y temporización. |
| **Variable** | Permite modificar manualmente su capacidad eléctrica. |
| **De tántalo** | Tiene una gran capacidad en un tamaño reducido y se utiliza en dispositivos electrónicos. |
| **De mica** | Ofrece gran estabilidad y precisión en circuitos de alta frecuencia. |
| **Supercondensador** | Puede almacenar mucha más energía que un condensador convencional. |

<br>

## 4. Diodos
En este apartado se expondrá el uso, el funcionamiento e información referente a los diodos.

| Imagen real | Símbolo eléctrico |
| :---: | :---: |
| <img height="200" alt="Diodos rectificadores 1N4007" src="https://github.com/user-attachments/assets/6b93d23d-8831-42a3-85bd-f10c1954b74e" /> | <img height="200" alt="Símbolo eléctrico de diodo semiconductor" src="https://github.com/user-attachments/assets/114c6bca-acd9-4f18-bb44-a274b4461bfc" /> |
| <sub>Foto: **Nevit Dilmen** ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:1N4007_Diode_1480378_79_80_HDR_Enhancer_cr.jpg "File:1N4007 Diode en Wikimedia Commons"))<br>Licencia [CC BY-SA 3.0](https://creativecommons.org "Licencia CC BY-SA 3.0")</sub> | <sub>Diagrama: **FreeSVG** ([Archivo](https://freesvg.org/semiconductor-diode-schematic-symbol "Semiconductor Diode Schematic Symbol en FreeSVG"))<br>Dominio público (CC0)</sub> |

### ¿Para qué sirve?
Son componentes electrónicos que permiten el paso de la corriente eléctrica en un solo sentido y bloquea su paso en el sentido contrario, se utilizan principalmente para controlar y proteger los circuitos eléctricos.
### Aplicaciones de uso
Estos se pueden usar para transformar la corriente alterna(**CA**) a corriente continua(**CC**), también evitan daño en componentes electrónicos por conexiones inversas a las que deberían, se pueden usar para regular un voltaje determinado o para detectar ciertas señales eléctricas.
### Funcionamiento interno
El diodo está formado por dos materiales semiconductores que forman una unión, en función de los materiales y de cómo estén dispuestas las conexiones externas, el diodo dejará pasar la corriente de una forma u otra.
### Variedades
| Tipo de diodo | Función |
|---|---|
| **Rectificador** | Convierte la corriente alterna (CA) en corriente continua (CC). |
| **Zener** | Mantiene una tensión eléctrica estable. |
| **Schottky** | Tiene una caída de tensión menor y funciona rápidamente. |
| **Avalancha** | Funciona mediante la ruptura controlada de la unión semiconductora. |
| **PIN** | Se utiliza en circuitos de radiofrecuencia y telecomunicaciones. |
| **Fotodiodo** | Detecta la luz y la transforma en una señal eléctrica. |

<br>

## 5. LED
En este apartado se expondrá el uso, el funcionamiento e información referente a los LED.

| Imagen real | Símbolo eléctrico |
| :---: | :---: |
| <img height="200" alt="Diodos LED de 5 mm de distintos colores" src="https://github.com/user-attachments/assets/04a1c57d-4dcc-4ea4-b286-e858843d1b80" /> | <img height="200" alt="Símbolo eléctrico de diodo LED" src="https://github.com/user-attachments/assets/51fa33b8-0553-4463-8bfe-8ad9f4bf368f" /> |
| <sub>Foto: **SparkFun Electronics** ([Wikimedia Commons](https://wikimedia.org))<br>Licencia [CC BY 2.0](https://creativecommons.org)</sub> | <sub>Diagrama: **Lothow** ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Symbol_LED_IEC60617-5_Symbol_Nr_05-03-02.svg))<br>Licencia [CC BY-SA 4.0](https://creativecommons.org)</sub> |
### Práctica
**Debemos encontrar el valor de Voltaje óptimo para el funcionamiento correcto de un diodo Led de color naranja en mi caso**
220 Ω multiplicado por 0.015A, sumado al voltaje del diodo naranja, 2.4. Eso es igual a 5.7V requeridos para el funcionamiento óptimo.
### ¿Para qué sirve?
Es un componente electrónico que transforma la energía eléctrica en luz cuando la corriente pasa a través de él, principalmente sirve para iluminar, señaliizar e indicar el funcionamiento de dispositivos electrónicos.
### Aplicaciones de uso
Estos dispositivos se pueden usar para iluminar, ya sea en bombillas, en lámparas o en tiras, para señalar e indicar, como es el caso de los semáforos o los faros de los coches o también para crear los paneles digitales que vemos todos los días.
### Funcionamiento interno
Está formado por dos materiales semiconductores, uno de tipo P y otro de tipo N, que forman una unión PN, cuando la corriente eléctrica circula en sentido directo, los electrones se combinan con los huecos de energía del semiconductor y liberan energía en forma de luz o fotones, el color de la luz depende del material semiconductor utilizado.
### Variedades
| Tipo de LED | Función |
|---|---|
| **LED convencional** | Emite luz de un solo color y se utiliza como indicador luminoso. |
| **LED RGB** | Combina los colores rojo, verde y azul para producir diferentes colores. |
| **LED infrarrojo** | Emite luz infrarroja y se utiliza en mandos a distancia. |
| **LED de alta potencia** | Produce una iluminación intensa y se utiliza en lámparas y focos. |
| **LED SMD** | Es pequeño y se monta directamente sobre la superficie de las placas electrónicas. |

<br>

## 6. Transistores
En este apartado se expondrá el uso, el funcionamiento e información referente a los transistores.
| Imagen real | Símbolo eléctrico (PNP) | Símbolo eléctrico (NPN) |
| :---: | :---: | :---: |
| <img height="180" alt="Transistor bipolar BJT encapsulado TO-92" src="https://github.com/user-attachments/assets/bda1fd81-83be-4809-999c-acaf513ea2fa" /> | <img height="180" alt="Símbolo eléctrico de transistor PNP" src="https://github.com/user-attachments/assets/6cc9d6bf-4814-4724-9169-2241d6f34654" /> | <img height="180" alt="Símbolo eléctrico de transistor NPN" src="https://github.com/user-attachments/assets/a734d16f-625c-4fdb-827b-5cc3452024c0" /> |
| <sub>Foto: **SparkFun Electronics** ([Wikimedia Commons](https://wikimedia.org))<br>Licencia [CC BY 2.0](https://creativecommons.org)</sub> | <sub>Diagrama: **Wikimedia Commons** ([Archivo](https://wikimedia.org))<br>Dominio público</sub> | <sub>Diagrama: **Wikimedia Commons** ([Archivo](https://wikimedia.org))<br>Dominio público</sub> |
 
### Práctica
**Detectar la base**; NPN en mi caso, lo he podido comprobar gracias al uso del polímetro, código inscrito en el transistor: BC548BG9 E

  <img width="340" height="400" alt="700" src="https://github.com/user-attachments/assets/c0290338-0be0-416f-80dd-70042cfd917c" />
  <br>
  <sub>Imagen propiedad Alejandro Reyes. Dominio público. Montaje propio.</sub>

### ¿Para qué sirve?
Un transistor es un componente electrónico semiconductor que permite controlar el paso de la corriente eléctrica, es utilizado para amplificar señales eléctricas y actuar como interruptor electrónico.
### Aplicaciones de uso
Estos se pueden usar para amplificar las señales sonoras, regular el uso de motores eléctricos, amplificar señales de radio y señales en general, etc
### Funcionamiento interno
Está formado por tres capas de material semiconductor y tiene tres terminales, en los transistores bipolares, estos se llaman base, colector y emisor, una pequeña corriente que entra por la base permite controlar una corriente mayor entre el colector y el emisor.
### Variedades
| Tipo de transistor | Función |
|---|---|
| **NPN** | Permite controlar una corriente mayor mediante una pequeña corriente en la base. |
| **PNP** | Funciona de forma similar al NPN, pero utiliza polaridades opuestas. |
| **MOSFET** | Controla la corriente mediante una tensión aplicada a su terminal de puerta. |
| **IGBT** | Se utiliza para controlar grandes potencias eléctricas. |
| **Darlington** | Combina dos transistores para conseguir una gran amplificación de corriente. |

<br>

## 7. Relés
En este apartado se expondrá el uso, el funcionamiento e información referente a los relés.
| Imagen real | Símbolo eléctrico |
| :---: | :---: |
| <img height="200" alt="Relé electromecánico de carcasa transparente" src="https://github.com/user-attachments/assets/df431502-2e0b-41c3-93ec-7a3858f6ffbe" /> | <img height="200" alt="Símbolo eléctrico de relé SPST-NO" src="https://github.com/user-attachments/assets/059b4f2d-2f15-4f31-85d5-eff3f363b447" /> |
| <sub>Foto: **FDominec** ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Electronic_component_relay.jpg "File:Electronic component relay.jpg en Wikimedia Commons"))<br>Licencia [CC BY-SA 3.0](https://creativecommons.org "Licencia CC BY-SA 3.0")</sub> | <sub>Diagrama: **Wikimedia Commons** ([Archivo](https://commons.wikimedia.org/wiki/File:SPST-NO_relay_symbol.svg "File:SPST-NO relay symbol.svg en Wikimedia Commons"))<br>Dominio público</sub> |


### Práctica
En esta práctica se realizará un circuito con simuladores de Tinkercad en el cual en función de los valores que una fotorresistencia reciba, el sentido de giro de un motor será uno o el contrario.

<img width="998" height="390" alt="Captura de pantalla 2026-12-08 193955" src="https://github.com/user-attachments/assets/d84ef718-6752-4695-9a26-2ddcf2e3ea51" />
<sup>Imagen propiedad Daniel Boyano Lomas. Licencia CC BY-NC-SA 4.0 proyecto privado Tinkercad. Edición propia en Tinkercad.</sup>


**Explicación del circuito:**

En este montaje podemos ver las conexiones para el funcionamiento de un motor dependiendo del grado de luminosidad que una LDR detecte.

Este circuito se inicia con una alimentación de 4 pilas de 1.5V cada una puestas en serie (6V), en la parte izquierda observamos la zona de control, la cual permite el paso de señales de una manera u otra hacia la parte derecha del circuito, en la parte izquierda observamos una resistencia variable tipo LDR que detectará la luminosidad ambiental, también observamos dos resistencias cuya función es proteger los componentes del circuito para evitar desperfectos en ellos por el exceso de corriente y el diodo que protege al transistor tras el pico de voltaje del relé, ocasionado cuando este se apaga. Cuando la corriente llega hacia el transistor, este actúa como interruptor dejando o no pasar a las señales hacia el relé y cuando estas llegan al gran protagonista, este actúa de dos maneras, si el LDR no detecta luz conecta los cables de una determinada manera y si el LDR detecta luz, el relé tipo DTDP, invierte los polos cambiando el sentido de giro del motor,cabe destacar que el motor no se enciende ni se apaga puesto que está continuamente girando y que cuya alimentación reside en la pila de 9V conectada directamente al relé.

<details>
  <summary><b>Diagrama de flujo</b></summary>

<img width="880" height="1685" alt="Sin título" src="https://github.com/user-attachments/assets/b3a2693d-5072-4f0f-a0e1-fff0f7527a9e" />

<sup>Imagen propiedad Daniel Boyano Lomas. Licencia CC BY-NC-SA 4.0 proyecto privado Lucichart. Edición propia en Lucichart.</sup>
</details>

<details>
  <summary><b>Lista de materiales</b></summary>

| Nombre | Cantidad | Componente |
| :--- | :---: | :--- |
| R1 | 1 | Fotorresistencia |
| Bat4 | 4 |Pila de 1,5 V |
| R2 | 1 | 10000 Ω Resistencia |
| R3 | 1 | 1 kΩ Resistencia |
| T1 | 1 | Transistor NPN (BJT) |
| D1 | 1 | Diodo |
| K1 | 1 | Relé DPDT |
| BAT1 | 1 | Pila de 9 V |
| M1 | 1 | Motor de CC |

</details>

### ¿Para qué sirve?
Es un dispositivo electromagnético que permite abrir o cerrar un circuito eléctrico, es utilizado para manejar circuitos de mayor potencias con una señal menor pricipalmente.
### Aplicaciones de uso
Este dispositivo es ampliamente utilizado en la automoción, controlando luces, intermitentes, el claxon, etc también es utilizado en la domótica o en la industria, puesto que permite controlar el funcionamiento de ciertos dispositivos y máquinas pudiéndose a su vez usarse como dispositivo de protección, permitiendo desconectar la corriente en caso de peligro.
### Funcionamiento interno
Está formado  por una bobina de cobre, un electroimán, unos contactos metálicos y un mecanismo móvil, cuando la corriente eléctrica atraviesa la bobina, se genera un campo electromagnético que atrae una pieza metálica móvil, esto provoca que los contactos cambien de posición, abriendo o cerrando el circuito.
### Variedades
| Tipo de relé | Función |
|---|---|
| **Electromecánico** | Utiliza una bobina y contactos mecánicos para abrir o cerrar un circuito. |
| **De estado sólido** | Utiliza componentes electrónicos en lugar de contactos mecánicos. |
| **Automotriz** | Se utiliza en vehículos para controlar diferentes sistemas eléctricos. |
| **Reed** | Utiliza contactos metálicos dentro de una pequeña cápsula que se accionan mediante un campo magnético. |
| **Temporizador** | Permite conectar o desconectar un circuito después de un tiempo determinado. 

Aquí adjunto un vídeo explicativo:

[![](https://i.ytimg.com/vi/eGU1wZGPmeg/default.jpg)](https://www.youtube.com/watch?v=eGU1wZGPmeg&authuser=0)

<sup>Video propiedad Electrónica FP. Licencia estandar Youtube. Publicación Youtube.</sup>

<br>

<div align="right">
  <sub><!-- START_DATE -->🕒 <i>Última actualización: 09/12/2026 - 17:14</i><!-- END_DATE --></sub>
</div>




<footer>
    <p>© 2026 · Daniel Boyano Lomas · GitHub Pages</p>
