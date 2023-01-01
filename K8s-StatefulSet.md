# Stateless Vs Stateful

| Stateless Application                                        | Stateful Application                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| Do not keep track of data or previous interactions.          | Do keep track of data or previous interactions.              |
| Every interaction is considered new, isolated.               | The behavior depends on the stored data that changes based on previous interractions |
| Deployed using K8s component `Deployment`                    | Deployed using K8s component `StatefulSet`                   |
| A `Deployment` manage a group of homogeneous Pods based on container specification | A `StatefulSet` manage a group of homogeneous Pods based on container specification. |
| Pods are identical and interchangeable                       | Pods are **not** identical and hence **not** interchangeable. <br />Pods have a **status** -- Some could be master, others could be slaves<br />Pods have an **identity-state** or ordinal (index) |
| Pods are created and deleted in random order                 | A replacement pod must get the same status and ordinal as the pod it is replacing. |
| Pods get random hashes at the end. Format: `<pod-name>-<hash>` | Pod will have ordinal at the end. Format: `<pod-name>-<ordinal>` |
| One endpoint<br />A service that provides internal load-balancing between the pods | Two endpoints<br />A service provides internal load-balancing between the pods<br />Pods own DNS of the format `<pod-name>-<ordinal>.<service domain>` |

> A StatefulSet maintains the sticky identity of the pod -- Replaced pod gets the **same** identity

# Stateful workflow

Consider stateful app such as MySQL database pods. A typical deployment will be as follows

## StatefulSet

- Each pod gets its own replica of the database that is on its own `Persistent Volume`
- Only one pod shall have the master **status** others shall be slave (Therefore not all pods are identical)
- Only the master shall have both read/write access
- Slaves shall have only read access

## Working

- Every time a master modifies its database, the replica databases have to be updated (synchronized with master)
- A scale down request will not randomly delete a pod -- The slave with highest **ordinal** (index) shall be deleted first.
- A scale up request will create a new pod as slave and shall get the next ordinal and copy the contents from previous slave.
- When a pod dies and is recreated, the new pod (could be on new node) must have the same status (master/slave) and identity-state (ordinal/index). 
  - The new pod shall get attached to the same PV and the pod that died. 
  - This means PVs must be accessible on all nodes.

```mermaid
flowchart TB
  
  subgraph MyK8sCluster
  
    c1(mysql-0</br>master)
    c2(mysql-1</br>slave)
    c3(mysql-2</br>slave)
  
  end
  
  s1(data</br>/vol/pv-0):::store
  s2(data</br>/vol/pv-1):::store
  s3(data</br>/vol/pv-2):::store    
  
  c1---|read|s1
  c1---|write|s1
  c2---|read|s2
  c3---|read|s3


  classDef node  fill:#b4dcff,color:black,stroke:#2864dc;
  classDef store    fill:#8c6400,color:white,stroke:#b47800;
```

> Not provided by K8s
>
> - Accessibility -- PV shall persist even if the entire cluster gets destroyed 
> - Data synchronization -- The data sync between PVs