# <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" width="48" align="center"> Minikube Cluster Lab

<p>
  <img src="https://img.shields.io/badge/platform-Ubuntu%20Desktop-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/kubernetes-practice-326CE5?logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/minikube-local%20cluster-2F6FCE" alt="Minikube">
</p>

> A small Kubernetes practice lab for learning namespaces, pods, labels, ReplicaSets, Deployments, and Services. 😎

---

## 🚀 Start here

Make sure Docker, `minikube`, and `kubectl` are ready, then launch the local cluster:

```bash
minikube start
kubectl get nodes
kubectl cluster-info
```

---

## 🗺️ How the files connect

```mermaid
flowchart LR
    P["nginx-pod.yaml"]
    D["nginx-deployment.yaml"]
    R["replicaset.yaml"]
    S["nginx-services.yaml"]

    P -->|"namespaces app1 & app2"| POD1["pod-app1 / nginx"]
    P -->|"namespaces app1 & app2"| POD2["pod-app2 / busybox"]

    D -->|"selector app=nginx"| DPODS["3 nginx Pods"]
    R -->|"selector app=nginx"| RPODS["3 nginx Pods"]

    S -->|"Deployment selector app=web-app"| SPODS["3 web-app nginx Pods"]
    S -->|"selector app=web-app"| CIP["ClusterIP<br/>web-clusterip"]
    S -->|"selector app=web-app"| NP["NodePort<br/>web-nodeport :30080"]
    NP -->|"traffic"| BROWSER["Browser"]
```

The Kubernetes labels are the connection point:

- **Services select Pods**, not Deployments. `web-clusterip` and `web-nodeport` find Pods whose label is `app: web-app`.
- **Deployments and ReplicaSets select Pod templates** with matching labels.
- Labels allow controllers and Services to find the right workload, even after Pods are replaced.

---

## 📦 YAML field guide

| File | Resource(s) | Role | Key details |
|---|---|---|---|
| [`nginx-pod.yaml`](nginx-pod.yaml) | `Namespace` ×2, `Pod` ×2 | 🧱 Direct, standalone examples | Creates `app1/pod-app1` with `nginx:alpine` and `app2/pod-app2` with `busybox`, which sleeps for 3600 seconds |
| [`nginx-deployment.yaml`](nginx-deployment.yaml) | `Deployment` | ♻️ Managed, self-healing workloads | Runs 3 replicas with `nginx:1.27` and label `app: nginx`; the Deployment manages a ReplicaSet |
| [`replicaset.yaml`](replicaset.yaml) | `ReplicaSet` | 🎯 Lower-level replica management | Keeps 3 `nginx:1.25` Pods with label `app: nginx` running |
| [`nginx-services.yaml`](nginx-services.yaml) | `Deployment`, `ClusterIP`, `NodePort` | 🌐 Application + network exposure | Runs 3 `nginx:latest` Pods labeled `app: web-app`; exposes port 80 internally and on NodePort `30080` |

> ⚠️ The files create independent workloads. Pods with `app: nginx` belong to the Deployment and ReplicaSet examples, while `app: web-app` identifies the workload used by both Services.

---

## 🎮 Commands

### Apply the lab

```bash
kubectl apply -f nginx-pod.yaml
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-services.yaml
kubectl apply -f replicaset.yaml
```

Apply all manifests in one go:

```bash
kubectl apply -f .
```

### Inspect resources

```bash
# Cluster-wide overview
kubectl get all --all-namespaces

# Direct Pod examples
kubectl get pods -n app1
kubectl get pods -n app2

# Controller examples
kubectl get deployments
kubectl get replicasets

# Resources selected by labels
kubectl get pods -l app=nginx
kubectl get pods -l app=web-app

# Service and endpoint details
kubectl get services
kubectl describe service web-clusterip
kubectl get endpoints web-clusterip web-nodeport
```

### Open the web app

```bash
minikube service web-nodeport
```

You can also open `http://localhost:30080` from a host with Minikube networking configured, or retrieve the URL with:

```bash
minikube service web-nodeport --url
```

---

## 🔄 Watch a Deployment recover

Try deleting a pod, then watch Kubernetes replace it:

```bash
kubectl get pods -l app=nginx -w
```

In another terminal:

```bash
kubectl delete pod -l app=nginx --wait=false
```

The Deployment will create a replacement pod to maintain the desired replica count.

---

## 🧹 Clean up

Delete the lab resources:

```bash
kubectl delete -f nginx-pod.yaml
kubectl delete -f nginx-deployment.yaml
kubectl delete -f nginx-services.yaml
kubectl delete -f replicaset.yaml
```

Stop or remove the local cluster when finished:

```bash
minikube stop
# minikube delete
```

---

<div align="center">

## <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/kubernetes/kubernetes-original.svg" width="32"> Happy Kuberneting! 🐳

</div>