Work is underway to automate the continuous development and continuous development of the HomeControl environments.

The following demonstrations the approach being taken:
![Dev and Deploy Process](https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/target-process.png)
Source: [https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/](https://tech.winton.com/2017/04/continuous-deployment-of-containerised-microservic/)

**It should be noted that no tests have been written for any of the HomeControl applications and relevant tests should be run as part of the deployment pipeline**

## Jenkins
Each repository will contain a Jenkinsfile that is broken down into the following stages:
* Prepare - set the variables to be used through the rest of the Jenkins process
* Checkout - retrieve the repository files from GitHub
* Build - build Docker image and store in Docker registry
* Deploy - run the newly created Docker image on the destination server

For simplicity, Jenkins has been configured to poll the GitHub repository as opposed to setting up a hook back to the Jenkins server.

## Docker
Each repository will contain a Dockerfile that has the required Docker instructions to create an image for deployment to a Raspberry Pi running Raspbian Jessie.

## Kubernetes
No work has been progressed in configuring Kubernetes to date. This section will be updated in due course when progress has been made.