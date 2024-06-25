# Basic deployment with service

```mermaid
flowchart TB
  a1[httpd]---a2(Service):::service
  a1(httpd)---a3(ConfigMap):::config

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
  classDef service fill:#2864dc,color:white,stroke:#64a0ff;
  classDef config  fill:#00a078,color:white,stroke:#00c8a0;
```


The [K8s/01-basic](https://github.com/cafeduke/learn/tree/master/K8s/01-basic) project details the following concepts

- Deployment, replicas, pods and service
- Accessing via Node IP, internal Service IP and Pod IP
- Assert service load balancing, self healing of pods, scaling of pods
- Assert Service IP and ConfigMap persistance
- Test out-of-box Zero downtime when pod is deleted during load

# MongoDB & MongoExpress deployment

```mermaid
flowchart TB

  d1(MongoDB):::node---g1(Service):::service
  d1---g2(DB Secret):::secret

  d2(MongoExpress):::node---g2
  d2---g3(LB Service):::service
  d2---g4(DB Config Map):::config

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
  classDef service fill:#2864dc,color:white,stroke:#64a0ff;
  classDef config  fill:#00a078,color:white,stroke:#00c8a0;
  classDef secret  fill:#b47800,color:white,stroke:#c88c00;

```

The [K8s/02-mongo](https://github.com/cafeduke/learn/tree/master/K8s/02-mongo) project details the following concepts

- Secret and ConfigMap
- Deployments sharing Secret component
- Request flow through pods and services when user accesses MongoExpress UI
