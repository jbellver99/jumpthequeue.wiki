Now that we have everything set up lets start creating and building the pipelines for the build, test and deployment of our application.

## Creating the pipeline
We are going to create two pipelines, one for our Angular side of the application and one for the Java side. Lets start with The Angular side first.

### Angular pipeline
In our Jenkins Dashboard click on the "new Item" button in the menu, enter a name for the Angular pipeline and select The "Pipeline" option.

![](https://user-images.githubusercontent.com/83341103/118247444-7a551f80-b4a3-11eb-9e24-39cd33bf2cc8.PNG)

Specify that it is a GitHub project and add the Project url.

> ℹ️ We are going to clone the application code from GitHub, so you will need to upload your project into a GitHub repository.

Then scroll down to the "Pipeline" section and specify that it is a "Pipeline script from SCM", enter the Repository URL and the GitHub credentials that we created when setting up Jenkins. We will be using a Jenkinsfile to execute the pipeline, so in the section "Script path" add the path to our Jenkinsfile. In our project repository add a folder inside `cicd` called angular and just create a file called Jenkinsfile with no extension.

Inside this file we will add the following script:

```
pipeline {
    agent any
    
    tools {
        nodejs "nodejs"
        maven "maven"
    }

    options{
        disableConcurrentBuilds()
    }

    environment {

        angularDir = 'angular'

        srcDir = 'angular/src'

        sonarTool = 'SonarScanner'

        sonarEnv = "SonarQube"

        nexusUrl = 'http://localhost:8090/repository/jump-the-queue/'
        
        dockerRegistryCredentials = 'nexus'
        
        dockerTool = 'docker'
    }

    stages {
        stage ('Install Application') {
            steps {
                dir(angularDir) {
                    sh """npm install"""
                }
            }
        }

        stage ('SonarQube Code Analysis') {
            steps {
                script {
                    def scannerHome = tool sonarTool
                    withSonarQubeEnv(sonarEnv) {
                        sh """${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=angular \
                            -Dsonar.sources=${srcDir}
                        """
                    }
                }
            }
        }

        stage ('Build Application') {
            steps {
                dir(angularDir) {
                    sh """npm run build"""
                }
            }
        }

        stage ('Create The Docker Image & Upload To Nexus') {
            steps {
                script {
                    dir(angularDir) {
                        tool dockerTool
                        docker.withTool(dockerTool) {
                            docker.withRegistry(nexusUrl, dockerRegistryCredentials) {
                                def image = docker.build("angular")
                                image.push("latest")
                            }
                        }
                    }
                }
            }
        }
    }
}
```

Lets explain what we are doing here:

1. Specify the tools that we are going to use, that are `nodejs` and `maven` (we need to put the names that we gave in our configuration).
2. We are creating some environment variables that we are going to use. These are the directory where our Angular project is, the names of the SonarQube server and SonarQube Scanner that we configured before, the Docker tool that we configured and the Nexus URL repository and credentials that we added into Jenkins.
3. In the first stage we are just installing our application with the order `npm install` inside our Angular directory.
4. Now we are going to use SonarQube to analyze our code. What we are doing here specifying our SonarQube server and calling our scanner, telling him where the source code of our application is located.ç
5. Then we are going to build our application, executing the order `npm run build` inside our Angular directory.
6. Lastly, we are going to build our Docker image and upload it into our Nexus repository. Inside our Angular directory, where we have our Dockerfile we will use the `.withTool()` method to specify that we will be using Docker order, the method `.withRegistry(nexusUrl, dockerRegistryCredentials)` is equivalent to making a `docker login` into our Nexus repository with our credentials. Then we will build the image using the `.build()` method and push it into the repository wit the `.push()` method.

Now just click on the "Build Now" button and wait for the pipeline to execute. If everything has worked correctly you will your pipeline stages in green:

![](https://user-images.githubusercontent.com/83341103/118250099-665eed00-b4a6-11eb-9fbc-ee0b65f54642.PNG)

And you we can go into our SonarQube and Nexus pages to check if the code has been analyzed and if the image has been uploaded into our repository:

![](https://user-images.githubusercontent.com/83341103/118250430-c3f33980-b4a6-11eb-90e5-b20d2252615c.PNG)

![](https://user-images.githubusercontent.com/83341103/118250414-bd64c200-b4a6-11eb-9ddf-1a13f6c7a415.PNG)

### Java pipeline
Now we are going to do the same thing as we did with the Angular side but changing slightly our Jenkinsfile.

First add a new folder called java inside `cicd` and inside this folder add a file called Jenkinsfile with the following script:

```
pipeline {
    agent any

    tools {
        maven "maven"
    }

    environment {
        javaDir = 'java'

        workDir = 'java/jtqj'

        sonarTool = 'SonarScanner'

        sonarEnv = "SonarQube"

        nexusUrl = 'http://localhost:8090/repository/jump-the-queue/'

        dockerRegistryCredentials = 'nexus'

        dockerTool = 'docker'
    }

    stages {
        stage ('Install Application') {
            steps {
                dir(workDir) {
                    sh """mvn clean install"""
                }
            }
        }

        stage ('Unit Tests') {
            steps {
                dir(workDir) {
                    sh """mvn clean test"""
                }
            }
        }

        stage ('SonarQube Code Analysis') {
            steps {
                script {
                    dir(workDir) {
                        withSonarQubeEnv(sonarEnv) {
                            sh """mvn sonar:sonar"""
                        }
                    }
                }
            }
        }

        stage ('Build Application') {
            steps {
                dir(workDir) {
                    sh """mvn clean package"""
                }
            }
        }

        stage ('Create The Docker Image & Upload To Nexus') {
            steps {
                script {
                    dir(javaDir){
                        tool dockerTool
                        docker.withTool(dockerTool) {
                            docker.withRegistry(nexusUrl, dockerRegistryCredentials) {
                                def image = docker.build("java")
                                image.push("latest")
                            }
                        }
                    }
                }
            }
        }
    }
}
```

What we are doing here is:
1. Specifying the tools that we are going to use.
2. Setting some environment variables just like we did with the Angular side.
3. In the first stage we are going to install the application using the order `mvn clean install`.
4. Then we are going to pass some unit tests by executing the order `mvn clean test`.
5. Then we will send our code into our SonarQube server in order to analyze it, but this time we are going to use the order `mvn sonar:sonar`.
6. Afterwards we will build our application with `mvn clean package`.
7. Lastly, just like we did before we will build our Docker image and upload it into Nexus.

Create a new pipeline for the Java side and click on "Build Now" and just wait until the execution has finished. We can check that everything has worked correctly, just like before.


***

**Next Chapter**: [Kubernetes](https://github.com/jbellver99/jumpthequeue/wiki/Kubernetes)