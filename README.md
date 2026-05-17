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

6. Установил два экземпляра приложения, описанного в чарте

```
lex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install helm-app .
NAME: helm-app
LAST DEPLOYED: Sun May 17 21:02:04 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install  helm-app2 . --set appname=helm-app2 --set container.imageversion=latest
NAME: helm-app2
LAST DEPLOYED: Sun May 17 21:02:29 2026
NAMESPACE: default
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

7. Проверил работу приложений

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
helm-app-755fbcf789-4bqdk    1/1     Running   0          2m31s
helm-app2-667c545cd9-fr46h   1/1     Running   0          2m5s
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl get deploy
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
helm-app    1/1     1            1           2m38s
helm-app2   1/1     1            1           2m12s
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl get svc
NAME                TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)     AGE
helm-app-service    ClusterIP   10.152.183.88   <none>        10080/TCP   2m42s
helm-app2-service   ClusterIP   10.152.183.23   <none>        10080/TCP   2m16s
kubernetes          ClusterIP   10.152.183.1    <none>        443/TCP     19d
```

### Задание 2 - Запуск нескольких экземпляров в разных нэймспейсах

1. Создал нэймспейсы

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl create namespace app1
namespace/app1 created
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl create namespace app2
namespace/app2 created
```

2. Установил/запустил приложение в нэймспейсе app1

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install -n app1 helm-app .
NAME: helm-app
LAST DEPLOYED: Sun May 17 21:10:23 2026
NAMESPACE: app1
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

3. Запустил второй экземпляр в том же нэймспейсе

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install  -n app1 helm-app2 . --set appname=helm-app2 --set container.imageversion=latest
NAME: helm-app2
LAST DEPLOYED: Sun May 17 21:12:23 2026
NAMESPACE: app1
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

4. Проверил работу опубликованных приложений

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install  -n app1 helm-app2 . --set appname=helm-app2 --set container.imageversion=latest
NAME: helm-app2
LAST DEPLOYED: Sun May 17 21:12:23 2026
NAMESPACE: app1
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
```

5. Запустил приложение в нэймспейсе app2 и проверил работу приложения

```
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ helm install -n app2 helm-app .
NAME: helm-app
LAST DEPLOYED: Sun May 17 21:15:09 2026
NAMESPACE: app2
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl -n app2 get deploy
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
helm-app   1/1     1            1           26s
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl -n app2 get svc
NAME               TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)     AGE
helm-app-service   ClusterIP   10.152.183.186   <none>        10080/TCP   31s
alex@uxtu-note:~/Study/kuber7/kuber7/task1/my-helm$ kubectl -n app2 get pod
NAME                        READY   STATUS    RESTARTS   AGE
helm-app-755fbcf789-nkdjf   1/1     Running   0          40s
```
