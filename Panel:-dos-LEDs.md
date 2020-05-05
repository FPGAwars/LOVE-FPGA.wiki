[ACCESO AL PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-LEDs/panel.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-LEDs/wiki/panel-03.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/One-LED)
* **Componentes web**: 
  * [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Descripción**: Panel un LED asociado a la variable booleana **a**

## VIDEOS

### Encendiendo el LED virtual con un pulsador

[![Click to see the youtube video](http://img.youtube.com/vi/ycp8d5fJK6Q/0.jpg)](https://www.youtube.com/watch?v=ycp8d5fJK6Q)

### Parpadeo del LED virtual a 1Hz

[![Click to see the youtube video](http://img.youtube.com/vi/Mi0ew0z-PlU/0.jpg)](https://www.youtube.com/watch?v=Mi0ew0z-PlU)


## Instrucciones para probar el panel 

* **Cargar** uno de estos circuitos de pruebas en la FPGA, usando **Icestudio**: [Circuito 1](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-LED/panel-test.ice) / [Circuito 2](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-LED/panel-test2.ice)
* **Conectarse** al panel web disponible en esta URL: [Panel con un LED](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-LED/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Según el circuito de pruebas cargado:
  * **Circuito 1**: Al apretar el pulsador sw1 se encenderá tanto un LED real como el LED virtual
  * **Circuito 2**: El LED virtual y el real pardearán a una frecuencia de 1 Hz
* El led Virtual está asociado a la variable booleana **a**

## Circuitos de prueba del panel

Se han creado dos circuitos para probar este panel

### Circuito 1: Encender LED virtual con el pulsador real

Este es el **esquema** del **circuito de pruebas 1** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/blob/master/Web-panels/One-LED/wiki/panel-02.png)

La señal que llega del **pulsador físico** se lleva a un **LED real** y al componente **LED-tx**, que transmite el estado al **LED virtual** a través del **puerto serie**. Este led Virtual está asociado a la variable booleana **a**

Este bloque está pensado para que se puedan conectar todos los leds que se quieran, **encadenando** unos otros a través del **bus VOB** (Virtual Output Bus). El **último bloque** debe ser el LED-tx, y su salida de bus VOB debe estar conectada con la entrada del bus VOB del PRIMER componente de la cadena

Como en este ejemplo **sólo hay un LED**, el bus se conecta al propio componente

### Circuito 2: Parpadeo de un LED virtual a 1 Hz

Este es el **esquema** del **circuito de pruebas 2** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-LED/wiki/panel-03.png)

Es igual que el circuito 1, pero ahora el bit que activa los dos LEDs, el real y el virtual proviene de un corazón de 1Hz, en vez del pulsador externo

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



