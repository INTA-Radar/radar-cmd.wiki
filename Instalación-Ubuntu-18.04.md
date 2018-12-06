## Problemas con instalación de GDAL

Si la importacion de la libreria GDAL de python (import gdal) trae problemas de dependencias no encontradas , es decir, librerias linkeadas que no se encuentran una posible solucion es eliminar la instalacion del SO de gdal por completo y volver a instalar. Debemos asegurarnos que ```libgdal``` se borro por completo del sistema, para verificar esto hacemos:

```
sudo updatedb
locate libgdal
```
ningun directorio deberia contener algun archivo parecido a ```libgdal.so``` o ```libgdal[version].so```. Luego de esto ejecutamos `sudo apt-get install libgdal-dev`