In this part we will talk about how to launch Nexus and create a repository which we will use in a future topic.

## What is Nexus?
Nexus Repository OSS is an open source repository that supports many artifact formats, including Docker, Java™, and npm. With the Nexus tool integration, pipelines in your toolchain can publish and retrieve versioned apps and their dependencies by using central repositories that are accessible from other environments.

![](https://repository.liferay.com/nexus/images/NexusRepoMngr_withSonatype@3x.png)

We will be using Nexus to store the Docker images which we will create on a repository.

## Launching Nexus
The Nexus container is also created on one of the services that we have on the docker-compose file which we did before, specifically:

```
nexus:
        image: sonatype/nexus3
        container_name: 'nexus'
        ports:
            - '8081:8081'
            - '8090:8082'
        networks:
            - cicd
        volumes:
            - /nexus-data:/nexus-data
```

we can see here that we are creating a container named "nexus" based on the image "sonatype/nexus", which is going to be exposed in the ports: 8081 and 8090 (the port 8090 will be explained afterwards, when making the Jenkins pipeline) and it is connected to the same network as our SonarQube service, to cicd.

As we already executed the order `docker-compose up -d` before and the nexus service was already in our docker-compose file we are able to access the Nexus repository page by entering `http://localhost:8081` in our web browser.

## Setting up Nexus
As we access the Nexus repository page we can see in the top right corner a button saying "Sing In". If it is the first time entering Nexus the username will be: `admin` and the password can be find inside a folder of the our Nexus container files. To see this password first execute the order: `docker container ls` to know the containers ID, then type the following order with the corresponding container ID: `docker exec -it "container ID" 

Once you have entered you will be asked to change the password for future logins.


***

**Next Chapter**: [Jenkins](https://github.com/jbellver99/jumpthequeue/wiki/Jenkins)