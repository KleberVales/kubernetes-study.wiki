# 1. Cluster Architecture

## 1.1 Control Plane
## 1.2 Data Plane (Worker Nodes)

## 1.3 Deployment


---
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---





# 🏗️ 1. Cluster Architecture

Kubernetes architecture consists of two main planes that work together to ensure cluster operation and scalability.

## 🔹 Control Plane

The Control Plane is the cluster management layer.
While the Data Plane (Worker Nodes) runs applications, the Control Plane makes decisions and coordinates everything.

- kube-apiserver
- etcd
- kube-scheduler
- kube-controller-manager

## 🔹 Data Plane (Worker Nodes)

The Data Plane is the part of the cluster responsible for running applications.
Worker nodes are virtual machines (VMs) or physical machines, managed in node pools in OKE.

Each worker node:

- Runs Pods → basic execution units in Kubernetes.
- Containers run inside Pods.
- Containers are created from images stored in registries (e.g., Oracle Container Registry – OCIR, Docker Hub, GitHub Container Registry).

Additionally, each node contains essential components:

- Kubelet → ensures that pods defined in the manifest are running.
- Kube-proxy → handles networking and traffic balancing between pods and services.
- Container Runtime (e.g., Docker, containerd) → executes containers.

# 🧭 Deployment

- A cluster can contain one master node (Control Plane) and several worker nodes (Data Plane)
- Can be deployed on-premises or on cloud providers, like Oracle Cloud Infrastructure (OCI)

