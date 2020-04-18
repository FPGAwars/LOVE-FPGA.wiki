[ACCESO AL PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-LED/panel.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-LED/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/One-LED)
* **Componentes web**: 
  * [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Descripción**: Panel un LED asociado a la variable booleana **a**

## VIDEOS

[![Click to see the youtube video](http://img.youtube.com/vi/ycp8d5fJK6Q/0.jpg)](https://www.youtube.com/watch?v=ycp8d5fJK6Q)

## Instrucciones para probar el panel 

* **Cargar** uno de estos circuitos de pruebas en la FPGA, usando [Icestudio](https://icestudio.io/): [Circuito 1](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-LED/panel-test.ice) / Circuito 2
* **Conectarse** al panel web disponible en esta URL: [Panel con un LED](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-LED/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Según el circuito de pruebas cargado:
  * Circuito 1: Al apretar el pulsador sw1 se encenderá tanto un LED real como el LED virtual
  * Circuito 2: El LED virtual y el real pardearán a una frecuencia de 2 Hz
* El led Virtual está asociado a la variable booleana **a**

## Circuitos de pruebas del panel

Se han creado dos circuitos para probar este panel

### Circuito 1: Encender LED virtual con el pulsador real

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-PushButtons/wiki/panel-02.png)

Tiene **dos bloques** con **switches virtuales** y dos con **pulsadores virtuales**. Están todos conectados al bus que genera el primer componente. Este primer componente (switch-first) se conecta al pin serie y produce de salida el BUS VIB (Virtual Input Bus) al que se conectan el resto de componentes virtuales de entrada

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



