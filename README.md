## Домашнее задание по теме Helm

### Задание 1 - Подготовить Helm chart для приложения

1. Собрал простейшее приложение из [деплоя](deployment.yml) и [сервиса](service.yml)
2. Создал helm chart

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1$ helm create my-helm
Creating my-helm
```

3. Убрал из шаблонов все предустановленные шаблоны, скопировал свои манифесты и сделал из них шаблоны [deployment](task1/my-helm/templates/deployment.yml) и [service](task1/my-helm/templates/service.yml)
4. Заполнил значениями [values](task1/my-helm/values.yaml)
5. Проверил, какие манифесты создает шаблонизатор Helm

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm template my-helm .
---
# Source: my-helm/templates/service.yml
apiVersion: v1
kind: Service
metadata:
  name: helm-app-service
spec:
  selector:
    app: helm-app
  ports:
    - name: mtool-port
      protocol: TCP
      port: 10080
      targetPort: 8080

---
# Source: my-helm/templates/deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: helm-app
  labels:
    app: helm-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: helm-app
  template:
    metadata:
      labels:
        app: helm-app
    spec:
      containers:
        - name: mtool
          image: wbitt/network-multitool
          ports:
            - containerPort: 80
          env:
            - name:  HTTP_PORT
              value: 8080
            - name:  FIRST_NAME
              value: Vaily
            - name:  LAST_NAME
              value: Pupkin

```
