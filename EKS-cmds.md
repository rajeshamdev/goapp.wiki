
**Update cluster name in local config where kubectly is being executed:**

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


    if it fails, delete the failed one and create it again:
    aws eks delete-nodegroup --cluster-name k8cluster --nodegroup-name k8nodes
    


Create namespace: Wait until the cluster is completely created.

    kubectl create namespace goapp
    kubectl get namespaces
    NAME               STATUS   AGE
    amazon-guardduty   Active   2m46s
    default            Active   12m
    goapp              Active   66s
    kube-node-lease    Active   12m
    kube-public        Active   12m
    kube-system        Active   12m



kubectl get svc

kubectl get nodes

kubectl get pods

kubectl get ing


aws ec2 describe-subnets --query "Subnets[*].{ID:SubnetId,VpcId:VpcId,AZ:AvailabilityZone}" --output table

aws eks create-nodegroup --cluster-name k8test --nodegroup-name k8-nodes --node-role arn:aws:iam::659725145702:role/eksClusterRole --subnets subnet-0681cff0f2e73ebe5 subnet-02bb16ace4e56da17 --scaling-config minSize=1,maxSize=3,desiredSize=2 --instance-types t2.medium

aws eks describe-nodegroup --cluster-name <cluster-name> --nodegroup-name <node-group-name>

aws eks delete-nodegroup --cluster-name k8test --nodegroup-name k8-nodes

kubectl create deployment nginx --image=nginx

kubectl expose deployment nginx --type=LoadBalancer --port 80

kubectl get deployments

kubectl get services

kubectl describe pod nginx-676b6c5bbc-cxx5l (for debugging)


kubectl delete service nginx

kubectl delete deployment nginx

