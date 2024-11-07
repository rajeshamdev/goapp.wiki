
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

