In this section we are going to look everything about Kubernetes. We will see what Kubernetes is, and explain how to install it into our machines in order to deploy our jump-the-queue application.

## What is Kubernetes?
Kubernetes is a portable and extensible opensource platform used to administrate workloads and services. Kubernetes facilitates automation and the declarative configuration.

Kubernetes has various characteristics and it can be seen as a: container platform, a microservices platform or as a cloud portable platform.

![](https://blog.jbcnconf.com/wp-content/uploads/2020/06/Kubernetes-logo-1.png)

We are going to be using Kubernetes for the same purposes as Docker, it can be said that in the end we are getting the same results as we did with Docker, but it is important to know about other ways to deploy our application.

> ℹ️ It is important to know about Kubernetes as it is the standard for managing containers in many devops environments such as AWS and Azure.

## Installing Kubernetes in our machine
There are many ways to install Kubernetes in our computer, but we are going to do this with our Docker Desktop application.

First we are going to look at a few things that we need in order to get started. The first thing is to look if we have Hyper-V enabled, we can check this by going into: `Control Panel > Programs > Turn Windows features on or off > Tick the Hyper-V section`. Now enter into the Docker Desktop application and head over to settings and into the Kubernetes section, and tick the "Enable Kubernetes" box and click on apply.

Now we are going to install `kubectl`. Click on the [Link](https://storage.googleapis.com/kubernetes-release/release/v1.21.0/bin/windows/amd64/kubectl.exe) to download the latest version of `kubectl`.

> ℹ️ `kubectl` is the command line utility you use to operate and manage Kubernetes.

Leave the downloaded file wherever you desire, but remember the path where it is in order to finish its configuration. Now head over to: `Control Panel > Search for "Environment" > Edit environment variables for your account` a new window will pop-up, now double click on the "PATH" variable and add a new one pointing to where your `kubectl.exe` is located, you should end up with something like this:

![](https://user-images.githubusercontent.com/83341103/119113703-aafa0380-ba25-11eb-82fa-5918a1f85116.PNG)

After doing this we are ready to start our work with Kubernetes.

> ℹ️ You can check that everything is installed correctly by typing `kubectl` in your command line.

## Deploying our Jump The Queue app
As we did before with Docker, we are going to need to create two different files, one for our Angular side and one for our Java side. Lets get started with our Angular side.

### Angular deployment
First of all we will need to push our Docker image into the Docker Hub repository.

> ⚠️ This is not the best way to do it, but we will explain this in the next section.

Open your terminal and head into your Angular project folder `C:\...\workspaces\main\jumpthequeue\angular` and execute the following order:

`docker tag jump-the-queue/angular:latest jbellver99/jumpthequeue-angular:latest`.

What we are doing here is tagging the image we had of our angular project with our Docker Hub repository, now we are going to push this image into the Docker Hub:

`docker push jbellver99/jumpthequeue-angular:latest`.

> ℹ️ `jbellver99` refers to my repository, you should put there your Docker Hub repository.

Now that we have pushed our image into the Docker Hub repository lets create the deployment file for Kubernetes. In the same directory add a new file called `angular-deployment.yaml` and add the following code:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: angular-deployment
  labels:
    app: jump-the-queue-angular
spec:
  selector:
    matchLabels:
      app: jump-the-queue-angular
  template:
    metadata:
      labels:
        app: jump-the-queue-angular
    spec:
      containers:
      - name: jump-the-queue-angular
        image: jbellver99/jumpthequeue-angular
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
        ports:
        - containerPort: 80
```

What we are doing here is creating a deployment called `jump-the-queue-angular` which is based on the image that we just pushed into our repository `jbellver99/jumpthequeue-angular`.

Now inside your console execute the following order:

`kubectl create -f angular-deployment.yaml`

Everything should work and you should be able to access your Angular application by entering to the following URL: `http://localhost:80`.

> ℹ️ To check if an error occurred or if the container is running you can execute the following order in your command line: `kubectl get pods`.

### Java deployment
Now we are going to do the same thing we did before but with our Java side.

> ℹ️ Remember to tag your Docker image and push it into you docker Hub repository.

Inside `C:\...\workspaces\main\java` add a new file called `java-deployment.yaml` with the following code:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-deployment
  labels:
    app: jump-the-queue-java
spec:
  selector:
    matchLabels:
      app: jump-the-queue-java
  template:
    metadata:
      labels:
        app: jump-the-queue-java
    spec:
      containers:
      - name: jump-the-queue-java
        image: jbellver99/jumpthequeue-java
        resources:
          limits:
            memory: "128Mi"
            cpu: "500m"
        ports:
        - containerPort: 8081
```

Just like we did before, this is going to create a deployment called `jump-the-queue-java` based on our `jbellver99/jumpthequeue-java` image. After doing this just execute in your terminal:

`kubectl create -f java-deployment.yaml`

### Pulling images from a private repository
As it was mentioned before, pushing the images into the Docker Hub repository is not a good idea as the images here become public for everyone and it could be the case that you do not want share with everyone your images, so we are going to use 