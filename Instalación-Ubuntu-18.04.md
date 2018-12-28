## Instalación

La instalación se encuentra documentada con el archivo [Dockerfile](https://github.com/INTA-Radar/radar-cmd/wiki/Docker-Container#generacion-de-docker-container-con-dcokerfile) el cual indica la secuencia de comandos a ejecutar para lograr el entorno necesario donde radar-cmd funciona correctamente.

## Problemas con instalación de GDAL

Si la importación de la librería GDAL de python (import gdal) trae problemas de dependencias no encontradas , es decir, libreras linkeadas que no se encuentran una posible solución es eliminar la instalación del SO de gdal por completo y volver a instalar. 

Para eliminar podemos hacer simplemente `sudo apt-get remove libgdal-dev`

Debemos asegurarnos que ```libgdal``` se borro por completo del sistema, para verificar esto hacemos:

```
sudo updatedb
locate libgdal
```
ningún directorio listado debería contener algún archivo parecido a ```libgdal.so``` o ```libgdal[version].so```. Si existiese alguno simplemente se hace `sudo rm /path/to/library/libgdal*`

Luego de esto ejecutamos `sudo apt-get install libgdal-dev`