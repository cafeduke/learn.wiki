# Introduction

Volumes are used to **persist** data. 

**Problem Definition**
Consider a web-app pod that uses MySQL pod to store data. Now, if the the MySQL is storing the database information on local storage. 

- The data is lost when pod if restarted/relocated. 
- The newly created pod can come up on **any** node. 
- The entire cluster K8s can crash -- all worker nodes and master nodes can crash. Yet, data committed to database should persist.
- Upon cluster restoration, we should get back all the data up until the last commit

**Requirements**

- We need a storage that is independent of pod lifecycle.
- Pod running on any node should have access to the storage.
- Storage needs to survive even if pod crashes.

The following [volume types](https://kubernetes.io/docs/concepts/storage/volumes/#volume-types) are supported by K8s.

>  Note: 
>
>  - A volume is a broad level abstraction to persist data. 
>
>  - The nature of persistence depends on how the volume is configured. 

For example, a volume could a `ConfigMap` , in this case, if entire cluster crashes, the config details are lost. A volume could also be PVC (Persistence Volume Claim) that could referencing an external cloud storage. In this case the volume persists despite cluster crash -- This is necessary in case of database.

# Local and remote volumes

Volumes can be classified in to local and remote volumes.

- Local volumes are managed by K8s and are stored inside the K8s cluster. Eg: `ConfigMap` and `Secret`
- Remote volumes are stored outside the K8s cluster

# Persistent Volume (PV)

Persistent volumes are for remote volumes. Persistent volume is an K8s component that provides an abstraction that the K8s uses for providing persistence to K8s pods. K8s does not provide any persistent storage that meets the above requirements. The K8s admin will have to find an **external persistence solution** and then configure K8s persistent volume accordingly.

For example persistence is provided by 

- NFS (Network File System)
- Cloud storage

> Note: 
>
> - K8s does not care about persistent storage. Think of it like an external flash drive. 
> - The user needs to take care of creating and managing (backup/recovery) the external storage.
> - Persistent volume is a global component and cannot be confined to a namespace

```yaml
##
#  NFS PV
#  ------
##
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-01-pv
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: slow
  mountOptions:
    - hard
    - nfsvers=4.0
  nfs:
    path: /dir/path/on/nfs/server
    server: nfs-server-ip-address

---

##
#  Google PV
#  ---------
##
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-02-pv
  labels:
    failure-domain.beta.kubernetes.io/zone: us-central1-a__us-central1-b
spec:
  capacity:
    storage: 400Gi
  accessModes:
  - ReadWriteOnce
  gcePersistentDisk:
    pdName: my-data-disk
    fsType: ext4

```

# Persistent Volume Claim (PVC)



```mermaid
flowchart TB

  subgraph MyK8sCluster
    direction TB
    
    subgraph a1-namespace
      direction TB
      a1c1(A)
      a1c2(PVC):::pvc
    end

    pv1(PV1 - 5gb):::pv
    pv2(PV2 - 10gb):::pv
    pv3(PV2 - 25gb):::pv

  end
    
  a1c1---a1c2---pv2
      
  classDef node  fill:#b4dcff,color:black,stroke:#2864dc;
  classDef pvc   fill:#b47800,color:white,stroke:#c88c00;
  classDef pv    fill:#8c6400,color:white,stroke:#b47800;
```



**Working**

- Pod mounts the volume using PVC
- PVC then finds a PV that satisfies the claim
- The PV abstracts the actual storage (that is external to K8s cluster)

> PVC **must** exist in the same namespace as the Pod. PV are global components and cannot be confined by namespace.






# K8s roles and responsibility

Persistent volumes must be available in the cluster so that the pods can use them. Who creates these persistent volumes? Who maintains them? To answer these questions, we need to understand the K8s roles.

## K8s admin

- Responsible for cluster setup and maintenance
- Ensure that the cluster has enough resources
- These are typically system administrators or dev-ops engineers

## K8s user

- Deploys application to the cluster either manually or using CI pipelines

## Co-ordination

- The K8s admin understands the requirements from K8s user
- The K8s admin creates a **back-end storage** either by using cloud storage or NFS or any other remote storage technology.
- The K8s admin creates persistent volumes (PVs) that abstracts to underlying storage technology.
- The K8s user creates another K8s component called persistent volume claim (PVCs). 
  - The PVC has details of the amount of storage, read/write permissions to the storage etc
  - There could be several PVs with different capacities. The PVCs provide its requirements. K8s selects the PV that satisfies the requirements of the PVC.
- The K8s user then configures the pod (`spec.volumes.persistentVolumeClaim.claimName`) that references the PVC component (`metadata.name`)


# How PVs & PVCs help roles 

The K8s user only worries about providing the requirements. The K8s user need not worry about setting up and maintaining the remote storage. Thus, the K8s user can focus on the business logic. The K8s user thus is only concerned about creating the PVCs. The internal working of PVCs is abstracted from the K8s user.

The K8s admin procures/maintains external storage (google cluster or NFS) based on the requirements. The admin creates PVs for the resources.

# Storage Class

As the cluster requirements increase, the K8s user may create more PVCs which will require the admin to procure more external storage and create more PVs. To make this process more efficient we have **Storage Class**

- The storage class is yet another level of abstraction 
- The storage class provisions PVs dynamically -- **specified** using the `provisioner` YAML configuration.
- The parameters defined are specific to the provisioner

>  Storage Class is a K8s component that provisions PVs dynamically.

```yaml
##
# Storage Class
# -------------
# Storage class defining a specific backend-external storage and parameters specific to this external storage provider
# Storage class provisions PV dynamically
##
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: my-storage-class
provisioner: kubernetes.io/aws-ebs
parameters:
  type: iol
  iopsPerGB: "10"
  fsType: ext4
  
##
# Persistent Volume Claim
# -----------------------
# PVC referencing storage class
##
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 100Gi
  storageClassName: my-storage-class
  
##
# Pod
# -----------------------
# Pod references the persistent volume claim (PVC)
##
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
    - name: my-frontend
      image: nginx
      volumeMounts:
      - mountPath: "/var/www/html"
        name: my-volume
  volumes:
    - name: my-volume
      persistentVolumeClaim:
        claimName: my-pvc
  
```

**Working**

- Pod mounts volumes via PVC
- PVC requests storage from SC
- SC creates PV that meets the need of the claim using the **provisioner** from the actual storage back-end