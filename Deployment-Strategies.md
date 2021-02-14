
Base work:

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

Deploy the Service

1. 