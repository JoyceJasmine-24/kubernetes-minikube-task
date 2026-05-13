# Kubernetes Minikube Task

## Objective
Setup Minikube and explore Kubernetes namespaces.

## Tech Stack
- AWS EC2 Ubuntu 24.04
- Docker
- Kubectl
- Minikube

## Steps Performed

1. Installed Docker
2. Installed Kubectl
3. Installed Minikube
4. Started Minikube cluster
5. Created namespaces:
   - dev
   - test
   - prod
6. Switched namespace to dev
7. Created nginx deployment in dev namespace

## Verification Commands

```bash
kubectl get nodes
kubectl get namespaces
kubectl get all -n dev
```

## Output
All screenshots are available inside screenshots folder.
