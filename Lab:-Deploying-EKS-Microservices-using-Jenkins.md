# Deploying EKS Microservices using Jenkins

In this lab we will be doing below steps:
- We will build the docker image and push it to ECR.
- Then Pull the image on Spinnaker and try to do deployments with the help of Spinnaker.

* [Repository](https://github.com/OT-TRAINING/spinnaker-study)
* [Spinnaker](http://spinnaker.mygurukulam.org/)
* [Jenkins](http://jenkins.mygurukulam.org:8080)

## Prerequisites

Before starting working on the Lab, Make sure you are sharing your `GITHUB Token` and `YOUR_TEAM_NAME` with Instructor of the workshop so that they can add your account in Spinnaker from the back-end. 

Now Fork the [Spinnaker-Study Repository](https://github.com/OT-TRAINING/spinnaker-study) into your Public Github account and then clone it to your local.

Notice the manifests/deploy-microservice.yml file, and see the Deployment, and the Service.

Now we need to make updates on the all the files present under `manifests` directory and replace `mild-temper` with `YOUR-NAME` or `YOUR-TEAM-NAME` .

After making the updates you are good to push your code back to your repository.

## Now we are good to start with our Lab.

### Setting up a Jenkins job

   1. Open [Jenkins](http://jenkins.mygurukulam.org:8080) and login with the `username: spinnaker` and `password: timeisluxury`

   2. Click on New Item, and a `Pipeline Job` in Jenkins

   3. Name your job `<YOUR-TEAM-NAME>-microservice`, and click Ok

   4. Under `Build Triggers`, select `Poll SCM`, and in the text area enter `* * * * *`.

   5. Under Pipeline, change Definition to `Pipeline Script from SCM`.

   6. Change SCM to `Git`, and enter your repository URL that you cloned for your team i.e. [Spinnaker-Study](https://github.com/OT-TRAINING/spinnaker-study.git) repository


### Setting up a Spinnaker Application
