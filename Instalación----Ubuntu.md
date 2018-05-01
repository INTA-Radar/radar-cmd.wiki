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

## WRADLIB

La ultima version de wradlib (1.0.0) no es compatible con la ultima versión de PyART, por ello es necesario instalar una versión especifica:

    pip install wradlib==0.9.0

## BASEMAP

La ultima version de esta libreria no se encuentra disponible directamente desde pip pero se puede descargar e instalar desde GitHub en un solo paso:

    pip install https://github.com/matplotlib/basemap/archive/v1.1.0.tar.gz

## Estado final de las librerias

A continuación se muestra un listado de las librerías de python (`pip freeze`) que quedaron instaladas en el entorno virtual:

    arm-pyart==1.9.0
    backports.functools-lru-cache==1.5
    basemap==1.1.0
    cycler==0.10.0
    deprecation==2.0.2
    GDAL==2.2.1
    geographiclib==1.49
    geopy==1.13.0
    h5py==2.7.1
    kiwisolver==1.0.1
    matplotlib==2.2.2
    netCDF4==1.3.1
    numpy==1.14.2
    packaging==17.1
    Pillow==5.1.0
    pkg-resources==0.0.0
    pyparsing==2.2.0
    pyproj==1.9.5.1
    pyshp==1.2.12
    python-dateutil==2.7.2
    pytz==2018.4
    scipy==1.0.1
    six==1.11.0
    subprocess32==3.2.7
    wradlib==0.9.0
    xmltodict==0.11.0