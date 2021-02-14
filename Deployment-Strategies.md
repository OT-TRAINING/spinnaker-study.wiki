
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

3. Create a pipeline "Deployment" to Deploy a replica-set of of your required application  
   click on "Add stage" and select "Deploy(Manifest)" and add the following manifest.
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  labels:
    app: nginx
  name: web
  namespace: kubedeck
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - image: 854771802955.dkr.ecr.us-west-2.amazonaws.com/spinnaker/test-spin
          name: testnginx
```