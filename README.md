# minikube cluster 😎

Small Kubernetes practice lab running on Ubuntu Desktop.

## Start the cluster

```bash
minikube start
kubectl get nodes
```

## What each YAML file does

| YAML file | Kubernetes resources | What happens |
|---|---|---|
| `nginx-pod.yaml` | 2 namespaces and 2 pods | Creates `app1/pod-app1` with nginx and `app2/pod-app2` with busybox, sleeping for 3600 seconds |
| `nginx-deployment.yaml` | 1 deployment | Runs 3 nginx pods with the `nginx:1.27` image |
| `nginx-services.yaml` | 1 deployment and 2 services | Runs 3 nginx pods and exposes them through a ClusterIP service and a NodePort service on port `30080` |
| `replicaset.yaml` | 1 ReplicaSet | Keeps 3 nginx pods running with the `nginx:1.25` image |

## Try it

```bash
# Create resources
kubectl apply -f nginx-pod.yaml
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-services.yaml
kubectl apply -f replicaset.yaml

# See what's running
kubectl get all --all-namespaces
kubectl get pods -n app1
kubectl get pods -n app2
kubectl get pods -l app=nginx

# Open the service in your browser
minikube service web-nodeport
```

## Clean up

```bash
kubectl delete -f nginx-pod.yaml
kubectl delete -f nginx-deployment.yaml
kubectl delete -f nginx-services.yaml
kubectl delete -f replicaset.yaml
```

```text
  minikube
 (  . .  )
  \_____/
   \  /
    \/
    YEAH! 😎
```