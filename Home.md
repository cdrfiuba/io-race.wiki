Para Migrar el repo de mercurial a git se realizarón lo siguiente:
* Descargar el siguiente repositorio: https://github.com/frej/fast-export
* Crear la carpeta para alojar el nuevo repositorio de git. Utilizar la siguiente secuencia de comandos:
    mkdir io-race-git
    cd io-race-git
    git init
* Luego ejecutar el programa antes decargado dentro de io-race-git de la siguiente manera:
    hg-fast-export.sh -r io-race
(io-race es el nombre del repo de mercurial).
* Finalmente, realizar un checkout, agregar la ruta donde se encuentra alojado el repositorio de github y se realizar un push. A continuación la secuencia de comandos a utilizar:
    git checkout
    git remote add origin https://github.com/cdrfiuba/io-race.git
    git push -u origin master