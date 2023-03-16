1.2 버전은 pom에서 sleuth를 제거하고 다음을 추가 하였다. 

```
        <dependency>
            <groupId>io.opentracing.contrib</groupId>
            <artifactId>opentracing-spring-jaeger-cloud-starter</artifactId>
            <version>3.1.2</version>
        </dependency>
```
위를 추가 시키고 아래 내용을 application.yml에 추가 하였다. 

```
opentracing:
  jaeger:
    enabled: true
    enable-b3-propagation: true
    udp-sender:
      host: localhost
    log-spans: true
    service-name: ${spring.application.name}
```

위 내용은 jaeger agent가 auto injection으로 sidecar 뜰수 있기 떄문인데, 모든 pod에 다 떠도 문제 없을 지 내일 직접 확인 해 봐야 함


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