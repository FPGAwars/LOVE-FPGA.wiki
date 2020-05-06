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

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-LEDs/wiki/panel-04.png)

El **contador de 2 bits** se incrementa cada segundo. Mediante el pulsador físico SW1 se pone a cero. Los dos bits del contador se muestran en dos **LEDs físicos** y se envían a los **dos leds virtuales**. Se pueden conectar tantos LEDs virtuales como se quiera. Se unen formando una **cadena** en la que el primer elemento debe ser el **bloque LED-tx**, que es el que realiza la transmisión serie al PC. El resto de LEDs se implementan con el **bloque LED**


# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



