Welcome to the TE2002B-VideoGame wiki!
# Introducción
El proyecto se basa en el prototipado funcional de un procesador de tipo softcore, llamado **Gumnut**,  en un FPGA de intel. Durante el desarrollo se hará uso de la tarjeta de desarrollo de FPGAs DE10-Lite. La funcionalidad del procesador Gumnut será validada mediante la lectura del valor de un sensor como periférico, para la aplicación específica de este proyecto se utilizará el acelerómetro integrado en la tarjeta ADXL345. El procesador tendrá que hacer lectura de los datos de cada uno de los ejes (x, y, z) del sensor y controlar el movimiento de un objeto dentro del juego desarrollado en Processing 3, el cual deberá ejecutarse en una computadora.

Para hacer efectiva la transmisión y lectura de datos, la tarjeta FPGA requiere comunicarse con la computadora mediante comunicación serial.

<p align="center">
<img src="https://user-images.githubusercontent.com/70683976/110892013-d68b9f80-82b8-11eb-9023-0d5bd2504c57.png" width="600">
</p>