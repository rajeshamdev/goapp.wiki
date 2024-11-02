
1) Event driven architecrure. Event sources, event targets. S3, Lambda, SNS, SQS etc.

2) How to debug multilayer microservices

3) What are the REST APIs? What do you know about POST, PUT, PATCH?

4) Can we create 2ndary index before the table creation? Why indexes? pros/cons

5) Describe code coverage tools

6) Describe in details about API Gateway

7) Observability Tools

8) ECS/EKS, how do you pick one of them?

9) In AWS org, how do you achieve multiple accounts isolation ? Terraform namespace.

10) What do you know about test driven coding

11) code scanning tools

12) Describe in detail CI/CD pipeline and tools in each stage.

13) Dynamodb streams

14) DB engines in AWS RDS.


# Protecting AWS Root User:
1. Use MFA (multi-factor authentication)
2. Use IAM user instead of root user

# Best Practices working with Root user:
1. Strong Password
2. Don't share password or access keys with anyone.
3. Disable or delete access keys
4. Do not use root user for admin tasks

Different types of users in AWS:
1. Account owner (root user): the user who created AWS account has full access
2. AWS IAM Identity Center users: users managed in AWS IAM Identity center
3. Federated users: Users from external identity providers who are granted temporary access to AWS through federation.
4. IAM users: Individual users created within AWS IAM.

Users have either long term or temp credentials. Root and IAM users have longterm credentials.

# EC2 pricing options:
1. On-demand instances: pay for compute with no long-term commitments. Billing begins when the instance is running, stops when the instance is terminated state. The price per second for on-demand instance is fixed. Use cases: Deve/Test, Org need temporary instances for backup/recovery, data scientists need powerful compute for training ML etc.

1. Reserved Instances (RIs): significant discount. 3 payment options: 
      * all upfront
      * Partial upfront
      * No upfront

1. Spot Instances: Take advantage of unused EC2 capacity in the AWS cloud. 90% discount compared to on-demand prices.


# ECS, EKS key differences


1. An EC2 instance with the ECS Agent installed and configured is called a container instance. In Amazon EKS, it is called a worker node.

1. An ECS Container is called a task. In the Amazon EKS ecosystem, it is called a pod.

1. While Amazon ECS runs on AWS native technology, Amazon EKS runs on top of Kubernetes.


# K8

k8 is portable, extensible, open source platform for managing containerized workloads and services.
k8 provides a framework to run distributed systems resiliently. Some of the features are:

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


# K8 Architecture Overview

k8 consists of control plan and a cluster (set of worker machines, called nodes, that run containerized applications).

The control plan manages the worker nodes and the pods in the cluster. In a production environment, control plane runs on multiple machines and a cluster runs multiple nodes, providing fault-tolerance and HA (high availability).

## Control plane components

1. **kube-apiserver**: It exposes the k8 API. It is the front-end for the k8 control plane. It is designed to scale horizontally. You can run several instances of kube-apiserver and balance traffic between them.

1. **etcd**: Consistent and highly-available key value store for all cluster data.

1. **kube-scheduler**: it watches for newly created pods with no assigned node, and selects a node for them to run on.

1. **kube-controller-manager**: this component runs controller processes. There are many different types of controllers. Some examples of them are:
     * Node controller: Responsible for noticing and responding when nodes go down.
     * Job controller: Watches for Job objects that represent one-off tasks, then creates Pods to run those tasks to completion.
     * EndpointSlice controller: Populates EndpointSlice objects (to provide a link between Services and Pods).
     * ServiceAccount controller: Create default ServiceAccounts for new namespaces.

1. **cloud-controller-manager**: Implements cloud-specific control logic.


## Node Components

1. **kubelet**: An agent that runs on each node in the cluster. It makes sure that containers are running in a pod. It takes a set of PodSpecs and ensures containers described in those PodSets are running and healthy.

1. **kube-proxy**: network-proxy that runs on each node in your cluster.

1. **container runtime**: It is responsible for managing the execution and lifecycle of containers within k8 environment. Supports container runtimes such as contained, CRI-O and others.

1. Addons: Addons use Kubernetes resources ([DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset), [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), etc) to implement cluster features. Because these are providing cluster-level features, namespaced resources for addons belong within the kube-system namespace.

    * DNS
    * Web UI
    * container resource monitoring
    * cluster-level monitoring
    * Network plugins

[Installing Kubernetes](https://ubuntu.com/kubernetes/install)