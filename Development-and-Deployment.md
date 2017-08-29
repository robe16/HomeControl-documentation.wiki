Work is underway to automate the continuous development and continuous development of the HomeControl environments.

The following demonstrations the approach being taken:
![Dev and Deploy Process](https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/target-process.png)
Source: [https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/](https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/)

SSH passwordless login has been setup between the CICD server and the server(s) that the Docker images will be deployed on as per the instructions detailed [here](https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/). It is to be noted that the [private key must be placed in the `/var/lib/jenkins/.ssh` directory](https://stackoverflow.com/a/38546769) with the [relevant permissions set](https://stackoverflow.com/a/40258272) in order for passwordless access to be granted.

**It should be noted that no tests have been written for any of the HomeControl applications and relevant tests should be run as part of the deployment pipeline**

## Jenkins
Each repository will contain a Jenkinsfile that is broken down into the following stages:
* Parameters - set the variables passed through from the pipeline configuration
* Checkout - retrieve the repository files from GitHub
* Build - build Docker image and store in Docker registry
* Deploy - run the newly created Docker image on the destination server
* Start Container - start a Docker container from the image created as part of the pipeline build

For simplicity, Jenkins has been configured to poll the GitHub repository as opposed to setting up a hook back to the Jenkins server.

### Parameters
The following section details the parameters configured as part of the pipeline to be passed into the Jenkinsfile for each of the project applications:

**HomeControl-webserver**
* `githubUrl` - String Parameter: GitHub URL for checking out project
* `appName` - String Parameter: Name of application for Docker image and container
* `deploymentServer` - String Parameter: Server to deploy the Docker container
* `deploymentUsername` - Username for the server the Docker container will be deployed to (used for ssh/scp)
* `portApplication` - Port number for python application running within container
* `portMapped` - Port number to map portApplication to
* `portServer` - Port number that the core server application listens on

## Docker
Each repository will contain a Dockerfile that has the required Docker instructions to create an image for deployment to a Raspberry Pi running Raspbian Jessie.

## Kubernetes
No work has been progressed in configuring Kubernetes to date. This section will be updated in due course when progress has been made.