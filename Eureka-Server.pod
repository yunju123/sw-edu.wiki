apiVersion: v1
kind: Pod
metadata:
  name: eureka-server
  labels:
    app: eureka-server
  namespace: sw-edu
spec:
  containers:
    - name: eureka-server
      image: ktedu.duckdns.org:40002/edu/springcloud/eureka:latest
      ports:
        - containerPort: 8761
