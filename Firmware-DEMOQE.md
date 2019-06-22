# Ciclo de trabajo
![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/ciclodemo.JPG)
## Lectura de puertos
Recibo por un convertidor ADC la señal analógica del micrófono y por otro las señales digitales del sensor de ultra sonido y el pulsador.
### Configuracion del CPU
El ProccesorExpert permite realizar configuraciones basicas sobre el CPU

* CPU type: MC9S08QE128CLK
* Clock Settings: Interrupts Enabled
* High speed clock: External Clock 50 MHz
* Internal bus clock: 30 MHz
### AD1 Convertidor ADC
Los convertidores ADC fueron utilizados en el proyecto para obtener los valores de la señal analogicas en forma binaria, la configuración utlizada fue la siguiente:

### A/D converter: ADC
* Sharing: Deshabilitado
* Interrupt service/event: Habilitado
* A/D Channels: 1
* Channel0: PTA0
* A/D resolution: 8bits
* Conversion time: 5 uS
### AS1 Serial Asincrono
En este componente se configuro las caracteristicas de la comunicacion puerto serial entre el microcontrolador y el computador.

### Channel: SC1
* Interrupt service/event: Habilitado
* Input buffer size: 4
* Output Buffer size: 4
* Parity: none
* Width: 8bits
* Stop bit: 1
* Baud Rate: 115200 baudios
### PWM1: Pulse Wave Modulator
Para activar el ultrasonido es necesario utilizar enviar un breve pulso a modo de trigger. Esto se puede configurar desde el DEMOQE usando el componente PWM.

* PWM or PPG device: TPM32
* Output pin: PTC2
* Interrupt service/event: Habilitado
* Periodo: 35.88 ms
* Starting pulse width: 1ms
### Cap1: Capture
Este componente es utilizado para medir el tiempo del output del ultrasonido. Su configuración es la siguiente:

* Capture Device: TPM21
* Capture input pin: PTB4
* Edge: Both Edges
* Interrupt service/event: Habilitado
* maximun time of event: 35.88 ms

### KBI1: KBI
Este componente es utilizado para crear una interrupción y cambiar el flag que activará o desactivará el filtro:
* Pin: PTA3
* Pull resistor: Pull up or no pull
* Interrupt service/event: Habilitado

### TI1: TimeInterrupt
Este componente es el encargado de interrumpir cada 0.5ms para realizar el muestreo:
* Periodic Interrupt Source: RTCmod
* Interrupt Period: 0.5ms

## Toma de Decisión 
Según como se encuentre un flag destinado al filtrado se filtrará o no la señal analógica.

## Filtrado
Se realizó un filtro digital de orden 8, filtrado por ventana tipo Hamming, frecuencia de corte del filtro 500Hz
La función que se utilizó para realizar el filtrado fue la siguiente: 
```c
char filtro(char fill[9],char b[9]){
	 char y; int aux=0; int i;
	 for(i=1;i<8;i++){
	 aux=aux+b[8-i]*fill[i];
	 };
	 //aux=aux+b[4]*fill[4];
	 y=aux/254;
	 return y;
}
```
La misma recibe dos parámetros de entrada, fill[9] vendría siendo el arreglo que almacena los valores leídos de la entrada y b[9] sería el arreglo que contiene los coeficientes escalados que definen al filtro en cuestión. Dichos coeficientes fueron calculados gracias a la herramienta de diseño de filtros de MatLab

Luego en el código se rota el arreglo que tiene los 9 valores del las lecturas con el siguiente código:
```c
for(n=ORDEN-1;n>0;n--){
		fil[n]=fil[n-1];
		};
		fil[0]=leerADC8(var1);//último valor leído
```
Y así se realiza el filtrado efectivo de la señal
## Empaquetado y envío.
Se empaquetan las lecturas de la siguiente forma
Ya que enviamos cuatro señales el protocolo de comunicación fue el siguiente:

* D1 = pulsador (un bit)
* D2 = UltraSonido (8 bits)
* A1 = Micrófono Filtrado (Dependerá de si está activado el filtro) (ocho bits)
* A2 = Micrófono sin filtrar (ocho bits)
      **0000D1000 A1[0-7] D2[07] A2[0-7] **

El envío por puerto serial está configurado a 15200 Baudios


