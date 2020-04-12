[ACCESO AL PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-Switch/panel.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-Switch/wiki/panel-03.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/One-Switch)
* **Componente web**: [SWITCH](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
* **Descripción**: Panel con un SWITCH virtual conectado a las variables bit **a**

## VIDEO

[![Click to see the youtube video](http://img.youtube.com/vi/S3cI9lfasgU/0.jpg)](https://www.youtube.com/watch?v=S3cI9lfasgU)

[Vídeo de la versión anterior del panel](https://www.youtube.com/watch?v=m8TyQK9xxpk)

## Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-Switch/panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con un SWITCH](https://fpgawars.github.io/LOVE-FPGA/Web-panels/One-Switch/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* **Accionar el switch** con el ratón. Cuando está en posición on (hacia arriba) se encenderá el LED 7 de la placa Alhambra II. Cuando esté en posición OFF (abajo) se apagará. También se puede cambiar su estado apretando la **tecla a**

## Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/One-Switch/wiki/panel-02-2.png)

El **estado del switch** se recibe por el **componente virtual Switch-first**, y se saca directamente por el LED7 para verlo. Este componente está disponible en la [Colección LOVE-FPGA](https://github.com/FPGAwars/LOVE-FPGA-Collection)

El bloque Switch-first se conecta directamente al pin RX del **puerto serie**. Tiene una salida de **bus** de 11 bits: Es para encadenar otros componentes virtuales

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



