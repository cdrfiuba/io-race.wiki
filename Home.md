# Wiki de la barrera io-race

## Configuraciones para el uso de Arduino

Para utilizar Arduino para programar la placa de la barrera previo hay que realizar un par de configuraciones. En primer lugar, se debe modificar el archivo **ARDUINO_PATH/hardware/arduino/boards.txt** y agregarle la placa de la barrera con los parámetros del micro y cristal correspondientes. Las líneas que se deben agregar son las siguientes:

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

Una vez agregado el fragmento de código anterior, en la interfaz de Arduino hay que seleccionar la placa **Arduino CdR** que se encuentra en **/herramientas/placa**. Luego, tenemos que seleccionar el programador del club en **/herramientas/programador** con la opción **USBtinyISP**. Finalmente, para subir el programa al micro se debe cliquear en el botón **/programa/subir usando programador** o simplemente usar el shortcut **CTRL+Mayús+U**.

## Del ChiliProject a Github

Para Migrar el repo de mercurial a git se realizó lo siguiente:

Crear la carpeta para alojar el nuevo repositorio de git e inicializarlo. Utilizar la siguiente secuencia de comandos:

    mkdir io-race-git
    cd io-race-git
    git init

Descargar el repositorio [fast-export](https://github.com/frej/fast-export) y colocar su contenido en la nueva carpeta.

Ejecutar el programa antes descargado dentro de `io-race-git` de la siguiente manera:

    hg-fast-export.sh -r io-race

(`io-race` es el nombre del repo de mercurial).

Opcionalmente se puede indicar un encoding (para los autores y commits) con `-e ISO-8859-1` (si había acentos, por ejemplo), y se puede indicar una lista de autores con `-A autores.map`, donde `autores.map` es un archivo como el descripto en [git-svnimport(1)](https://www.kernel.org/pub/software/scm/git/docs/v1.5.3/git-svnimport.html).  
Ejemplo de `autores.map`:

    HernánChili = Hernán Chili <hernanchili@gmail.com>
    OtroUsuario = Otro Usuario <otro_usuario@hotmail.com>

Realizar un checkout, agregar la ruta donde se encuentra alojado el repositorio de Github y realizar un push. Utilizar la siguiente secuencia de comandos:

    git checkout
    git remote add origin https://github.com/cdrfiuba/io-race.git
    git push -u origin master

En caso de existir más de un branch, es necesario también pushear todos los branches con `git push --all` (se hacen los 2 push por separado).

Si algo sale mal y se trataba de un repositorio nuevo, siempre se puede borrar el repositorio en Github y volver a empezar. También es posible revisar con `git log` el resultado de la exportación antes de hacer un push a Github.