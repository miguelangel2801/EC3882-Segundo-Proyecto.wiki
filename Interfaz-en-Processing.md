![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/app1.JPG)

Con la finalidad de facilitar la evaluación, mostramos en pantalla tanto la señal filtrada (de estar activado el filtro) como sin filtrar; de no estar activado el filtro se vería la misma señal dos veces. para ello colocamos una pestaña para mostrar las señales recibidas.

# Ciclo de trabajo

![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/ciclopro.jpg)

##  1. Lectura Serial: 
La comunicación está configurada a 115200 Baudios, llegará cada 0,5ms un arreglo de 4 bytes que contiene la siguiente estructura:
**0000D1000 A1[0-7] D2[07] A2[0-7] **

Ya que enviamos cuatro señales el protocolo de comunicación fue el siguiente:

* D1 = pulsador
* D2 = UltraSonido
* A1 = Micrófono Filtrado (Dependerá de si está activado el filtro)
* A2 = Micrófono sin filtrar

##  2. Almacenar:
Se guarda lo que llega por puerto serial, en un arreglo de 2000 elementos que permitirá realizar la gráfica con precisión.

## 3. Desentramar:
De los 4 bytes recibidos se sacan las variables de interés, a las que le corresponden gráficas, guardan en dos arreglos de 2000 elementos cada uno, el resto se toma un elemento al azar de los datos para guardar la variable con la cual se tomará la decisión.

## Graficar o Tomar Decisión:
Una vez procesados los datos, y dependiendo de la pestaña de la aplicación que estés usando se mostrará una caja fuerte y una luz encendida o apagada como se ve al inicio o una cuadrícula donde se graficará la señal como se ve a continuación:

![](https://github.com/miguelangel2801/EC3882-Segundo-Proyecto/blob/master/app2.JPG)