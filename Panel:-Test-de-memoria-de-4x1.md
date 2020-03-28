![](https://raw.githubusercontent.com/FPGAwars/LOVE-FPGA/master/Web-panels/Four-LEDs-four-Switches/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/wiki/panel-01.png)
* **Componente web**: [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Componente web**: [Switch](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)**
* **Componente web**: [PushButton](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/PushButton)
* **Descripción**: Panel para probar una **memoria** de **4** posiciones de **1 bit**. Incorpora **dos switches** para establecer la **dirección** de acceso (variables a y b). Uno para el **dato** a grabar (variable c). Un **pulsador** para **grabar** el dato en la dirección de memoria (variable d). Y un **LED** para mostrar la salida de la memoria (variable de salida a) 

* **Vídeo demo**:  

[![Click to see the youtube video](http://img.youtube.com/vi/izot6Ve7JRo/0.jpg)](https://www.youtube.com/watch?v=izot6Ve7JRo)

## Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Four-LEDs-four-Switches/Panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con cuatro Switches y cuatro LEDs](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Four-LEDs-four-Switches/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Activar los switches con el ratón

## Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Four-LEDs-four-Switches/wiki/panel-02.png)

Los **cuatro switches** llegan a la FPGA por las variables **a**, **b**, **c** y **d**. Se muestra en los LEDs 7, 5, 3 y 1 respectivamente, y además se envían al PC para mostrarse en los LEDs. Las **variables de salida** se han denominado también a, b, c y d (pero podrían tener otros nombres)


