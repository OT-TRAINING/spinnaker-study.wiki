
Base work:

1. Create a new Application with name "Deployment-strategies-<<your-name>>"
[[images/1.png]]
2. Create a pipeline "Service" to Deploy a service which will be used to access the application. 
   click on "Add stage" and select "Deploy(Manifest)" and add the following manifest
[[images/2.png]]
```
apiVersion: v1
kind: Service
metadata:
  labels:
    app: nginx
  name: nginx-clusterip
spec:
  ports:
    - name: http
      port: 80
      targetPort: 80
  selector:
    appp: nginx
  type: ClusterIP
```
[[images/3.png]]
trigger the service pipeline.

3. Create a pipeline "Deployment" to Deploy a replica-set of your required application  
  
configure a automated trigger in that application.
[[images/4.png]]
click on "Add stage" and select "Deploy(Manifest)" and add the following manifest.
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  labels:
    app: nginx
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - image: 702037529261.dkr.ecr.us-west-2.amazonaws.com/tony-stark-microservice
          name: web
```
Remember to replace the image with the one which you have pushed into ECR and also dont mention the tag.
trigger the pipeline with image tag one.
and check the infrastructure-Clusters section. you will find a Replicaset web-v000 deployed over there. 

Deployment Strategies
1. Highlander:
edit the "deployment" pipeline
enable the "Rollout Strategy Options"
select the namespace in which you had deployed the Cluster-ip Service (Default in our case)
select the service
select "Highlander" as Strategy
save the application and trigger the pipeline with a different image tag.
and check the infrastructure-Clusters section. you will find a Replicaset web-v001 deployed over there and web-v000 will get automatically removed.

2. 