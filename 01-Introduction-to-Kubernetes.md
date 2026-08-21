# 1. What is Kubernetes?

# 2. Docker

---

|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---


# 1. What is Kubernetes?

Kubernetes (also called K8s) is an open-source platform for managing containerized workloads and services, offering declarative configuration and automation.

It solves the main challenges encountered when running microservices in distributed environments, such as:

- Containers failing or crashing.
- Scheduling containers on specific machines.
- Difficulty updating or rolling back containerized applications.
- Scaling containers up or down according to demand.

🚩 The Problem

- Developers create applications in containers (as Jamal did).
- They work well in test environments, but when they reach production, the operations team (Tricia) needs to handle hundreds of containers.
- Managing this manually is unfeasible → need for automation.

🎼 The Solution: Kubernetes

Kubernetes acts as an orchestra conductor:

- Defines how many containers of each type should run.
- Decides which servers (nodes) they should be executed on.
- Monitors container health and replaces failed ones.
- Automatically scales according to load.

# 2. Docker