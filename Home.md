Para Migrar el repo de mercurial a git se realizaró lo siguiente:
* Se descargó el siguiente repo: https://github.com/frej/fast-export
* Se creó la carpeta para alojar el repo de git tipeando los siguientes comandos:
    mkdir io-race-git
    cd io-race-git
    git init
* Luego se ejecutó el programa antes decargado en io-race-git, de la siguiente manera:
    hg-fast-export.sh -r io-race
(io-race es el nombre del repo de mercurial).
* Finalmente, se realizó un checkout, se agrego la ruta del repo de github y se pusheó. Es esta etapa se utilizaron los siguientes comandos:
    git checkout
    git remote add origin https://github.com/cdrfiuba/io-race.git
    git push -u origin master