#Wiki de la barrera io-race

## Configuraciones para el uso de arduino

Para utilizar arduino para programar la placa de la barrera previo hay que realizar un par de configuraciones. En primer lugar, se debe modificar el archivo **ARDUINO_PATH/hardware/arduino/boards.txt** y agregarle la placa de la barerra con los parámetros del micro y cristal correspondientes. Las líneas que se deben agregar son las siguientes:

    ##############################################################
    cdr.name=Arduino CdR
    cdr.vid.0=0x2341
    cdr.pid.0=0x0043
    cdr.vid.1=0x2341
    cdr.pid.1=0x0001
    cdr.vid.2=0x2A03
    cdr.pid.2=0x0043
    cdr.upload.tool=avrdude
    cdr.upload.protocol=arduino
    cdr.upload.maximum_size=32256
    cdr.upload.maximum_data_size=2048
    cdr.upload.speed=115200
    cdr.bootloader.tool=avrdude
    cdr.bootloader.low_fuses=0xFF
    cdr.bootloader.high_fuses=0xDE
    cdr.bootloader.extended_fuses=0x05
    cdr.bootloader.unlock_bits=0x3F
    cdr.bootloader.lock_bits=0x0F
    cdr.bootloader.file=optiboot/optiboot_atmega328.hex
    cdr.build.mcu=atmega88
    cdr.build.f_cpu=16000000L
    cdr.build.board=AVR_UNO
    cdr.build.core=arduino
    cdr.build.variant=standard
    ##############################################################

Una vez agregado el fragmento de código anterior, en la interfaz de arduino hay que seleccionar la placa **Arduino CdR** que se encuentra en **/herramientas/placa**. Luego, tenemos que seleccionar el programador del club en **/herramientas/programador** con la opción **USBtinyISP**. Finalmente, para subir el programa al micro se debe cliquear en el botón **/programa/subir usando programador** o simplemente usar el shortcut **CRTL+Mayús+U**.

## Del chili a github

Para Migrar el repo de mercurial a git se realizarón lo siguiente:
1. Descargar el siguiente repositorio: **https://github.com/frej/fast-export**
1. Crear la carpeta para alojar el nuevo repositorio de git. Utilizar la siguiente secuencia de comandos:

    mkdir io-race-git
    cd io-race-git
    git init

1. Luego ejecutar el programa antes decargado dentro de io-race-git de la siguiente manera:

    hg-fast-export.sh -r io-race

(io-race es el nombre del repo de mercurial).

1. Finalmente, realizar un checkout, agregar la ruta donde se encuentra alojado el repositorio de github y se realizar un push. A continuación la secuencia de comandos a utilizar:

    git checkout
    git remote add origin https://github.com/cdrfiuba/io-race.git
    git push -u origin master


