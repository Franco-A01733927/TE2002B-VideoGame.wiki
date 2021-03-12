# Diseño en VHDL del protocolo SPI

Para el desarrollo de este proyecto utilizamos el protocolo SPI para definir al sensor ADXL345(Acelerómetro)  como el periférico de entrada encargado de ir censando cada una de las variaciones de posición que se vayan generando sobre los 3 ejes(x,y,z) en nuestra tarjeta de desarrollo.

Para poder desarrollar este protocolo tuvimos que hacer uso de un diseño jerárquico que nos permitiera alambar los diferentes archivos del código VHDL 
En específico se utilizaron 4 archivos VHDL:

- **spi_master.vhd** (describe el funcionamiento del protocolo SPI)
- **pmod_accelerometer_adxl345.vhd** (describe el funcionamiento del sensor ADXL345 )
- **accelerometer_interface** (describe la comunicación entre el GUMNUT y los datos arrojados por el sensor)
- **Inp_Peripheral** (entidad Top Level que describe el diseño del periférico de entrada, conjuntando los anteriores)
