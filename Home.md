# Manual de usuario
## Requisitos
1. Es necesario tener al menos 9 GB de memoria disponibles. Esto es debido al gran volumen de datos que vamos a utilizar.
2. Es requisito tener Docker instalado y ejecutando.
3. Es necesario tener Firefox instalado.
## Instalación
### Programa para la descarga y procesamiento de los datos
1. En primer lugar deberemos hacer un git clone o descargar el zip del repositorio:: `git clone https://github.com/CeliaDiaz17/Multiagentes.git`
2. Una vez clonado el repositorio o descomprimido el proyecto en la ruta deseada deberemos ejecutar el archivo config.ps1: `.\config.ps1`
3. Ejecutar el siguiente comando para ejecutar el programa: `python main.py`

### Api
1. Es necesario abrir una terminal y situarse en la carpeta Api del proyecto (si ya se encontraba en el directorio del proyecto puede usar el siguiente comando `cd API`).

2. Tras esto ejecutaremos el siguiente comando para poder crear el docker y ejecutar la api: `docker-compose up --build`

3. La api se ejecutara en el siguiente [enlace](http://127.0.0.1:8080/). 

IMPORTANTE: una vez finalizado el uso de la api es muy importante ejecutar el siguiente comando para poder tirar el docker `docker-compose down`

# Documentación
La documentación del proyecto se encuentra en el siguiente [enlace]()