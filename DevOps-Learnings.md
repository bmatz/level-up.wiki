Starte das image docker.trigo.io/cmte/web mit dem aktuellen verzeichnis ($PWD) auf /data als volume gemappt und starte eine bash

`docker run -it -v $PWD:/data docker.trigo.io/cmte/web bash`

Kopiere ein verzeichnis rekursiv in ein anderes

`cp -R /node_modules /data/node_modules`

Übernehme rekursiv Benutzerrechte

`sudo chown -R bernhard:bernhard node_modules`

Durchsuche command history in shell

`ctrl+R`