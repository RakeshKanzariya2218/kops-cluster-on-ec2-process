 # kops - eks cluster on ec2 .

- launch an ubuntu server t3.mrdium attach iam role with admin permission 

- install kubectl 
``` 
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x ./kubectl
sudo mv kubectl /usr/local/bin/
```

- check version of ubectl 
```
kubectl version --client
```

-  Install Kops
- Kops (short for Kubernetes Operations) is what we’ll use to create and manage our cluster. Let’s install it:
```
wget https://github.com/kubernetes/kops/releases/download/v1.26.4/kops-linux-amd64
chmod +x kops-linux-amd64
sudo mv kops-linux-amd64 /usr/local/bin/kops
```

- check version of kops
```
kops version
```

- create s3 bucket to store cluster' state -- make sure your s3 bucket is create in same region where you create cluster

- fix the dns name server right or not . if everything  is set then this command give your nameserver
```
 nslookup -type=ns rkanzariya.info       # run in ubuntu server 
 ```

 --------------------------------------------------------------------------
- create  the cluster 

```
 kops create cluster --name=rkanzariya.info --state=s3://kopsbucketekscluster --cloud=aws --zones=us-east-1a,us-east-1b --node-count=2 --node-size=t3.small --master-size=t3.medium --dns-zone=rkanzariya.info --node-volume-size=8 --master-volume-size=12
 ```
 or 
 ```
  kops create cluster \
  --name=vpro.cloudujjwal.com \    
  --state=s3://vprofile-kops-ujjwal \
  --cloud=aws \
  --zones=us-east-1a,us-east-1b \
  --node-count=2 \
  --node-size=t3.small \
  --master-size=t3.medium \
  --dns-zone=vpro.cloudujjwal.com \
  --node-volume-size=8 \
  --master-volume-size=12
  ```

  - make sure your cluster name is any dns hostname or the same your route-53 dns name.

  - if cluster name is 'mycluster' and dns name is 'rkanzariya.info'  then cluster will not create.

  - so cluster name is domain name or subdomain name is working 

  -------------------------------------------------------------------

  - update the cluster :
 ```
kops update cluster --name=rkanzariya.info --state=s3://kopsbucketekscluster --yes --admin
```

- chech the everything is validate or not run this command :
```
kops validate cluster --state=s3://<your-s3-bucket name >
```

- if everything is ok then you see like this : ![cluster](image.png)

-------------------------------------------------------
- Inspect Control Plane Components

- You can check and troubleshoot critical Kubernetes components running on the control plane:

- kube-apiserver: The main API server handling Kubernetes API requests.
- kube-controller-manager: Runs controllers that ensure the desired state of the cluster.
- kube-scheduler: Schedules pods onto worker nodes based on resource availability.
- etcd: The key-value store for Kubernetes, storing cluster state.

---------------------------------------------------------

- Deleting the Cluster When You’re Done:
```
kops delete cluster --name=rkanzariya.info --state=s3://kopsbucketekscluster --yes
```

 
 
 
 
 
 
 
 
 
 

 
 
 
 
 
 
 










