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

Para **probar la memoria** almacenamos un **1** en las posiciones **3**, **1** y **0**. Primero movemos los switches a la **dirección 3** (11 en binario). Ponemos el **switch de dato** a 1, porque queremos grabar un 1 y apretamos el **botón de escritura**. El 1 se guarda en la posición 3, y se muestra en el **LED virtual**. También vemos cómo se enciende el **LED** superior en la **placa real**

Luego repetimos el proceso almacenando un **1** en la **posición 1**, y otro en la **posición 0**. Después almacenamos un **0** en la **posición 3**, luego otro **0** en la **posición 0** y finalmente otro **0** en la **posición 1**. En esta **tabla** se resumen las **operaciones de escritura** realizadas:

| Operación | Dato | Dirección | Descripción |
|-----------|------|-----------|-------------|
|   1 -> [3]| 1    |  3 (11)   | Almacenar 1 en la dirección 3 |
|   1 -> [1]| 1    |  1 (01)   | Almacenar 1 en la dirección 1 |
|   1 -> [0]| 1    |  0 (00)   | Almacenar 1 en la dirección 0 |
|   0 -> [3]| 0    |  3 (11)   | Almacenar 0 en la dirección 3 |
|   0 -> [0]| 0    |  0 (00)   | Almacenar 0 en la dirección 0 |
|   0 -> [1]| 0    |  1 (01)   | Almacenar 0 en la dirección 1 |

## Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/Memory-4x1-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel de prueba de Memoria 4x1](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Memory-4x1-test/panel.html)  
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Usar los switches y el pulsador para acceder a la memoria

## Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/wiki/panel-02.png)

Los **switches de dirección** están asociados a las **variables booleanas** **a** y **b**. Se llevan a las entradas de dirección de la memoria. El bit de dato es la variable **c** y se introduce por la entrada de datos de la memoria (que es de un bit). La **señal de escritura** se recibe por la variable **d** y se lleva a la entrada **write** de la memoria. La salida de la memoria está asociada a la variable de salida **a**, que es la que se muestra por el **LED virtual**

Este es el **esquema lógico** de lo que está ocurriendo. Los **componentes virtuales** se usan para acceder a las **entradas** de la memoria, y su **salida** se lleva al **LED virtual**

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Memory-4x1-test/wiki/panel-03.png)


