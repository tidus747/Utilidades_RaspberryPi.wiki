Ahora tenemos que instalar un programa llamado **I2C-tools**, que nos dirá la dirección I2C de la pantalla LCD cuando esté conectada a la Raspberry Pi. Entonces, en el símbolo del sistema o en un terminal (en el caso de estar en Linux) , ingrese `sudo apt-get install i2c-tools`.

Luego tenemos que instalar **SMBUS**, que le da a la biblioteca de Python que vamos a usar acceso al bus I2C en la Raspberry Pi. En el símbolo del sistema o el terminal, ingrese `sudo apt-get install python-smbus`.

Ahora reinicia la Raspberry Pi e inicia sesión de nuevo. Con el LCD conectado, ingrese `i2cdetect -y 1` en el símbolo del sistema o el terminal. Esto le mostrará una tabla de direcciones para cada dispositivo I2C conectado a su Raspberry, como se muestra a continuación:

![](http://www.circuitbasics.com/wp-content/uploads/2016/02/Raspberry-Pi-LCD-I2C-Connections-I2C-detect.png)