[ACCESO AL PANEL](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-Switches-One-Pushbutton/panel.html)

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-One-Pushbutton/wiki/panel-01.png)

## Información

* Acceso a [Ficheros fuentes en el repositorio](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-panels/Two-Switches-One-Pushbutton)
* **Componentes web**: 
  * [SWITCH](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/Switch)
  * [PULSADOR](https://github.com/FPGAwars/LOVE-FPGA/tree/master/Web-components/PushButton)
* **Descripción**: Panel con dos SWITCHES virtuales conectados a las variables booleanas **a** y **b**, y un PULSADOR virtual conectado a la variable booleana **c**

## VIDEO

[![Click to see the youtube video](http://img.youtube.com/vi/uycGad61imk/0.jpg)](https://www.youtube.com/watch?v=uycGad61imk)

## Instrucciones para probar el panel 

* **Cargar** [este circuito de pruebas](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-One-Pushbutton/panel-test.ice) en la FPGA, usando [Icestudio](https://icestudio.io/)
* **Conectarse** al panel web disponible en esta URL: [Panel con dos SWITCHES y un PULSADOR](https://fpgawars.github.io/LOVE-FPGA/Web-panels/Two-Switches-One-Pushbutton/panel.html)
* Apretar el botón de **Conectar**
* **Seleccionar** el puerto serie
* **Accionar los swithces**y el **pulsador** con el ratón. También se puede cambiar sus estado apretando las teclas **a**, **b** y **c**

## Circuito de pruebas del panel

Este es el **esquema** del **circuito de pruebas** del panel

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/Web-panels/Two-Switches-One-Pushbutton/wiki/panel-02.png)

Tiene **dos bloques** con **switches virtuales**, pero son diferentes. El primero es el bloque **Switch-First**. Se conecta por la izquierda directametne al **puerto serie**, por donde llegan los** comandos** de la interfaz gráfica. Por su derecha saca una señal de bus, a la que se conecta el segundo bloque **Switch**. Este segundo bloque hace las mismas funciones que el primero, pero se conecta al **bus** en vez de al puerto serie. Salvo este detalle de conexión, su funcionamiento interno es el mismo

Cuando se activa el **switch a** en la **interfaz**, se envía un **comando** para este switch, que lo captura este primer bloque. Cuando se activa el **switch b** en la interfaz, se envía otro mensaje. Pero esta vez el switch **a** NO lo captura, porque no es para él. Lo **captura** el bloque del switch b, conectado al bus.

Este mecanismo nos permite **encadenar** la cantidad de switches que queramos. En este ejemplo sólo hay dos, pero podríamos colocar muchos más.

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Carlos Venegas Arrabé](https://github.com/cavearr) (Cavearr)

![](https://github.com/myTeachingURJC/2019-20-LAB-AO/raw/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)



