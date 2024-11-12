
# Overview

Kubernetes (aka K8s) is an open-source platform for automating containerized applications' deployment, scaling, and management. Containers are lightweight, portable, and contain everything an application needs to run, but managing containers at scale across many machines can be complex - Kubernetes simplifies the process by orchestrating (coordinating) containers, ensuring they are running, properly scaled, and maintained across a cluster.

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

* **Cluster**: A Kubernetes cluster has a control plane (manages cluster state) and worker nodes (where application containers run).

* **Deployment**: A higher-level controller that manages the lifecycle of pods and ensures a desired state for applications (e.g., number of replicas, container image version, etc.). It automatically manages the creation and rolling updates of ReplicaSets and Pods. With Deployments, you can roll back to previous versions, pause or resume updates, and more. It supports rolling updates, where new versions of your application can be deployed gradually to ensure zero downtime.

* **Service**: An abstraction that defines a logical set of pods and provides a stable endpoint (IP address or DNS name) to access them, often used for load balancing.

* **ReplicaSet**: Ensures a specified number of identical pods are running. If a pod fails, a ReplicaSet automatically replaces it to maintain the desired number of replicas.

* **Namespace**: A way to divide cluster resources into separate environments (like dev, staging, prod) for better organization and isolation.

* **Ingress**: Manages external HTTP(S) access to the services in a cluster, typically used for load balancing and routing traffic based on URL paths or hostnames.



**Architecture Overview**

A Kubernetes cluster has a control plane (manages cluster state) and worker nodes (where application containers run).

The control plan manages the worker nodes and the pods in the cluster. In a production environment, control plane runs on multiple machines, providing fault tolerance and HA (high availability).

**Control plane components**

1. **kube-apiserver**: It exposes the k8 API. It is the front-end for the k8 control plane. It is designed to scale horizontally. You can run several instances of kube-apiserver and balance traffic between them.

1. **etcd**: Consistent and highly-available key value store for all cluster data.

1. **kube-scheduler**: it watches for newly created pods with no assigned node, and selects a node for them to run on.

1. **kube-controller-manager**: this component runs controller processes. There are many different types of controllers. Some examples of them are:
     * Node controller: Responsible for noticing and responding when nodes go down.
     * Job controller: Watches for Job objects that represent one-off tasks, then creates Pods to run those tasks to completion.
     * EndpointSlice controller: Populates EndpointSlice objects (to provide a link between Services and Pods).
     * ServiceAccount controller: Create default ServiceAccounts for new namespaces.

1. **cloud-controller-manager**: Implements cloud-specific control logic.


**Worker Node Components**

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


**Kubernetes Ecosystem**

Kubernetes has a rich ecosystem with many supporting tools and services, including:

* **Helm**: A package manager for Kubernetes that helps you define, install, and upgrade Kubernetes applications.

* **kubectl**: The command-line interface to interact with Kubernetes clusters.

* **Prometheus**: A monitoring tool commonly used with Kubernetes to collect metrics and monitor cluster health.

* **Istio**: A service mesh that manages microservices' traffic, security, and monitoring.


# eks and kubectl practice

**Update cluster name in local config where kubectl is being executed:**

    aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>
    aws eks list-clusters
    aws eks describe-cluster --name <cluster-name>
    aws eks describe-cluster --name k8cluster --query 'cluster.status'

**Create node group (worker nodes):**

    aws eks create-nodegroup --cluster-name k8cluster \
    --nodegroup-name k8nodes \
    --node-role arn:aws:I am::<ACCOUNT_ID>:role/eksClusterRole \
    --subnets subnet-033a854d318ae79af subnet-0eae129b47376bd06 \
    --scaling-config minSize=1,maxSize=2,desiredSize=1  \
    --instance-types t2.medium \
    --region us-east-2

    aws eks describe-nodegroup --cluster-name k8cluster --nodegroup-name k8nodes (--query 'nodegroup.status')

    I ran into issue like this: Ec2SubnetInvalidConfiguration
    One or more Amazon EC2 Subnets of [subnet-033a854d318ae79af, subnet-0eae129b47376bd06] for node group k8nodes does not
    automatically assign public IP addresses to instances launched into it. If you want your instances to be assigned a
    public IP address, then you need to enable auto-assign public IP address for the subnet. See IP addressing in VPC
    guide: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-ip-addressing.html#subnet-public-ip


    if it fails, update subnet settings. Delete the failed cluster and create it again:
    aws eks delete-nodegroup --cluster-name k8cluster --nodegroup-name k8nodes
    

**List Add-ons:**

    aws eks list-addons --cluster-name k8cluster
    eksctl utils describe-addon-versions --kubernetes-version 1.30 | grep AddonName
    aws eks describe-addon-versions --addon-name eks-pod-identity-agent --query "addons[].owner"

**Describe add-ons:**

    aws eks describe-addon-configuration --addon-name coredns --addon-version v1.11.3-eksbuild.1 --output json | jq .

**kubectl config get-contexts**:

    kubectl config get-contexts
    kubectl config delete-context arn:aws:eks:us-east-2:<AWS_CCOUNT>:cluster/k8test
    kubectl config -h
    kubectl get node --context arn:aws:eks:us-east-2:<AWS_CCOUNT>:cluster/k8man
    kubectl describe node --context arn:aws:eks:us-east-2:<AWS_ACCOUNT>:cluster/k8man

**Deployment**:

    Update:
      kubectl apply -f goapp-deply.yaml
      kubectl set image deployment/<name> nginx=nginx:1.9.1

    Get:
    kubectl get deployments

    Status:
    kubectl rollout status deployment/<name>
    kubectl rollout history deployment/<name>

    Rollback:
    kubectl rollout undo deployment/<name>

    kubectl get pods
    kubectl get node
    kubectl get rs
    kubectl get deployments
    kubectl get svc
    kubectl get ing
    kubectl get svc,nodes,pods,deployments,rs
    kubectl get all
    kubectl describe pod <podname>
    kubectl logs goapp-deployment-54496cdb6f-c578f -n goapp
    kubectl delete deployment <name>

    Debugging tips:
    kubectl get pods -n kube-system
    kubectl logs -n kube-system aws-node-r85jd -c aws-node
    kubectl get pods -n kube-system
    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
    kubectl describe node

**Create namespace:** Wait until the cluster is completely created.

    kubectl create namespace goapp
    kubectl get namespaces
    NAME               STATUS   AGE
    amazon-guardduty   Active   2m46s
    default            Active   12m
    goapp              Active   66s
    kube-node-lease    Active   12m
    kube-public        Active   12m
    kube-system        Active   12m


[Amazon EKS Best Practices Guide for Networking](https://aws.github.io/aws-eks-best-practices/networking/index/)

[Troubleshooting Tips](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/docs/troubleshooting.md)

    
    
**Rollout practice**:

    kubectl delete deployment myapp-deployment
    kubectl create -f deployment.yaml --record
    kubectl rollout status deployment/myapp-deployment 
    kubectl rollout history deployment/myapp-deployment

    Edit the deployment and set the image:

    kubectl edit deployment myapp-deployment --record
    kubectl rollout status deployment/myapp-deployment 
    kubectl rollout history deployment/myapp-deployment
    kubectl describe deployment/myapp-deployment

    Set the image on the command line:

    kubectl set image deployment myapp-deployment nginx-container=nginx:1.27.2-perl --record
    kubectl rollout status deployment/myapp-deployment 
    kubectl rollout history deployment/myapp-deployment
    kubectl get pods
    kubectl describe pods

    Undo the deployment: 

    kubectl rollout undo deployment/myapp-deployment
    kubectl rollout status deployment/myapp-deployment 
    kubectl rollout history deployment/myapp-deployment
    kubectl describe pods
    kubectl rollout history deployment/myapp-deployment
    kubectl edit deployment myapp-deployment --record
    kubectl get pods
    kubectl rollout status deployment/myapp-deployment 
    kubectl get pods
    kubectl describe pod myapp-deployment-5748b76c76-7khz6
    kubectl get deployment/myapp-deployment
    kubectl get pods
    kubectl rollout history deployment/myapp-deployment
    kubectl rollout undo deployment/myapp-deployment
    kubectl rollout status deployment/myapp-deployment 
    kubectl rollout history deployment/myapp-deployment
    kubectl get pods
    kubectl describe deployment/myapp-deployment

Edit grafana datasource:

    kubectl get configmap -n prometheus | grep grafana
    kubectl get configmap stable-kube-prometheus-sta-grafana-datasource -n prometheus -o yaml
    kubectl edit configmap stable-kube-prometheus-sta-grafana-datasource -n prometheus
    kubectl rollout restart deployment stable-grafana -n prometheus


