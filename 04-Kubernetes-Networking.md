# Services

In Kubernetes, Services are a fundamental networking concept that allow applications running in pods to communicate with each other or with the outside world in a stable and reliable way. Since pods are ephemeral (they can be created, destroyed, or moved across nodes), their IP addresses are not permanent. Services solve this problem by providing a consistent way to access pods.

### What is a Service?

A Service in Kubernetes is an abstraction that defines a logical set of pods and a policy by which to access them. It provides:

- Stable DNS name and IP address (even if pods change).
- Load balancing across multiple pods.
- Service discovery so other components can find it easily.

### Types of Services

Kubernetes supports several types of Services depending on how you want to expose your application:


| Service Type | 	Description |	Example Use Case |
|--------------|--------------------|--------------------|
| ClusterIP (default)	| Exposes the Service on an internal IP in the cluster. Only accessible within the cluster. |	Backend microservices communicating internally.| 
|NodePort |	Exposes the Service on a static port on each node’s IP. Accessible from outside the cluster using :.|	Simple external access without a load balancer.|
|LoadBalancer|	Provisions an external load balancer (from cloud provider) and routes traffic to pods.|	Public-facing applications (e.g., web apps).|
|ExternalName|	Maps a Service to an external DNS name. No proxying, just DNS resolution.|	Accessing external services like a database hosted outside Kubernetes.|

### How Services Work

- Label Selector: Services use labels to identify which pods they should route traffic to.

   - Example: app: frontend

- Endpoints: Kubernetes automatically creates an Endpoints object listing the IPs of pods that match the Service’s selector.

- Kube-proxy: Runs on each node and maintains network rules to forward traffic to the correct pod.

   - Supports different modes: iptables, IPVS, or userspace.

### Example YAML

Here’s a simple Service definition:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80       # Service port
      targetPort: 8080 # Pod port
  type: ClusterIP
```

This Service routes traffic sent to my-service:80 to any pod with the label app: my-app on port 8080.

### Why Services Matter

They decouple clients from pods, ensuring communication continues even if pods are rescheduled.

They enable scalability by distributing traffic across replicas.

They provide flexibility in exposing applications internally or externally.

# Ingress

In Kubernetes, Ingress is a powerful resource that manages external access to services within a cluster, typically over HTTP and HTTPS. While Services expose pods internally or externally, Ingress provides fine-grained control over routing, load balancing, SSL termination, and domain-based access.

### What is Ingress?

- An API object that defines rules for routing external traffic to internal services.
- Works at the application layer (L7), unlike Services which operate at the transport layer (L4).
- Requires an Ingress Controller (like NGINX, HAProxy, Traefik, or cloud provider-specific controllers) to implement the rules.

### Key Features of Ingress

- Path-based routing: Direct traffic based on URL paths (/api, /app).
- Host-based routing: Route requests based on domain names (example.com, shop.example.com).
- TLS/SSL termination: Secure traffic with HTTPS certificates.
- Load balancing: Distribute traffic across multiple backend pods.
- Centralized entry point: Acts as a single gateway for multiple services.

### How Ingress Works

- Client request → comes from outside the cluster.
- Ingress Controller → intercepts the request and applies routing rules.
- Ingress resource → defines which Service should handle the request.
- Service → Pod → traffic is forwarded to the correct pod(s).

### Example YAML

Here’s a simple Ingress definition:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

This configuration routes:

- Requests to myapp.example.com/api → api-service
- Requests to myapp.example.com/web → web-service

### Why Ingress Matters

Provides flexibility in routing external traffic.

Reduces the need for multiple LoadBalancer Services.

Enables secure, scalable, and centralized traffic management.

Essential for microservices architectures where many services need external access.

# Ingress Controller (Nginx, Traefik)

An Ingress Controller is the actual implementation that enforces the rules defined in an Ingress resource. Without an Ingress Controller, an Ingress object is just a configuration—it won’t route traffic. Two of the most popular controllers are NGINX Ingress Controller and Traefik.

### What is an Ingress Controller?

A Kubernetes component that watches Ingress resources and configures a reverse proxy/load balancer accordingly.

Runs inside the cluster as a pod (Deployment/DaemonSet).

Provides HTTP/HTTPS routing, SSL termination, and load balancing.

Different controllers may offer unique features, performance optimizations, or integrations.

### NGINX Ingress Controller

- Most widely used and backed by the Kubernetes community.
- Based on the NGINX reverse proxy.
- Features:
    - Path-based and host-based routing.
    - TLS/SSL termination.
    - Rewrite rules and redirects.
    - Rate limiting, authentication, and custom annotations.
- Pros:
    - Mature, stable, widely supported.
    - Rich ecosystem of annotations for fine-grained control.
- Cons:
    - Configuration can get complex.
    - Annotation-heavy (less declarative compared to newer controllers).

### Traefik Ingress Controller

- A modern, cloud-native reverse proxy and load balancer.
- Designed for simplicity and dynamic configuration.
- Features:
    - Automatic service discovery.
    - Native support for Let’s Encrypt (auto TLS certificates).
    - Built-in observability (metrics, dashboards).
    - Supports multiple backends (Kubernetes, Docker, Consul, etc.).
- Pros:
    - Easy to configure, declarative CRDs (Custom Resource Definitions).
    - Strong focus on developer experience.
    - Great for microservices and dynamic environments.
- Cons:
    - Slightly less mature than NGINX in enterprise adoption.
    - Some advanced features may differ from NGINX.

### Comparison Table
| Feature        | NGINX Ingress Controller        | Traefik Ingress Controller        |
|----------------|----------------------------------|-----------------------------------|
| Popularity     | Very high, widely used           | Growing, modern choice            |
| TLS/SSL        | Supported (manual setup)         | Native Let’s Encrypt support      |
| Config style   | Annotations-heavy                | Declarative CRDs                  |
| Observability  | Requires extra setup             | Built-in dashboard & metrics      |
| Ecosystem      | Large, mature                    | Smaller but rapidly evolving      |
| Best for       | Enterprises, stable apps         | Cloud-native, microservices       |

### Example: Deploying NGINX Ingress Controller
```Yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /foo
        pathType: Prefix
        backend:
          service:
            name: foo-service
            port:
              number: 80
```

# DNS in Kubernetes

In Kubernetes, DNS is the backbone of service discovery—every Service and Pod gets a DNS record so workloads can communicate using stable names instead of changing IPs. This makes it easy to connect microservices reliably inside the cluster.

### What is DNS in Kubernetes?

- DNS (Domain Name System) in Kubernetes provides name resolution for Services and Pods.
- Instead of using ephemeral IP addresses, workloads can connect using predictable hostnames.
- Kubernetes automatically creates DNS records when you define Services or Pods.

### How DNS Works in Kubernetes

- CoreDNS (default DNS server in modern Kubernetes) runs inside the cluster.
- When a Service or Pod is created, Kubernetes publishes DNS information to CoreDNS.
- Kubelet configures each Pod’s DNS settings so containers can resolve names.
- Pods can query DNS names like my-service.my-namespace.svc.cluster.local.

### DNS Naming Conventions

- Service DNS format:
```code
<service-name>.<namespace>.svc.cluster.local
```
Example: api-service.prod.svc.cluster.local

- Pod DNS format (less common, usually for debugging):
```code
<pod-ip>.<namespace>.pod.cluster.local
```

- Search paths: By default, a Pod’s DNS search list includes:

    - Its own namespace
    - The cluster’s default domain (cluster.local)

### Example

Suppose you have a Service named backend in the namespace production:

- DNS name: backend.production.svc.cluster.local
- Any Pod in the cluster can connect to it using this hostname, regardless of IP changes.

### Why DNS Matters in Kubernetes

- Service discovery: Applications can find each other without hardcoding IPs.
- Scalability: DNS automatically updates when pods scale up/down.
- Namespace isolation: DNS queries respect namespaces, preventing accidental cross-namespace access.
- Flexibility: Supports both internal communication and external name mapping (via ExternalName Services).






