## Быстрым языком о kubernetes

Видео: https://www.youtube.com/watch?v=TwyhnBDOHPw


### О репозитории

В директории /minikube хранятся все манифесты для локального запуска.

В директории /k8s хранятся все манифесты для запуска в удаленном k8s.

### Краткая шпаргалка по kubectl

`kubectl get nodes` - вывести список всех запущенных нод

`kubectl get pods` - вывести список всех запущенных подов


### Сборка и запуск локального приложения
Скачать Minikube: https://minikube.sigs.k8s.io/docs/start/

Для сборки образа и запуска деплоймента:
```
eval $(minikube docker-env)
docker build -t my-app:latest .
kubectl apply -f deployment.yaml
```

### Подключение к внешнему k8s
`export KUBECONFIG=kubeconfig.yaml`

либо

`kubectl --kubeconfig=kubeconfig.yaml <команда>`


### Helm
Установить helm: https://helm.sh/docs/intro/install/


### Настройка ingress controller
Инструкция: https://docs.selectel.ru/managed-kubernetes/networks/set-up-ingress/
