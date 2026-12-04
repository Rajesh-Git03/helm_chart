git clone https://github.com/your-org/dummy-app.git
cd dummy-app
eval $(minikube docker-env)
docker build -t dummy-app:v1 .
helm install dummy-app ./helm/dummy-app
kubectl get pods
kubectl get svc
