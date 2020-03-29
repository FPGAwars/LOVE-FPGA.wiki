![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/wiki/panel-01.png)
* **Componente web**: [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Componente web**: [Switch](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
* **Componente web**: [PushButton](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/PushButton)
* **Descripción**: Panel para probar una **memoria** de **4** posiciones de **1 bit**. Incorpora **dos switches** para establecer la **dirección** de acceso (variables a y b). Uno para el **dato** a grabar (variable c). Un **pulsador** para **grabar** el dato en la dirección de memoria (variable d). Y un **LED** para mostrar la salida de la memoria (variable de salida a) 

## Vídeo demo:  

[![Click to see the youtube video](http://img.youtube.com/vi/WDQf9fAv65Y/0.jpg)](https://www.youtube.com/watch?v=WDQf9fAv65Y)

En este **vídeo** se **prueba la memoria**. En los **LEDs** de la placa se puede ver lo que contiene cada una de las posiciones, para comprobar de un vistazo todo lo que hay en la memoria. **Inicialmente** la **memoria está vacía**: todas sus posiciones contienen el valor 0

Con los **dos switches** de la izquierda establecemos la **dirección de la memoria** a la que se quiere acceder. En el **LED VIRTUAL** vemos el **contenido** de esta posición de memoria

Para probar la memoria almacenamos un 1 en las posiciones 3, 1 y 0. Primero movemos los switches a la dirección 3 (11 en binario). Ponemos el swithc de dato a 1, porque queremos grabar un 1 y apretamos el botón de escritura. El 1 se guarda en la posición 3, y se muestra en le LED virtual. También vemos el cómo se enciende el superior en la placa real

Luego repetimos el proceso almacenando un 1 en la posición 1, y otro en la posición 0. Después almacenamos un 0 en la posición 3, luego otro 0 en la posición 0 y finalmente otro 0 en la posición 1. En esta tabla se resume las **operaciones de escritura** realizadas:

| Dirección (decimal) | Dirección (binario) | Dato a escribir | Descripción |
|---------------------|---------------------|-----------------|--------------|
|    3                |   11                | 1               | 1 -> [3]     |
|    1                |   01                | 1               | 1 -> [1]     |
|    0                |   00                | 1               | 1 -> [0]     |
|    3                |   11                | 0               | 0 -> [3]     |
|    0                |   00                | 0               | 0 -> [0]     |
|    1                |   01                | 0               | 0 -> [1]     |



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


