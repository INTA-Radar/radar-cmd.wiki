Primero se crea el entorno virtual `radar_wrap`:

    virtualenv ~/radar_wrap --no-site-packages
    source ~/radar_wrap/bin/activate
    pip install --upgrade pip


Se instalan dependencias básicas:

    pip install numpy
    pip install scipy
    pip install netcdf4
    pip install matplotlib

Instalación de la ultima versión de PyART:
    pip install arm_pyart


Se instalan otras librerías necesarias:
    pip install Pillow
    pip install geopy

### GDAL
La ultima versión de gdal del SO con la que fue probada esta herramienta es la 2.2.1 (versión distribuida para Ubuntu 17.10.1). Para instalar esta version:

    pip install gdal==2.2.1

Opcionalmente puede descargarse el codigo fuente de gdal en su ultima version para el SO y luego instalar la ultima version disponible para python (`pip install gdal`) pero no se asegura el correcto funcionamiento de esta herramienta.

    pip install wradlib==0.9.0
    pip install https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz