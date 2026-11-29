# Kubernetes Object Management

Run an **nginx Pod** and expose it with a **NodePort Service** on minikube.

```
Client ──▶ nginx-svc (Service) ──▶ nginx-pod (nginx:80)
```

## Files

| File | Description |
|---|---|
| `nginx-pod.yaml` | nginx Pod (label `app: nginx`) |
| `nginx-svc.yaml` | NodePort Service for the Pod |
| `nginx-all.yaml` | Pod + Service in one file |

## Requirements

WSL2 (Ubuntu), Docker Desktop, minikube, kubectl

## Steps

**1. Start the cluster**
```bash
minikube start
```

**2. Create the Pod and Service**
```bash
kubectl apply -f .
kubectl get pods,svc
```

**3. Test inside the cluster**
```bash
kubectl run -it alpine --image=alpine:3.20 -- sh
apk add curl
curl nginx-svc
exit
```

**4. Test in the browser**
```bash
minikube service nginx-svc
```

**5. Clean up**
```bash
kubectl delete pod alpine
kubectl delete -f .
minikube stop
```

## Common Errors

| Error | Fix |
|---|---|
| `connection refused` | `minikube start` |
| `No such container: minikube` | `minikube delete && minikube start` |
| `curl: not found` | `apk add curl` |

## Author

**Sadikur Rahman** — [@sadikur-63](https://github.com/sadikur-63)
