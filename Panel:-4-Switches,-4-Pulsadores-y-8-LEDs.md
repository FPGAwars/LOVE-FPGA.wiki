[ACCESO AL PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/04-Switches-04-Buttons-08-LEDs/panel.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/04-Switches-04-Buttons-08-LEDs/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/04-Switches-04-Buttons-08-LEDs)
* **Componentes web**: 
  * [SWITCH](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
  * [PULSADOR](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/PushButton)
  * [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Descripción**: Panel con **4 interruptores** (switches) asociados a las variables booleanas a,b,c y d, **4 botones** en las variables e,f,g y h,  y **8 LEDs** en las variables de salida a,b,c,d,e,f,g y h

## VIDEOS

### Contador de 2 bits en los LEDs virtuales

[![Click to see the youtube video](http://img.youtube.com/vi/gS7hlhaEK2s/0.jpg)](https://www.youtube.com/watch?v=gS7hlhaEK2s)

## Instrucciones para probar el panel 

* **Cargar** este circuito de pruebas en la FPGA, usando **Icestudio**: [Circuito](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/04-Switches-04-Buttons-08-LEDs/Panel-test.ice) 
* **Conectarse** al panel web disponible en esta URL: [Panel con 4 interruptores, 4 pulsadores y 8 LEDs](https://fpgawars.github.io/LOVE-FPGA/Web-panels/04-Switches-04-Buttons-08-LEDs/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Al activar los interruptores o apretar los pulsadores se encenderán tanto los LEDs reales como los virtuales
* Los interruptores están a asociados a las **variables booleanas de entrada** **a**,**b**,**c** y **d**. Los pulsadores a **e**,**f**,**g** y **h**
* Los LEDs virtuales están asociados a la **variables booleanas de salida** **a**, **b**, **c**, **d**, **e**, **f**, **g** y **h**

## Circuito de prueba del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/04-Switches-04-Buttons-08-LEDs/wiki/panel-02.png)

Los **8 elementos de entrada** (4 swithces y 4 pulsadores) están en la **parte superior**. La información la recibe el **primer componente**, por el **pin RX**, y envía la información por el **BUS** al resto de bloques de entradas

El estado de cada pulsador y switch se muestra en los LEDs físicos

En la parte inferior se encuentran los **8 LEDs virtuales**, que están conectados directamente a los swithces y pulsadores para mostrar su estado. Todos los LEDs están conectados al **bus de salida VOB**. El bloque de la derecha es el que hace la **transmisión** por el **puerto serie** al PC

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



