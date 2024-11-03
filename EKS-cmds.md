

[Amazon EKS Best Practices Guide for Networking](https://aws.github.io/aws-eks-best-practices/networking/index/)

[Troubleshooting Tips](https://github.com/aws/amazon-vpc-cni-k8s/blob/master/docs/troubleshooting.md)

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
    

**App Deployment:** create a deployment yaml then run 

    kubectl apply -f goapp-deply.yaml

    if containers not starting:
    kubectl get pods
    kubectl describe pod <podname> or kubectl logs goapp-deployment-54496cdb6f-c578f -n goapp

    create a backend service and apply

    check deployment status:
    kubectl get deployments

    get the service info:
    kubectl get services
    NAME              TYPE           CLUSTER-IP      EXTERNAL-IP                                                               PORT(S)        AGE
    backend-service   LoadBalancer   172.20.15.227   a407912141cc14bdfa959450fcaa1cc8-1210396609.us-east-2.elb.amazonaws.com   80:30368/TCP   84s

    Misc:
    kubectl get svc
    kubectl get nodes
    kubectl get pods
    kubectl get ing



Cleanup:


    $ kubectl get deployment
    NAME               READY   UP-TO-DATE   AVAILABLE   AGE
    goapp-deployment   2/2     2            2           44m

    $ kubectl delete deployment goapp-deployment
    deployment.apps "goapp-deployment" deleted

    $ kubectl get deployment
    No resources found in goapp namespace.
    $ 



    $ kubectl get svc
    NAME              TYPE           CLUSTER-IP      EXTERNAL-IP                                                               PORT(S)        AGE
    backend-service   LoadBalancer   172.20.15.227   a407912141cc14bdfa959450fcaa1cc8-1210396609.us-east-2.elb.amazonaws.com   80:30368/TCP   16m
    $ kubectl delete svc backend-service
    service "backend-service" deleted



**Some of the debugging steps when the node group start fails:**

    kubectl config get-contexts
    aws eks describe-nodegroup --cluster-name k8man --nodegroup-name k8manng
    aws eks update-kubeconfig --region us-east-2 --name k8man
    kubectl config get-contexts
    kubectl config delete-context arn:aws:eks:us-east-2:659725145702:cluster/k8test
    kubectl config delete-context arn:aws:eks:us-west-2:659725145702:cluster/my-cluster
    kubectl get node --context arn:aws:eks:us-east-2:659725145702:cluster/k8man
    kubectl describe node --context arn:aws:eks:us-east-2:659725145702:cluster/k8man
    kubectl describe node
    kubectl get pods -n kube-system
    kubectl logs -n kube-system aws-node-r85jd -c aws-node
    kubectl get pods -n kube-system
    kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
    kubectl describe node


**List Add-ons:**

    aws eks list-addons --cluster-name k8cluster
    eksctl utils describe-addon-versions --kubernetes-version 1.30 | grep AddonName
    aws eks describe-addon-versions --addon-name eks-pod-identity-agent --query "addons[].owner"

**Describe add-ons:**

    aws eks describe-addon-configuration --addon-name coredns --addon-version v1.11.3-eksbuild.1 --output json | jq .

**Managing Replica Sets:**

    kubectl create -f replicationSet.yaml 
    kubectl get replicasets
    kubectl replace -f replicationSet.yaml 
    kubectl get replicasets




