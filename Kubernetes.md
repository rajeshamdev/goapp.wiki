
Kubernetes (aka K8s) is an open-source platform for automating containerized applications' deployment, scaling, and management.

Containers are lightweight, portable, and contain everything an application needs to run, but managing containers at scale across many machines can be complex - Kubernetes simplifies the process by orchestrating (coordinating) containers, ensuring they are running, properly scaled, and maintained across a cluster.

1. **Service discovery and load balancing**: k8 can expose container using DNS name or using their own IP address. If traffic to a container is high, k8 is able to load balance and distribute network traffic so the deployment is stable.

1. **Storage orchestration**: it can allow to mount a storage system of your choice, such as local storage, public cloud providers and more.

1. **Automated rollouts and rollbacks**: you can describe the desired state for your deployed containers using k8, and it can change the actual state to the desired state at a controlled rate. Example: you can automate k8 to create new containers, remove existing containers and adopt all their resources to new containers.

1. **Automatic bin packing**: You provide k8 with cluster of nodes to run containerized tasks. You tell how much CPU and memory each container needs. K8 can fit containers onto your nodes to make the best use of your resources.

1. **Self-healing**: restarts failed containers, replaces containers, kills containers not responding to health checks, and does not advertise them to clients until they are ready to serve.

1. **Secret and config management**: lets you store and manage sensitive info, such as passwords, OAuth tokens, and SSH keys.

1. **Batch execution**: can manage batch and CI workloads, replacing containers that fail, if desired.

1. **Horizontal scaling**: scale your application up and down with a simple command, with a UI, or automatically based on CPU.

1. **IPv4/IPv6 dual stack**: allocation of ipv4 and ipv6 addresses to pods and services.

1. **Designed for Extensibility**: add features to your k8 cluster without changing upstream source code.

[overview of k8](https://kubernetes.io/docs/concepts/overview/)

[kubectl](https://kubernetes.io/docs/reference/kubectl/)


**Key Kubernetes Concepts**

* **Pod**: The basic unit of deployment in Kubernetes. A Pod is a group of one or more containers that share the same network namespace (IP address and port space) and storage resources. Pods are ephemeral and are typically created and managed by higher-level objects (e.g., ReplicaSets, Deployments).

* **Node**: A machine (physical or virtual) in the Kubernetes cluster that runs containers. It can be a worker node (which runs applications) or a master node (which manages the cluster).

* **Cluster**: A set of nodes that run Kubernetes and manage the application workloads across those nodes. A Kubernetes cluster has a control plane (manages cluster state) and worker nodes (where application containers run).

* **Deployment**: A higher-level controller that manages the lifecycle of pods and ensures a desired state for applications (e.g., number of replicas, container image version, etc.). It automatically manages the creation and rolling updates of ReplicaSets and Pods. With Deployments, you can roll back to previous versions, pause or resume updates, and more. It supports rolling updates, where new versions of your application can be deployed gradually to ensure zero downtime.

Service: An abstraction that defines a logical set of pods and provides a stable endpoint (IP address or DNS name) to access them, often used for load balancing.

ReplicaSet: Ensures a specified number of identical pods are running. If a pod fails, a ReplicaSet automatically replaces it to maintain the desired number of replicas.

Namespace: A way to divide cluster resources into separate environments (like dev, staging, prod) for better organization and isolation.

Ingress: Manages external HTTP(S) access to the services in a cluster, typically used for load balancing and routing traffic based on URL paths or hostnames.

3. Benefits of Kubernetes
Scalability: Kubernetes can automatically scale applications up or down based on resource usage or load.
Self-Healing: If a container or pod fails, Kubernetes will automatically restart or reschedule it to another node to maintain desired application availability.
Declarative Configuration: You declare the desired state for your application, and Kubernetes automatically manages the deployment, scaling, and configuration to maintain that state.
Portability: Kubernetes runs on various environments, including on-premises data centers, public clouds (AWS, GCP, Azure), and hybrid environments. It abstracts away the underlying infrastructure.
Rolling Updates & Rollbacks: Kubernetes can handle application updates in a way that doesn’t cause downtime by gradually replacing containers. If something goes wrong, it can roll back to the previous version.
4. Kubernetes Components
The Kubernetes architecture consists of several key components:

Control Plane:

API Server: The interface to interact with the cluster. It validates and processes requests (e.g., from kubectl or other tools).
Controller Manager: Ensures that the cluster’s desired state matches the actual state. Controllers like ReplicaSet and Deployment controllers run here.
Scheduler: Decides which nodes should run newly created pods based on resource availability and constraints.
etcd: A distributed key-value store that holds all cluster data and state, such as the configuration of pods, deployments, and services.
Worker Nodes:

Kubelet: An agent running on each node that ensures containers are running in pods as expected.
Kube Proxy: Maintains network rules for pods, enabling communication within the cluster and with external resources.
Container Runtime: The software responsible for running containers (e.g., Docker, containerd).
5. Use Cases for Kubernetes
Microservices: Kubernetes is ideal for managing microservices-based architectures, where each service runs in a container.
CI/CD Pipelines: Kubernetes automates the deployment and scaling of applications, making it easier to build continuous integration and delivery pipelines.
Cloud-Native Applications: Kubernetes supports cloud-native applications that are designed to run in containers across distributed infrastructure.
6. Kubernetes Ecosystem
Kubernetes has a rich ecosystem with many supporting tools and services, including:

Helm: A package manager for Kubernetes that helps you define, install, and upgrade Kubernetes applications.
Kubectl: The command-line interface to interact with Kubernetes clusters.
Prometheus: A monitoring tool commonly used with Kubernetes to collect metrics and monitor cluster health.
Istio: A service mesh that manages microservices' traffic, security, and monitoring.