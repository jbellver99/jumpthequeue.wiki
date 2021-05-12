En este apartado se verá todo lo relativo a Docker, desde su intalación en nuestra máquina hasta la creación de imágenes desde un fichero Dockerfile y la creación de ficheros docker-compose para el despliegue de contenedores.

## ¿Qué es Docker?
La idea detras de Docker es crear contenedores ligeros y portables para las aplicaciones software que puedan ejecutarse en cualquier máquina con Docker instalado, independientemente del sistema operativo que la máquina tenga por debajo, facilitando asi tambien los despliegues.

![](https://sysadm.es/wp-content/uploads/2020/12/docker_logo.png)

Docker me permite meter en un contenedor todas aquellas cosas que mi aplicación necesita para ser ejecutada y la propia aplicación. Así, yo puedo llevarme ese contenedor a cualquier máquina que tenga instalado docker y ejecutar la aplicación sin tener que hacer nada más. Yo ejecutaré mi aplicación desde el contenedor de docker, y dentro de él estarán todas las librerías y cosas que necesita dicha aplicación para funcionar correctamente.

## Instalación de Docker en nuestra máquina
Lo primero que necesitamos para poder crear y lanzar a ejecución nuestras imagenes de Docker es instalar la aplicación de su página web, pulsando en el siguiente [enlace](https://www.docker.com/products/docker-app).
Una vez tengamos el archivo descargado, hacemos docble-click sobre el para ejecutar el instalador. Sigue los pasos del instalador hasta que la instalación haya terminado.

Ahora ya tenemos Docker instalado en nuestra máquina, pero si tratamos de ejecutarlo ahora el servidor de Docker no podra conectarse debido a que no tenemos un subsistema Linux instalado en nuestra máquina. Para ello ejecutaremos los siguientes pasos:

### 1. Habilitación del subsistema de Windows para Linux
Abre el PowerShell como administrador y ejecuta la siguiente orden:

`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

### 2. Habilitación de la característica Maquina Virtual
Abre el PowerShell como administrador y ejecuta:

`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

Reinicia la máquina para completar la instalación de WSL y la actualización a WSL2.

### 3. Descarga del paquete de actualización del kernel de Linux
1. Descargue la versión más reciente:
[https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

2. Ejecuta el paquete de actualización que descargaste en el paso anterior. (Haga doble click para ejecutarlo. Se le pedirán permisos elevados. Seleccione "Sí" para aprobar esta instalación).

### 4. Definición de WSL 2 como versión predeterminada
Abre PowerShell como administrador y ejecuta la siguiente orden para establecer WSL 2 como versión predeterminada al instalar una nueva distribución de Linux:

`wsl --set-default-version 2`

### 5. Instalación de la distribución de Linux que desees
1. Abre [Microsoft Store](https://aka.ms/wslstore) y selecciona tu distribución de Linux favorita.

2. En la página de la distribución, selecciona "Obtener".

3. Inicia la distribución, tendrás que crear una cuenta de usuario y una contraseña para la nueva distribución de Linux.


Una vez instalada la distribución de Linux, simplemente reinicia la aplicación de Docker y podras ver como el servidor esta "Running".

## Creación de imágenes mediante un Dockerfile
Ahora que ya tenemos docker instalado en nuestra máquina y funciona correctamente, vamos a ponernos a crear las imágenes de nuestra aplicación.

Para crear estas imágenes utilizaremos unos ficheros llamados "Dockerfiles" que nosotros creearemos. Vamos a necesitar crear un Dockerfile para la parte de Angular y otro para la parte de Java. Empezaremos con la parte del front-end.

### Dockerfile angular
Lo primero que debemos hacer es ir a la carpeta de angular de nuestro proyecto.

`C:\...\workspaces\main\jumpthequeue\angular`

Aqui vamos a crear un nuevo fichero al que llamaremos Dockerfile, sin ninguna extensión. Dentro de `C:\...\worspaces\main\jumpthequeue\angular\Dockerfile` insertaremos lo siguiente:

```
FROM node:10-alpine as build-step

RUN mkdir -p /app

WORKDIR /app

COPY package.json /app

RUN npm install

COPY . /app

RUN npm run build

#NGINX

FROM nginx:latest

COPY --from=build-step /app/dist/angular /usr/share/nginx/html
```

A continuación se explicara que hace cada una de las ordenes del Dockerfile:

1. `FROM` Especifica la imagen de Docker que vamos a utilizar (`node:10-alpine`).
2. `RUN` Ejecuta la ordene especificada. En este caso: `mkdir -p /app` (creamos un nuevo directorio).
3. `WORKDIR` Especifica el directorio donde trabajaremos. En este caso el directorio que acabamos de crear.
4. `COPY` Ejecuta la orden de copiar. En nuestro caso el archivo `package.json` de la aplicación al nuevo directorio de trabajo
5. `RUN` Ejecuta la orden `npm install` para installar las dependencias de nuestra aplicación.
6. `COPY` Ejecuta la orden de copiar todo lo que hay en el direcotrio actual al nuevo directorio.
7. `RUN` Ejecuta la orden `npm run build`. La cual crea una carpeta llamada `dist` con todo el código compilado de nuestra aplicación.
8. `FROM` Especifica que ahora vamos a utilizar la imagen `nginx:latest` (ya que es el servidor que usaremos par alanzar nuestra aplicación).
9. `COPY` Copia todo el código de la carpeta `/app/dist/angular` a la carpeta donde se encuntran las aplicación web de ngnix.

Ahora que tenemos nuestro Dockefile hecho, lo siguiente es montar nuestra imagen de Docker. Para ello, desde el terminal de nuestra consola, en el directorio que se encuentra nuestro Dockerfile ejecutamos la siguiente orden:

`docker build -t jump-the-queue/angular .`

> ℹ️ La opción -t en la orden especifica que nombre se le quiere poner a la imagen.

Una vez termine de ejecutarse la orden, podemos comprobar que la imagen se ha creado correctamente desde el apartado de "Images" en nuestra aplicación de Docker:

