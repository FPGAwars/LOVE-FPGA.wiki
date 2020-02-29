# LOVE-FPGA

Conexión de componentes virtuales con circuitos reales en la FPGA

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

![](https://github.com/FPGAwars/LOVE-FPGA/raw/master/wiki/Ejemplos/01-circuito-cable/cable-04.png)


