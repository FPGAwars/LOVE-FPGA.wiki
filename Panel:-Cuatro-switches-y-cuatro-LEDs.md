
![](https://raw.githubusercontent.com/FPGAwars/LOVE-FPGA/master/Web-panels/Four-LEDs-four-Switches/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/Four-LEDs-four-Switches)
* **Componente web**: [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Componente web**: [Switch](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
* **Descripción**: Panel con cuatro switches y cuatro LEDs virtuales, conectados a las variables bit **a**, **b**, **c** y **d**
* **Vídeo demo**:  

[![Click to see the youtube video](http://img.youtube.com/vi/kIgmALSPI2c/0.jpg)](https://www.youtube.com/watch?v=kIgmALSPI2c)


## Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-LEDs/panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con dos Switches y dos LEDs](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-Switches-Two-LEDs/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Activar los switches con el ratón

## Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-LEDs/wiki/panel-02.png)

Los **dos switches** llegan a la FPGA por las variables **a** y **b**. Se muestra en los LEDs 7 y 0 respectivamente, y además se envían al PC para mostrarse en los LEDs. Las **variables de salida** se han denominado también a y b (pero podrían tener otros nombres)


