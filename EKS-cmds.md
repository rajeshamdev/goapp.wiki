
**Update cluster name in local config where kubectly is being executed:**

    aws eks update-kubeconfig --region <your-region> --name <your-cluster-name>
    aws eks list-clusters
    aws eks describe-cluster --name <cluster-name>
    aws eks describe-cluster --name k8cluster --query 'cluster.status'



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

