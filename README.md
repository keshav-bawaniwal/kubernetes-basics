# Kubernetes Basics

My first steps with Kubernetes: a web page served by three copies of Nginx on a local cluster.

## Technologies

Kubernetes, kubectl, kind, Nginx.

## Run it

You need Docker, [kubectl](https://kubernetes.io/docs/tasks/tools/) and [kind](https://kind.sigs.k8s.io/docs/user/quick-start/).

```bash
git clone https://github.com/keshav-bawaniwal/kubernetes-basics.git
cd kubernetes-basics
kind create cluster --name basics
kubectl apply -f k8s/
kubectl rollout status deployment/web
kubectl port-forward service/web 8080:80     # open http://localhost:8080
```

## Things to try (in a second terminal)

```bash
kubectl get pods
kubectl delete pod <pod-name>             # a new one replaces it
kubectl scale deployment web --replicas=5
kubectl logs deployment/web
```

Clean up:

```bash
kind delete cluster --name basics
```

## Files

| File | Purpose |
|---|---|
| `k8s/configmap.yaml` | The web page |
| `k8s/deployment.yaml` | Runs and maintains three Pods |
| `k8s/service.yaml` | A stable address for the Pods |

## Problems you might see

- **`ImagePullBackOff`**: the image could not be downloaded. Check your internet.
- **Pod stays `Pending`**: run `kubectl describe pod <pod-name>` and read the events.

## Interview questions

**What is a Pod?**
The smallest thing Kubernetes runs: one or more containers together.

**What does a Deployment do?**
It keeps the wanted number of Pods running and handles updates.

**Why do you need a Service?**
Pods get new IP addresses when replaced. The Service address stays the same.

**What is a readiness probe?**
A check that decides whether a Pod should receive traffic.

## Ideas to improve

- Add an Ingress.
- Package it as a Helm chart.
