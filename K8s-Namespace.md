# Namespace

Namespaces are used to group resources inside a K8s cluster. Like any namespace it avoids name conflict.

## Built-in namespaces

By default K8s provides the following namespaces

| Namespace            | Comment                                                      |
| -------------------- | ------------------------------------------------------------ |
| kubernetes-dashboard | Specific to minikube. Not present in standard cluster        |
| kube-system          | Do **not** use or modify this. This is not meant for user. <br />The components deployed are system processes. |
| kube-public          | Data accessible by public. <br />It has `ConfigMap` with cluster information that can be accessed without authentication. <br />Execute `kubectl clusterinfo` to see details. |
| kube-node-lease      | A recent addition. Holds information about heartbeat of nodes indicating availability. |
| default              | This is the namespace used when none is specified.           |

## Custom namespace

Various K8s components (Deployments, ConfigMap, Secret) can be grouped under a custom namespace by specifying the name of the namespace in `metadata.namespace`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-configmap
  namespace: my-namespace
data:
  ...
```

## Use of namespace

- **Avoid Cluttering:** Group components into namespaces based on functionality. Eg: Database, Monitoring, LB, Logging
- **Multiple teams using same cluster:** Avoid accidental overwriting of components having same name.
- **Resources sharing in same cluster:** We can have staging and development environments share namespaces like Logging (ElasticStack) and LB(Nginx-Ingress Controller). This avoids creating redundant components for staging and development separately.
- **Blue-Green Deployment:** Similar to staging and development. Blue is environment under development and green is the current environment.
- **Limit access and resources via namespace**: Configure access such that, members of projectA-namespace, for example, cannot access components in projectB-namespace.  Provide resource quota (CPU, RAM, Storage) per namespace. This way one team will not hog most resources of the K8s cluster.

## Sharing between namespaces

One namespace cannot refer to most components (ConfigMap, Secret) in another namespace

```mermaid
flowchart TB

  subgraph db-namespace
    direction TB
    db1(mysql)
    db2(mysql-service):::service
  end

  subgraph a2-namespace
    direction TB
    a2c1(A2)
    a2c2(my-configmap):::config
    a2c3(my-secret):::secret
  end

  subgraph a1-namespace
    direction TB
    a1c1(A1)
    a1c2(my-configmap):::config
    a1c3(my-secret):::secret
  end

  a1c2---db2
  a2c2---db2

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
  classDef service fill:#2864dc,color:white,stroke:#64a0ff;
  classDef config  fill:#00a078,color:white,stroke:#00c8a0;
  classDef secret  fill:#a07800,color:white,stroke:#a0c800;

```

- We have a `my-configmap` that references the DB service in `mysql-service` in `a1-namespace`. This `ConfigMap` cannot be used by `a2-namespace`. It will have to create another copy of `ConfigMap` component even though the contents are same.
- Similarly, secrets cannot be shared between namespaces even though the contents are same.
- However, `my-configmap` in both namespaces refer the same DB service `mysql-service` which is in `db-namespace`

```yaml
##
# my-configmap
# ------------
# data.db_url
#   - Note that fully qualified name is used to reference the service
#   - The fully qualified service name is of the format <service-name>.<namespace>
##
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-configmap
data:
  db_url: mysql-service.db-namespace
```

## Global Components

Global components cannot be confined to a namespace. Example of such components are as follows

- Volumes
- Node

```bash
# List all global components
> kubectl api-resources --namespaced=false

# List all components that can be namespaced
> kubectl api-resources --namespaced=true
```

## Kubectl and namespace

By default, `kubectl`  will list components in the `default` namespace. For `kubectl` to work with custom namespace use the `-n` option of `kubectl`  as shown below.

```bash
> kubectl get pods -n my-namespace
```

>  The default behaviour can be changed using a third party tool called **kubens**
