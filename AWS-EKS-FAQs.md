
**1. What is AWS EKS?**

Answer: AWS EKS (Elastic Kubernetes Service) is a managed service that simplifies running Kubernetes on AWS without needing to install and operate your own control plane or nodes. It automatically manages the availability and scalability of the Kubernetes control plane and provides built-in security features, such as IAM integration and security groups.

**2. How does EKS differ from self-managed Kubernetes?**

Answer: EKS provides a managed control plane, which means AWS handles the management of the Kubernetes API servers and etcd database. In a self-managed Kubernetes setup, you are responsible for deploying, maintaining, and scaling the control plane, including updates and backups. EKS simplifies these tasks, allowing teams to focus on deploying applications rather than managing infrastructure.

**3. What are the benefits of using EKS?**

Answer: Key benefits include:
* Simplified Management: AWS manages the control plane, reducing operational overhead.
* Scalability: EKS can scale up or down based on demand, handling large workloads effectively.
* Integration: Seamless integration with other AWS services like IAM, CloudWatch, and RDS.
* Security: AWS provides features such as IAM roles for service accounts and VPC isolation.



**4. Explain the architecture of EKS.**

Answer: EKS consists of:

* Control Plane: Managed by AWS, includes the Kubernetes API server and etcd database.
* Worker Nodes: EC2 instances that run your applications. You can configure these with auto-scaling groups.
* Networking: Uses a VPC to control network traffic, allowing for security groups and NACLs.


**5. How are the control plane and worker nodes managed in EKS?**
Answer: The control plane is fully managed by AWS, which handles tasks like patching and scaling. For worker nodes, you can use Amazon EC2 instances or managed node groups. You are responsible for managing the lifecycle of these nodes, but EKS provides options for auto-scaling and managed updates.

**6. What networking options are available for EKS?**

Answer: EKS supports:

* VPC: Deploy your EKS cluster within a VPC for secure networking.
* Ingress and Egress: Use services like Application Load Balancer (ALB) or Network Load Balancer (NLB) for ingress, and route outbound traffic through NAT gateways.
* CNI Plugin: The AWS VPC CNI plugin allows pods to have native VPC networking, enabling them to receive IP addresses directly from the VPC.


**7. How do you deploy applications on EKS?**

Answer: Deploying applications can be done using:

* kubectl: Use the Kubernetes command-line tool to apply YAML configurations.
* Helm: A package manager for Kubernetes that simplifies deployment with charts.
* AWS Console: Deploy through the EKS interface in the AWS Management Console.


**8. What is the process for scaling applications in EKS?**

Answer: Applications can be scaled using:

* Horizontal Pod Autoscaler: Automatically adjusts the number of pod replicas based on CPU/memory utilization.
* Cluster Autoscaler: Increases or decreases the number of EC2 instances in the EKS cluster based on resource demand.


**9. Can you explain how to use EKS with CI/CD pipelines?**

Answer: Integrating EKS with CI/CD can involve:
* AWS CodePipeline: Automate the build, test, and deployment process.
* GitHub Actions or Jenkins: Use these tools to create workflows that deploy to EKS.
* Container Registries: Store Docker images in Amazon ECR and pull them during the deployment phase.


**10. How do you secure an EKS cluster?**

Answer: Securing an EKS cluster involves:

* IAM Roles: Use IAM for managing permissions for users and applications.
* Network Policies: Implement Kubernetes network policies to control traffic flow.
* Pod Security Standards: Enforce security contexts to limit pod privileges.


**11. What is the role of IAM in EKS?**

Answer: IAM (Identity and Access Management) allows you to control access to EKS resources. You can create IAM roles for service accounts, granting permissions to specific pods. This helps in securing access to AWS resources based on the principle of least privilege.

**12. How can you implement network security in EKS?**

Answer: Implementing network security can involve:
* Security Groups: Control inbound and outbound traffic to your nodes.
* Network ACLs: Further define rules at the subnet level.
* Service Mesh: Use tools like Istio for more granular control over traffic between services.


**13. What tools can you use for monitoring EKS?**

Answer: Monitoring can be achieved through:
* Amazon CloudWatch: Collect logs and metrics for EKS.
* Prometheus & Grafana: Open-source tools for real-time monitoring and alerting.
* AWS X-Ray: Trace requests and analyze performance.


**14. How would you troubleshoot a failing pod in EKS?**

Answer: Troubleshooting involves:

* kubectl logs: Check pod logs for error messages.
* kubectl describe pod: Get detailed information about the pod's status and events.
* Event Logs: Use kubectl get events to view recent events related to the pod.


**15. What are some common issues faced in EKS?**


Answer: Common issues can include:

* Cluster connectivity problems: Misconfigured VPC settings or security groups.
* Resource limits: Pods failing to start due to insufficient resources.
* Version incompatibility: Issues arising from mismatched versions of Kubernetes components.


**16. How do you perform upgrades in EKS?**

Answer: Upgrading involves:

* Control Plane: Use the EKS console or AWS CLI to upgrade the control plane version.
* Worker Nodes: Update node groups manually or use managed node groups to automate the process.

**17. What are EKS add-ons, and when would you use them?**

Answer: EKS add-ons are pre-packaged Kubernetes components that simplify deployment. Common add-ons include:

* CoreDNS: For service discovery.
* kube-proxy: Manages network routing.
* Cluster Autoscaler: Automatically adjusts the number of nodes in your cluster based on demand.


**18. Can you explain the use of custom resource definitions (CRDs) in EKS?**

Answer: CRDs allow you to extend Kubernetes capabilities by defining new resource types. For instance, you might create a CRD for a custom application configuration that isn’t covered by built-in Kubernetes resources. This enables greater flexibility in how you manage applications.

**19. What are some best practices for running production workloads on EKS?**

Answer: Best practices include:

* Resource Requests and Limits: Define resource requirements for pods to ensure stability.
* Regular Backups: Implement a backup strategy for your data and configurations.
* Monitoring and Alerts: Set up monitoring and alerting for quick issue identification.

**20. How do you manage secrets in EKS?**

Answer: Secrets can be managed using:

* Kubernetes Secrets: Store sensitive information directly within the cluster.
* AWS Secrets Manager: Store and retrieve secrets securely, integrating with IAM for access control.

**21. Describe a challenging situation you faced while working with EKS and how you resolved it.**

Answer: Share a specific experience where you encountered a problem (e.g., a failing deployment due to resource limits) and explain how you identified the issue (checking logs, using metrics) and the steps taken to resolve it (increasing resources, modifying configurations).

**22. How would you handle multi-tenancy in an EKS cluster?**

Answer: Handling multi-tenancy can involve:

* Namespaces: Use Kubernetes namespaces to isolate different teams or applications.
* Resource Quotas: Set limits on resource usage for each namespace.
* Network Policies: Control communication between services in different namespaces.



