```
apiVersion: v1
kind: Pod
metadata:
  name: cloud-workshop-{이름으로변경}
  namespace: sw-edu
  labels:
    app: cloud-workshop-{이름으로변경}
    title: cloud-workshop
spec:
  containers:
    - name: cloud-workshop-{이름으로변경}
      image: 'ktedu.duckdns.org:40002/edu/springcloud/workshop:1.1'   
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
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: cloud-workshop-{이름으로변경}
  namespace: sw-edu
data:
  PROPERTIES_NAME: {이름}-okd
  PROPERTIES_NUMBER: '100000' 
---
kind: Service
apiVersion: v1
metadata:
  name: cloud-workshop-{이름으로변경}
  namespace: sw-edu
spec:
  ports:
    - name: workshop
      protocol: TCP
      port: 8080
      targetPort: 8080
  selector:
    app: cloud-workshop-{이름으로변경}
---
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
          image: 'ktedu.duckdns.org:40002/edu/springcloud/workshop:1.1'   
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
---
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: cloud-workshop-{이름으로변경}
  namespace: sw-edu
spec:
  host: cloud-workshop-{이름으로변경}.211-34-231-82.nip.io
  to:
    kind: Service
    name: cloud-workshop-{이름으로변경}
  port:
    targetPort: workshop

```