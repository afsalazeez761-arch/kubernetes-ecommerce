# ShopEase – Kubernetes E-Commerce Deployment

A sample e-commerce website deployed on a local Kubernetes cluster using Minikube.

## Project Overview

ShopEase demonstrates how to deploy a multi-tier application using Kubernetes resources.

## Architecture

- **Frontend:** Nginx serving a custom e-commerce website.
- **Backend:** Nginx-based backend simulation.
- **Database:** MySQL 8.4.
- **Orchestration:** Kubernetes with Minikube.
- **Networking:** ClusterIP Services and NGINX Ingress.
- **Configuration:** Kubernetes ConfigMap and Secret.

## Kubernetes Resources

| Component | Resource | Replicas |
|---|---|---:|
| Frontend | Deployment | 3 |
| Backend | Deployment | 2 |
| MySQL | Deployment | 1 |
| Frontend | ClusterIP Service | — |
| Backend | ClusterIP Service | — |
| MySQL | ClusterIP Service | — |
| Ingress | NGINX Ingress | — |

## Project Structure

```text
kubernetes-ecommerce/
├── backend/
│   └── backend.yaml
├── database/
│   └── mysql.yaml
├── frontend/
│   ├── frontend.yaml
│   └── index.html
├── ingress/
│   └── ingress.yaml
├── secrets/
│   └── db-secret.yaml
└── README.md
```

## Deployment

1. Start Minikube.
2. Deploy the database.
3. Apply the Kubernetes Secret.
4. Deploy the backend.
5. Create the frontend ConfigMap and deploy the frontend.
6. Configure the NGINX Ingress Controller.
7. Access the website using the configured hostname.

## Verification Commands

```bash
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get ingress
```

## Learning Outcomes

- Kubernetes Deployments and Services
- Multi-tier application architecture
- ConfigMaps and Secrets
- Pod scaling and service discovery
- NGINX Ingress routing
- Container orchestration using Minikube

## Project Status

Successfully deployed and tested in a local Minikube environment.

**Note:** The backend is currently simulated using NGINX. This is a learning project, not a production-ready e-commerce application.
