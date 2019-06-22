El proyecto se dividió en tres partes:
# Canal de Adquisición:
##  Micrófono
![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/canal1.JPG)

El Micrófono recibe la señal sonora a y esta es procesada. A continuación se explica cada segmento del esquemático.

Electret y Rmic: Se calibró esta resistencia en particular para obtener una salida de 2.5V ante la ausencia de sonido en la entrada del micrófono. Este valor de voltaje es de interés ya que se encuentra en el medio del rango de voltaje de operación de los amplificadores operacionales a utilizar

Buffer_A: Este buffer es necesario colocarlo para evitar inconvenientes con acoplamiento de impedancias con la etapa de filtro Pasa-Bajo a continuación.

Filtro Pasa-Bajos: RLP y CLP fueron calculadas para obtener una frecuencia de corte de 1 KHz. Se garantiza que con esta frecuencia se puede obtener una lectura adecuada. Esto implica que al momento de hacer el muestreo de la señal se debe trabajar al menos a 2KHz (Ley de Nyquist). Se utiliza el buffer_B para hacer este filtro activo. 

## Sensor de Ultrasonido

![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/canal2.JPG)

Ya que el sensor usado tiene salida digital, el canal del mismo sólo consistió en un negador y un divisor de voltaje de factor 1/2 para estar seguros de que no pasará nunca el voltaje máximo permitido por el microprocesador

## Pulsador
Por motivos prácticoslas simulaciones del pulsador fueron hechas con los pulsadores disponibles en la tarjeta de desarrollo, por lo mismo no se incluyen circuitos de acondicionamiento para dicha señal.
# Diseño de Software en DEMOQE (Firmware)

El cual fue realizado en CodeWarrior usando lenguaje C, apoyándonos en la herramienta de Processor Expert, donde se facilita al usuario programar, ya que con unos pocos clicks realiza las inicializaciones pertinentes para los módulos de la tarjeta que se desean configurar.

# Diseño de Interfaz en Processing

Usando Processing 3 fue hecha la interfaz gráfica, la cual a través de comunicación serial, establece el enlace entre el microprocesador y la computadora donde recibe los datos obtenidos a través del sistema de sensores.