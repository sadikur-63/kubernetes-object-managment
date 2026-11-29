Kubernetes Object Management

A hands-on practice project for creating and managing Kubernetes objects (Pod and Service) using YAML files and kubectl, running on a local minikube cluster.

An nginx web server runs in a Pod and is exposed through a NodePort Service, then tested from inside the cluster and from the browser.

Browser / test pod ──▶ nginx-svc (Service, NodePort) ──(selector: app=nginx)──▶ nginx-pod (nginx:80)
📁 Project Structure
File	Description
nginx-pod.yaml	Pod running the nginx container, labeled app: nginx
nginx-svc.yaml	NodePort Service that routes traffic to pods with label app: nginx
nginx-all.yaml	Pod + Service in a single file (separated by ---)
🛠️ Prerequisites
Windows with WSL2 (Ubuntu)
Docker Desktop (WSL integration enabled)
minikube
kubectl

Check that everything is installed:

bash
docker --version
minikube version
kubectl version --client
🚀 Step-by-Step Guide
Step 1 — Start the cluster

Make sure Docker Desktop is running, then:

bash
minikube start --driver=docker
minikube status          # host, kubelet, apiserver should be "Running"
kubectl get nodes        # minikube node should be "Ready"
Step 2 — Clone this repository
bash
git clone https://github.com/sadikur-63/kubernetes-object-managment.git
cd kubernetes-object-managment
Step 3 — Create the Pod
bash
kubectl apply -f nginx-pod.yaml
kubectl get pods         # nginx-pod should be 1/1 Running
Step 4 — Create the Service
bash
kubectl apply -f nginx-svc.yaml
kubectl get services     # note the CLUSTER-IP and the NodePort (e.g. 80:32060/TCP)

💡 Shortcut: apply every YAML file in the folder at once:

bash
kubectl apply -f .

Or use the combined file: kubectl apply -f nginx-all.yaml

Step 5 — Test from inside the cluster

Start a temporary Alpine pod and open a shell in it:

bash
kubectl run -it alpine --image=alpine:3.20 -- sh

Inside the pod:

sh
apk update && apk add curl
curl nginx-svc           # by Service name (Kubernetes DNS)
curl <CLUSTER-IP>        # or by Service IP from `kubectl get svc`
exit

✅ You should see the "Welcome to nginx!" HTML page.

Step 6 — Test from your browser
bash
minikube service nginx-svc

This opens the nginx page using the NodePort.

Step 7 — Clean up
bash
kubectl delete pod alpine
kubectl delete -f .      # deletes everything created from this folder
minikube stop            # stop the cluster before shutting down your PC
⚡ Useful Commands
Command	Purpose
kubectl get all	List pods, services, deployments
kubectl describe pod nginx-pod	Detailed info + events (good for debugging)
kubectl logs nginx-pod	Container logs
kubectl delete -f <file>	Delete objects defined in a file
kubectl run nginx-pod --image=nginx --dry-run=client -o yaml > nginx-pod.yaml	Generate Pod YAML
kubectl expose pod nginx-pod --type=NodePort --port=80 --name=nginx-svc --dry-run=client -o yaml > nginx-svc.yaml	Generate Service YAML
create vs apply
kubectl create -f	kubectl apply -f
Only creates; errors if the object already exists	Creates or updates — safe to re-run after editing YAML
Imperative	Declarative (recommended)
🧯 Troubleshooting
Problem	Cause	Fix
connection refused on 127.0.0.1:xxxxx	Cluster is not running	minikube start
No such container: minikube	minikube container was deleted (e.g. docker rm $(docker ps -aq))	minikube delete && minikube start
curl: not found in Alpine	Alpine doesn't include curl	apk add curl (note: apk update alone does not install it)
YAML errors / red underlines	Wrong indentation or missing spaces	Use 2 spaces (no tabs), space after : and -
Unsupported value: "Nodeport"	Case-sensitive type	Use NodePort

⚠️ Don't run docker system prune -a or docker rm $(docker ps -aq) while using minikube — it deletes the cluster.

📚 What I Learned
Pod — the smallest unit in Kubernetes; runs one or more containers.
Service — gives pods a stable IP and DNS name; finds pods using labels and selectors.
ClusterIP vs NodePort — ClusterIP is internal only; NodePort also opens a port (30000–32767) on the node for outside access.
minikube vs kubectl — minikube creates and runs the local cluster; kubectl talks to any cluster.
Declarative management — describe the desired state in YAML, keep it in Git, and use kubectl apply.
👤 Author

Sadikur Rahman — @sadikur-63
