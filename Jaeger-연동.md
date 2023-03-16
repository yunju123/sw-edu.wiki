```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloud-workshop-{이름으로변경}
  namespace: sw-edu
  annotations:
    "sidecar.jaegertracing.io/inject": "true"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cloud-workshop-{이름으로변경}
  template:
    metadata:
      labels:
        app: cloud-workshop-{이름으로변경}
        title: cloud-workshop
    spec:
      containers:
        - name: cloud-workshop-{이름으로변경}
          image: 'ktedu.duckdns.org:40002/edu/springcloud/workshop:1.2'   
          ports:
            - containerPort: 8080
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: okd
            - name: TZ
              value: Asia/Seoul
            - name: eureka.client.serviceUrl.defaultZone
              value: http://eureka-server:8761/eureka
          envFrom:
            - configMapRef:
                name: cloud-workshop-{이름으로변경}
      imagePullSecrets:
        - name: edu-habor
```