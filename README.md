# k8s-pr6: масштабування Nginx у Minikube

- Студент: Лавров Владислав, група З-41, номер у журналі 22
- Варіант: 22 mod 10 = 2, масштабування Nginx

## Що зроблено

1. Запущено кластер `minikube start`.
2. Створено Deployment `nginx-lavrov` з однією реплікою і Service типу NodePort.
3. Кількість реплік збільшено до 3 і показано список подів.
4. Кількість реплік зменшено до 1 і знову показано список подів.

## Команди

```
minikube start
kubectl apply -f k8s/nginx-deployment.yaml
kubectl apply -f k8s/nginx-service.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl scale deployment nginx-lavrov --replicas=3
kubectl rollout status deployment nginx-lavrov
kubectl get pods -o wide
kubectl scale deployment nginx-lavrov --replicas=1
kubectl get pods -o wide
minikube service nginx-lavrov --url
```
