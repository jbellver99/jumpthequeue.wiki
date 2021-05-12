In this section we will see everything related to Docker, from the installation of Docker in our local machine to the creation of images from a Dockerfile and the creation of docker-compose files for the deployment of our containers.

## What is Docker?
The idea behind Docker is to create light and portable containers for the software applications that can be executed in any machine with Docker installed, independently of the operating system that the machine is working with, facilitating also the deployments.

![](https://sysadm.es/wp-content/uploads/2020/12/docker_logo.png)

Docker allows me to put into a container everything that my application needs in order to be executed. So, I can take this container to any machine with Docker installed and execute my application with no need of doing anything else. I will execute mi application from the Docker container, and inside of it I will find all the libraries and things that my application needs in orden to work correctly.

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

![](https://user-images.githubusercontent.com/83341103/117959934-c88be680-b31c-11eb-85ad-44bed9b2357d.PNG)

> ℹ️ También podemos comprobar las imagenes de docker ejecutando la orden: `docker images`.

### Dockerfile Java
Ahora vamos a crear el Dockerfile para nuestra parte de back-end. Lo primero es dirigirse al directorio donde se encunetra nuestra aplicación Java `C:\...\worspaces\main\jumpthequeue\java` y crear, como antes un fichero Dockerfile. Esta vez, dentro del Dockerfile pondremos los siguiente:

```
FROM maven:3.6-jdk-11 AS build
WORKDIR /app
COPY jtqj/ /app
RUN mvn clean install

FROM adoptopenjdk/openjdk11:jre-11.0.4_11-alpine
WORKDIR /app
COPY --from=build /app/server/target/jtqj-server-bootified.war /app/jumpthequeue.war
ENTRYPOINT ["java","-jar","/app/jumpthequeue.war"]
EXPOSE 8081
```

Lo que hace este Dockerfile es:
1. `FROM` Especifica la imagen que vamos a utilizar (`maven:3.6-jdk-11`).
2. `WORKDIR` Especificamos el directorio donde vamos a trabajar (`app`).
3. `COPY` Copiamos todo lo que hay dentro de `jtqj/` en el directorio de trabajo.
4. `RUN` Ejecutamos la orden `mvn clean install` para montar nuestra aplicación.
5. `FROM` Especificamos que se va utilizar la imagen `adoptopenjdk/openjdk11:jre-11.0.4_11-alpine`.
6. `WORKDIR` Especificamos el directorio de trabajo.
7. `COPY` Copiamos el archivo war que se crea al ejecutar la orden `mvn clean install` al directorio de trabajo.
8. `ENTRYPOINT` Ejecutamos la aplicación Java que acabamos de copiar en el directorio de trabajo.
9. `EXPOSE` Indicamos en que puerto de nuestra máquina se ejecutara la aplicación.

Ahora, como hemos hecho antes con la parte de angular ejecutaremos la orden de docker para montar la imagen:

`docker build -t jump-the-queue/java .`

Una vez termine de ejecutarse la orden podemos comprobar que la imagen se ha creado correctamente:

![](https://user-images.githubusercontent.com/83341103/117962307-5f59a280-b31f-11eb-94f4-9b6e1c72bfa5.PNG)

## Creación de los contenedores
