In this section we will see everything related to Docker, from the installation of Docker in our local machine to the creation of images from a Dockerfile and the creation of docker-compose files for the deployment of our containers.

## What is Docker?
The idea behind Docker is to create light and portable containers for the software applications that can be executed in any machine with Docker installed, independently of the operating system that the machine is working with, facilitating also the deployments.

![](https://sysadm.es/wp-content/uploads/2020/12/docker_logo.png)

Docker allows me to put into a container everything that my application needs in order to be executed. So, I can take this container to any machine with Docker installed and execute my application with no need of doing anything else. I will execute mi application from the Docker container, and inside of it I will find all the libraries and things that my application needs in order to work correctly.

## Installing Docker in our machine
The first thing that we need in order to create and launch our Docker images is installing Docker's application from its web page, available in the following [link](https://www.docker.com/products/docker-app).
Once we have the file downloaded, we will make double click on it to execute the installer. Just follow the steps in the wizard installer until the installation is finished. 

Now we have Docker installed in our machine, but if we try to execute it the Docker server would not be able to connect as we need to install a Linux subsystem in our computer. For this we will follow this steps:

### 1. Enabling the Windows subsystem for Linux
Open PowerShell as administrator and execute the following order:

`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

### 2. Enabling the virtual machine feature
Open PowerShell as administrator and execute:

`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

Restart the machine to complete the WSL installation and the WSL2 update.

### 3. Linux kernel update package download
1. Download the latest version:
[https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)

2. Execute the update package downloaded in the previous step. (Double click on it to execute the package. Elevated permits will be asked. Select "Yes" to approve the installation).

### 4. Defining WSL 2 as the default version
Open PowerShell as administrator and execute the following order to establish the WSL 2 version as the predefined when installing a new Linux distribution:

`wsl --set-default-version 2`

### 5. Install of the Linux distribution that you want
1. Open [Microsoft Store](https://aka.ms/wslstore) and select your favorite Linux distribution.

2. In the distribution page, select "Get".

3. Start the distribution, you will have to create a username and a password for the new Linux distribution.


Once the Linux distribution is installed, simply restart the Docker application and you will be able to see that the server is now "Running".

## Creating images using a Dockerfile
Now that we have Docker installed in our machine and it works correctly, we are going to start creating the images of our application.

In order to create this images we are going to use some files called "Dockerfiles" which we will need to create. We will need to create a Dockerfile for the Angular side of our application and another Dockerfile for the Java side. We will be starting with the fron-end part.

### Dockerfile Angular
First, what we need to do is place ourselves in the angular directory of our project.

`C:\...\workspaces\main\jumpthequeue\angular`

Here, we are going to create a new file called Dockerfile, without any extension. Inside `C:\...\worspaces\main\jumpthequeue\angular\Dockerfile` we will add the following code:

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

Now we are going to explain what each of these orders do:

1. `FROM` Specifies the Docker image that we are going to use (`node:10-alpine`).
2. `RUN` Executes the specified. In this case: `mkdir -p /app` (create a new directory).
3. `WORKDIR` Specifies the directory where we are going to work. In this case the directory that we have just created.
4. `COPY` Executes the copy order. In our case we are copying the file `package.json` from the application into the new work directory.
5. `RUN` Executes the order `npm install` in order to install the application dependencies.
6. `COPY` Executes the order of copying everything that is the actual directory into the new directory.
7. `RUN` Executes the order `npm run build`. Which creates a folder called `dist` with all the compiled classes of our application.
8. `FROM` Specifies that we are now going to use the image `nginx:latest` (as it is the server that we will use to launch our application).
9. `COPY` Copies all the code in the folder `/app/dist/angular` into the folder where the nginx web application are stored.

Now that we have our Dockerfile done, the following step is to build our Docker image. For doing this we will need to be inside the directory where the Dockerfile is located and execute the following order in our terminal:

`docker build -t jump-the-queue/angular .`

> ℹ️ The -t option in the order specifies how you do you want to name the image.

Once the order finishes its execution, we can check that the image has been created successfully in the "Images" tab inside our Docker application:

![](https://user-images.githubusercontent.com/83341103/117959934-c88be680-b31c-11eb-85ad-44bed9b2357d.PNG)

> ℹ️ We can also check the Docker images by executing the order: `docker images`.

### Dockerfile Java
Now it is time to create the Dockerfile for our back-end side. First of all we will go into the directory where our Java application is located `C:\...\worspaces\main\jumpthequeue\java` and create, as we did before, the Dockerfile. This time the Dockerfile will look a bit different, inside the Dockerfile we will write:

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

What this Dockerfile does is:
1. `FROM` Specifies the image that we are going to use (`maven:3.6-jdk-11`).
2. `WORKDIR` We specify the working directory (`app`).
3. `COPY` We copy everything inside `jtqj/` into the working directory.
4. `RUN` We execute the order `mvn clean install` to build our application.
5. `FROM` We specify that we are now going to use the image `adoptopenjdk/openjdk11:jre-11.0.4_11-alpine`.
6. `WORKDIR` We specify the working directory.
7. `COPY` We copy the `war` file created when executing he order `mvn clean install` into the working directory.
8. `ENTRYPOINT` We execute the Java application that we have just copied.
9. `EXPOSE` We indicate in which port of our computer the application will be executed.

Now, as we did before with the Angular side, we will execute the Docker order to build our image:

`docker build -t jump-the-queue/java .`

Once it is finished, we can check that the image was correctly created:

![](https://user-images.githubusercontent.com/83341103/117962307-5f59a280-b31f-11eb-94f4-9b6e1c72bfa5.PNG)

## Creating the containers
After creating the images for both parts of our application we are going to create the corresponding Docker containers in order to launch our application.
Inside our machines terminal we will execute the following orders:

`docker run --name jump-the-queue/angular -p 80:80 -d jump-the-queue/angular`

`docker run --name jump-the-queue/java -p 8081:8080 -d jump-the-queue/java`

What this does is creating a container based on the image that we specify at the end of the order. The `--name` option is for setting the name of our container, the `-p` option is for exposing the ports where our application will be launched and the `-d` option is for running our containers in the background.

