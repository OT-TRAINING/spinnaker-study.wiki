# Spinnaker_Lab_01

Here we will be :

```bash
* Deploying EKS Microservices
```

<p width="100" height="100" align="center"> <img src="https://camo.githubusercontent.com/15c4e707a75b7f0101905956069f28ce0091db6d037c433bd68ead2b627f3901/68747470733a2f2f7777772e6163657364762e6f72672f77702d636f6e74656e742f75706c6f6164732f323031382f30362f4974732d74696d652e2e706e67" width="350" height="350" /> </p>

## Setting Up Jenkins Job

* Open Jenkins at http://jenkins.mygurukulam.org:8080 and login with the username spinnaker and password timeisluxury

* Click on New Item, and a Pipeline Job in Jenkins.

* Name your job "your-team-name"-microservice, and click Ok.

* Under Build Triggers, select Poll SCM, and in the text area enter * * * * *

* Under Pipeline, change Definition to Pipeline Script from SCM.

* Change SCM to Git, and enter your repository URL that you cloned for your team.

As shown below,

<p align="center"> <img src="https://github.com/OT-TRAINING/spinnaker-study/blob/master/images/3.png"> </p>

<p align="center"> <img src="https://github.com/OT-TRAINING/spinnaker-study/blob/master/images/4.png"> </p>

## Setting up a Spinnaker Application

* Open Spinnaker at address at http://spinnaker.mygurukulam.org, this is not secure so don’t place any personal information:

* Once there create an Application with the name: <your-team-name>-microservice

* Add an email

* In Repo Type add github

* In Description, add a description of your choosing

* Create an instance port of 80

In the next lab, we will create pipeline for the application created.
