## Circuito de una entrada y una salida

### Circuito Cable

El circuito **más sencillo** es un simple **cable**, que tiene una **entrada** y una **salida**. La salida es siempre **igual** a la entrada

Para probarlo le conectamos **dos componentes virtuales**, uno que **genera** el bit en la **entrada** y otro que **muestra** el bit de la **salida**

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-01.png)

Además conectamos a la salida del cable un **LED**, como testigo de lo que sale por el cable

Desde este enlace accedemos al [panel de los componentes virtuales](https://fpgawars.github.io/LOVE-FPGA/Examples/01-Toggle-DisplayBit/index.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-02.png)

Pinchamos en el **botón de Conectar** y seleccionamos el **puerto** donde está conectada la placa con la FPGA. En el panel tiene dos partes. La **parte superior** es un **botón de cambio** que nos permite cambiar el valor del bit a enviar al circuito del cable. En la parte inferior se muestra  la **salida del circuito**. Este valor se actualiza cada vez que hay un **cambio en la salida**

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-03.png)

Inicialmente, este valor es **desconocido** y se representa mediante una **interrogración (?)**. Se actualizará en cuando haya un cambio

En este **dibujo** se muestra el **flujo de información**. Los **componentes virtuales** tiene dos partes, una **física** que está dentro de la **FPGA**. La otra es la **interfaz** que se muestra al usuario

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-04.png)

En azul se muestra el **bit de entrada**. Se envía desde la **interfaz** y lo inyecta el **component virtual** en el **circuito real**. En este ejemplo el circuito es un simple cable. En el otro extremo, en **verde**, tenemos el **bit de salida** que alcanza el componente virtual **DisplayBit**. Este bit se muestra en la **interfaz**, en la parte inferior

En esta **animación** se muestra en funcionamiento. Primero se hace **reset en la FPGA**. Esto hace que se actualice el **bit de salida** a su valor inicial (0). Al apretar el **botón de cambio**, que inicialmente también es 0, se cambia el bit a 1 y se inyecta en el circuito, por lo que en la salida vemos un 1. Si pulsamos otra vez, inyectamos un 0, y en la salida vemos un 0

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-05.gif)

¡Hemos interactuado con nuestro primer circuito real! 🙂

En este vídeo lo vemos en acción, probado con una placa Alhambra II

[![Click to see the youtube video](http://img.youtube.com/vi/KoiPz8ke7vM/0.jpg)](https://www.youtube.com/watch?v=KoiPz8ke7vM)

## Panel con dos LEDs

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-LEDs/wiki/panel-01.png)

### Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/Two-LEDs)
* **Componente web**: [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Descripción**: Panel con dos LEDs virtuales, conectados a las variables bit **a** y **b**
* **Vídeo demo**:  

[![Click to see the youtube video](http://img.youtube.com/vi/fabMpWK-O04/0.jpg)](https://www.youtube.com/watch?v=fabMpWK-O04)

### Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-LEDs/Panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con dos LEDs](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-LEDs/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Apretar los pulsadores en la Alhambra II y ver cómo se encienden los LEDs virtuales

### Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-LEDs/wiki/panel-02.png)

Los dos pulsadores de la placa se muestran por los LEDs 0 y 7 respectivamente y se conectan a las entradas del componente **Display-VarBitx2**. Este es el encargado de envir su estado al PC para actuar sobre los **LEDs virtuales**. A cada una de las dos **variables binarias** se le **asigna un nombre**. El **bóton 1** está asociado a la variable **"a"** y el **botón 2** a la variable **"b"**



