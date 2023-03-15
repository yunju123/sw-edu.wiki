```
apiVersion: v1
kind: Pod
metadata:
  name: config-server
  labels:
    app: config-server
  namespace: sw-edu
spec:
  containers:
    - name: config-server
      image: ktedu.duckdns.org:40002/edu/spring-cloud-config-server:latest
      env:
      - name: SPRING_CLOUD_CONFIG_SERVER_GIT_URI
        value: "https://github.com/yunju123/sw-edu-config"
      ports:
        - containerPort: 8888
  imagePullSecrets:
    - name: edu-habor
---
apiVersion: v1
kind: Service
metadata:
  name: config-server
  namespace: sw-edu
spec:
  selector:
    app: config-server
  ports:
    - name: config-server
      protocol: TCP
      port: 8888
      targetPort: 8888
```