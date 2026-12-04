# Task 3 - MySQL Replication, RBAC, NetworkPolicy & Helm

## Overview

This task extends the Kubernetes stack from Task 2 by introducing MySQL read/write separation, user authentication, access control, network security, and Helm deployment.

## Environment

- Ubuntu VM
- Minikube with 3 Nodes
- Docker Driver
- Calico CNI
- NGINX Ingress Controller
- Helm 3
- Namespace: `webapp-stack`

## 1. Docker Images

The application and MySQL images are built using the new `task3` tag:

- `webapp-api:task3`
- `webapp-mysql:task3`

## 2. Authentication

Created a Kubernetes user named `dev-user` using a Certificate Signing Request (CSR) and configured a dedicated kubeconfig context.

- User: `dev-user`
- Group: `webapp-devs`
- Context: `dev-user@k8s-lab`

![Authentication](screenshots/authentication.png)

## 3. Role-Based Access Control (RBAC)

Configured the following resources to manage user permissions:

- Role: `webapp-developer`
- RoleBinding: `webapp-developer-binding`
- ClusterRole: `pv-manager`
- ClusterRoleBinding: `pv-manager-binding`

The user has permissions to manage application resources inside the `webapp-stack` namespace and persistent volumes, without access to cluster nodes.

![RBAC Verification](screenshots/rbac.png)

## 4. Helm Deployment

Packaged the Kubernetes resources into a Helm chart named `webapp-stack` with the following configuration:

| Deployment | Replicas |
|---|---:|
| webapp-api | 2 |
| mysql-write | 1 |
| mysql-read | 2 |

- Helm release: `webapp`
- Namespace: `webapp-stack`

![Helm Deployment](screenshots/helm-deployment.png)

## 5. Persistent Storage

Configured persistent storage for the MySQL deployments using:

- PersistentVolume: `mysql-pv`
- PersistentVolumeClaim: `mysql-pvc`
- Storage capacity: 2Gi
- Access mode: ReadWriteOnce
- Storage node: `minikube-m02`

Each MySQL instance uses a separate directory within the shared volume.

![Persistent Storage](screenshots/storage.png)

## 6. MySQL Replication

The architecture uses one MySQL source and two read replicas.

- Write Service: `mysql-write`
- Read Service: `mysql-read`
- GTID-based replication
- Separate data directories for each instance

## 7. NetworkPolicy

The `mysql-allow-app` NetworkPolicy is configured to restrict MySQL traffic on port 3306 to application pods and MySQL pods for replication.

## 8. Helm Installation

```bash
helm lint ./webapp-stack

helm install webapp ./webapp-stack -n webapp-stack
```

## Conclusion

This task demonstrates Kubernetes authentication, RBAC, persistent storage, MySQL replication architecture, NetworkPolicy, and application packaging using Helm.

The included screenshots document authentication, authorization, deployment, and persistent storage. Replication and network connectivity verification screenshots are not included.