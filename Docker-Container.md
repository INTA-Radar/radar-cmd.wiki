## Generacion de Docker container con Dcokerfile

Para generar el container con Docker simplemente se debe ejecutar `sudo docker build -t "ubuntu:radar-cmd" .
` en el directorio donde se encuentra el archivo Dockerfile `radar-cmd/docker`.

## Ejecución Radar-CMD

Para ejecutar `radar-cmd.py` con la imagen docker generada se puede hacer de la siguiente manera:

1. A modo de ejemplo nos movemos al directorio `radar-cmd/Testing`.
2. Ejecutamos `sudo docker run --rm -v $PWD/datos:/root/datos ubuntu:radar-cmd radar-cmd.py -d /root/datos/240/ -ele 0 -var auto -img`. Se explica cada parte de este comando a continuación:
 
   2.1. `--rm`: indica que se elimine el container (distinto de imagen Docker) luego de la ejecución.

   2.2.`-v $PWD/datos:/root/datos`: con este parámetro estamos pidiendo que se monte la carpeta `datos` del directorio actual (`$PWD`) en el directorio `/root/datos` dentro de la imagen Docker.

   2.3.`ubuntu:radar-cmd`: indica la imagen docker a usar, que en este caso es la que creamos previamente.

Los comandos finales son de la herramienta radar-cmd.py, ya son conocidos y en la sección de Testing se encuentra toda la documentación necesaria para su uso.
