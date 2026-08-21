# 1. Application in the cluster (logical objects)

## 1.1 Pod
## 1.2 Service
## 1.3 Ingress
## 1.4  Deployment
## 1.5 ConfigMap
## 1.6 Secret
## 1.7 Volumes
## 1.8 StatefulSets

# 2. Control Plane Components

## 2.1 API Server
## 2.2 etcd
## 2.3 Kube-scheduler
## 2.4 Controller Manager
## 2.5 Cloud Controller Manager

# 3. Worker Node Components

## 3.1 Kubelet
## 3.2 Kube-proxy
## 3.3 Container Runtime







---
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---









# Application in the cluster (logical objects)

## 2. Pod
- Basic unit of Kubernetes.
- Groups containers, storage, and network IP.
- Usually contains one main container, but can have sidecars (e.g., logs, proxy).
- Each pod has a private IP, but they are ephemeral → if they die, they get a new IP.

## 3. Service
- Creates a stable endpoint to access pods that constantly change IP.
- Service types:
    - ClusterIP → Default, accessible only within the cluster.
    - NodePort → Exposes the service via node IP + fixed port.
    - LoadBalancer → Creates an external load balancer (e.g., OCI Load Balancer).

## 4. Ingress
- Controls external traffic routing to multiple services.
- Allows mapping domains and routes (e.g., /placeorder → Service A, /cancelorder → Service B).
- Supports secure protocols (HTTPS) and multiple services under the same IP.

## 5. Deployment
- Kubernetes object for managing pod replicas.
- Allows:
   - Automatic pod creation and updates.
   - Horizontal scaling.
   - Rolling back to previous versions.
   - Rolling updates without downtime.

## 6. ConfigMap
- Stores configuration variables in key-value format.
- Avoids the need to rebuild images when a config changes.
- E.g.: Database URLs, environment variables.

## 7. Secret
- Similar to ConfigMap, but for sensitive data.
- E.g.: passwords, tokens, SSH keys.
- Stored in base64 format and used with cluster encryption.

## 8. Volumes
- Allow data persistence, since pods are ephemeral.
- Data stored in volumes survives pod restarts.
- Used, for example, in databases.

## 9. StatefulSets
- Used for stateful applications, like MySQL, PostgreSQL, Oracle DB.
- Guarantees:
  - Stable network identifiers.
  - Persistent storage.
  - Ordered scaling and updates.
- E.g.: in a MySQL cluster, only the primary pod receives writes, and secondary pods are synchronized.

--- 
# 🔑 Control Plane Components

The Control Plane contains the main cluster management services:

## 1. API Server

  - Entry point for all external requests (kubectl, REST API).
  - Authenticates and routes calls to other internal components.

## 2. etcd

  - Key-value database that stores the entire cluster state.
  - Stores configs, metrics, and metadata of pods, services, and deployments.

## 3. Kube-scheduler

  - Responsible for allocating pods to nodes.
  - Analyzes resource limits, availability, and requirements declared in the YAML manifest.

## 4. Controller Manager

- Runs various controllers that monitor cluster state:
  - Replication Controller
  - Endpoint Controller
  - Namespace Controller
  - Service Account Controller
  - DaemonSet Controller
  - Job Controller
- Corrects discrepancies between current state and desired state.

## 5. Cloud Controller Manager

- Introduced in Kubernetes 1.6 (still in alpha phase).
- Allows direct integration with cloud providers (like OCI, AWS, GCP).
- Runs provider-specific controllers.

--- 

# 🔑 Worker Node Components

Nodes execute pods and have three main services:

## 1. Kubelet
- Manages pods within the node.
- Ensures that containers defined in manifests are running and healthy.

## 2. Kube-proxy
- Acts as network proxy and internal load balancer.
- Ensures communication between pods and also between pods and services.

## 3. Container Runtime
- Responsible for executing containers.
- Kubernetes supports OCI-compatible runtimes: Docker, CRI-O, rkt.


