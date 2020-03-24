# Panel con dos switches y dos LEDs

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-LEDs/wiki/panel-01.png)

### Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/Two-Switches-Two-LEDs)
* **Componente web**: [LED](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Led)
* **Componente web**: [Switch](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
* **Descripción**: Panel con dos switches y dos LEDs virtuales, conectados a las variables bit **a** y **b**
* **Vídeo demo**:  

[![Click to see the youtube video]()

### Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-LEDs/panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con dos Switches y dos LEDs](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-Switches-Two-LEDs/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* Apretar los pulsadores en la Alhambra II y ver cómo se encienden los LEDs virtuales

### Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-Two-LEDs/wiki/panel-02.png)

Los dos pulsadores de la placa se muestran por los LEDs 0 y 7 respectivamente y se conectan a las entradas del componente **Display-VarBitx2**. Este es el encargado de envir su estado al PC para actuar sobre los **LEDs virtuales**. A cada una de las dos **variables binarias** se le **asigna un nombre**. El **bóton 1** está asociado a la variable **"a"** y el **botón 2** a la variable **"b"**



