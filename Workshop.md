```
apiVersion: v1
kind: Pod
metadata:
  name: cloud-workshop-{이름으로 변경}
  namespace: sw-edu
  labels:
    app: cloud-workshop-{이름으로 변경}
spec:
  containers:
    - name: cloud-workshop-{이름으로 변경}
      image: 'ktedu.duckdns.org:40002/edu/springcloud/workshop:1.0'   
      ports:
        - containerPort: 8080
  imagePullSecrets:
    - name: edu-habor        
```