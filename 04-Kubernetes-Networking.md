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