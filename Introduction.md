# Introduction

Kubernetes is an open source, **container orchestration** tool that operates in a **distributed** environment at **scale**. Kubernetes comes from the Greek word that means *"The person who steers the ship"*. Hence the logo.

> K8s is short for Kubernetes

## What is Container Orchestration?

The rise of micro-services required an environment where each service/application could run in its own virtual environment with its bare minimum system libraries -- This resulted in container architecture  -- Docker being the most popular. A container orchestration framework like K8s provides

- High Availability -- Zero downtime.
- Scalability -- Ability to take more load or less load on need basis.
- Self healing -- Ability to recover from failures.

## Terminologies

| Term             | Detail                                                       |
| ---------------- | ------------------------------------------------------------ |
| Node             | A Kubernetes Node is any Linux host $$-$$ VM, bare metal or even private/public cloud instance. |
| Pod              | Smallest unit of K8s that provides abstraction over container. A pod is for K8s as container is for Docker. K8s is **not** coupled with Docker. <br />K8s provides an abstraction so that user interacts with K8s layer and doesn't need to directly interact with the container provider. Docker can be replaced with any other container runtime that meets the spec. |
| K8s Cluster      | Used interchangeably as just Kubernetes, is made up of master and worker nodes. |
| Microservice App | A microservice app is an application made up several independent parts called **services.**. The services work together to create a meaningful application. |
| K8s Master Node  | A collection of services that make up the control panel and are in-charge of the K8s cluster. Master schedules apps, monitors worker nodes, implements changes and responds to events. |
| K8s Worker Node  | The app services run on the K8s worker node or just node.    |
| Deployment       | A YAML manifest file that answers (A) What the app needs? (B) Scale $$-$$ How many replica apps? |

# Core components

## Node

A node is a physical machine or a virtual machine (VM).

## Container

A container is like a womb for an application (app). It contains only those system and app libraries that are required to run the app. It provides the app with an environment as if the app is running in its own machine (node).

## Pod

A pod is a K8s component that provides an abstraction layer over the container. The user interacts with the pod and not directly with the container. This way, the container provider can be replaced with any other container provider that follows the spec. Docker is the most popular container provider.

- Pod should usually contain one application (app).
- Pod could have other small helper apps that work coherently with each other.
- Pod (not container) gets its own internal IP.
- Pods can communicate with each other using **internal** IP address
- Pods are ephemeral -- Pod can die due to node crash, container crash, resource got exhausted resulting in crash or pod  got relocated to another node.
- When a pod dies, it is recreated. Thus recreated pod can reside in any node and it gets another IP.
- Pods **cannot rely on communicating with internal IP** as it can change and is not reliable. This is solved using another K8s component called Service.

## Service

A service is a K8s component that can be attached to each Pod.

- The service provides a permanent IP address.
- Pods communicate with each other via their services.
- The lifecycle of Pod and service are not connected. So, even if the Pod dies, the service will stay.
- An **external service** needs to be created to expose the Pod for web requests.
- An **internal service** is used for inter Pod communication
- An external service URL with look like `http://<node-ip>:<port>`. However, we want the URL to look like `http://app-name`. This is achieved using a K8s component called **Ingress**.
- External request goes to Ingress which then forwards the request to the corresponding service.
- Internally Pods communicate using the service.

## Ingress

A ingress is the end-point for external browser requests to route traffic into the K8s cluster. Ingress provides a way to access service using the service name like `http://app-name`

## ConfigMap

Let's say we need to change a container configuration (Like Apache log verbosity). One way of achieving this is to modify the container files, push a new version of container (say to docker-hub), ask K8s to upgrade to the new version of the container. This is very tedious for every small config change to be done.

K8s provides a more elegant solution via ConfigMap

- ConfigMap contains the configuration of the component
- ConfigMap is attached to the Pod
- The ConfigMap object is updated for any config change to be done.
- Even if the pod crashes, it shall be restarted and will start running with the config as per ConfigMap

> Don't put credentials in ConfigMap. Use Secret.

## Secret

A container configuration can also be something like login credentials. Creating a ConfigMap for this case will be insecure as ConfigMap is plain text. This is handled using K8s component **Secret**.

- Secret is Base64 encoded.
- Secret is attached to a Pod just like ConfigMap.
- The value in secret can be accessed inside the application as environment variable or properties file.

> Credentials and certificates are stored as Secret

## Volume

When a pod dies, the data that the pod has generated dies with it. This data could be less significant data like log or a lot more significant data like database entries. In order to persist the data even after pod's reincarnation we need another K8s component called **Volumes**.

>  A volume abstracts storage that is attached to the pod

This storage could be on the same Node, a remote storage on some other node, a cloud storage

> **Note:** A storage has be visualised as external to the K8s cluster. K8s does not manage data persistance!

This means a user and/or administrator is responsible for the following storage management

- Data distribution -- Spread chunks of data across physical nodes
- Data redundancy -- Maintain multiple copies of data
- Ensure data is kept on reliable hardware (with parity check) from which it can be restored.

## Replicas

With the setup the service is accessible via a external browser. If a pod dies, it gets recreated. However, there is a window of time between crash and recreation where the service is unavailable. In order to provide high availability, that is zero down time of a service, we need multiple replicas of the pod running (preferably distributed on different nodes).

- Multiple replicas of the pod shall be connected to the **same** service object.
- The service provides a persistent static IP address with DNS name, that remains even if pod dies and gets recreated.
- The service also provides a built-in load balancer that distributes load among pods.

> A service provides persistent static IP as well as built-in load balancing.

Replicas are not manually created by creating multiple pods. Instead we configure our requirements in a YAML file (desired state) and create a K8s component called **Deployment**.

## Deployment

A deployment is a K8s component that provides another layer of abstraction on top of pods -- Pods are an abstraction over containers. Deployment provide an easy way to configure, create, replicate, scale-up and scale-down pods. In practice, we mostly work with deployments and not directly with pods.

> Do not use Deployment to create database pods or any pod that has to maintain state. Use StatefulSet.

## StatefulSet

A deployment cannot be used in case of stateful applications such as database.

A stateful application has the following complications in case of multiple pods (say database pods)

- To maintain consistency they could be accessing the same database storage. In this case multiple pods will try read and write that needs be syncronized.
- If we have a database storage per pod, then these storages must be in sync.

A mechanism that governs which pod shall write to the storage, which shall read is required in addition to replicating feature. This is offered by K8s component called **StatefulSet**. As the name indicates a StatefulSet is meant specifically for applications like databases (like MySQL, MongoDB, ElasticSearch).

> Pods that need to maintain state should be created using **StatefulSet**.

Like Deployment, StatefulSet also takes care of configuration, replication, scale-up and scale-down (while avoiding database inconsistencies). Deploying database apps using StatefulSet in K8s cluster is much more tedious than deployment. So, it is common practice to **host database outside K8s cluster**.
