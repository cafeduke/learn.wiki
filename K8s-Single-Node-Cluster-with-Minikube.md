# Single node cluster

## Minikube

A production cluster have multiple (at-least 2) master nodes and several worker nodes (at-least 3). However to setup a cluster on a local machine (laptop) we can use an open source tool called minikube.

Minikube creates a single node K8s cluster with master and worker processes for testing purposes.

## Kubectl

We have seen that **API Server** component of of K8s Master is the entry point for interacting with K8s to perform any operation. We can interact with the API Server using

- Kubernetes UI dashboard
- Kubernetes API
- Kubectl CLI

The Kubectl CLI is the most popular and powerful way of interaction with K8s cluster be it Minikube, production cluster, AWS, google cloud or even hybrid cluster.

## Installation

[Install Docker on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

[Install Minikube](https://minikube.sigs.k8s.io/docs/start/)

## Verify Installation

```bash
> docker --version
Docker version 20.10.21, build baeda1f

> minikube version
minikube version: v1.28.0
commit: 986b1ebd987211ed16f8cc10aed7d2c42fc8392f

> kubectl version --output=yaml
clientVersion:
  buildDate: "2022-10-12T10:57:26Z"
  compiler: gc
  gitCommit: 434bfd82814af038ad94d62ebe59b133fcb50506
  gitTreeState: clean
  gitVersion: v1.25.3
  goVersion: go1.19.2
  major: "1"
  minor: "25"
  platform: linux/amd64
kustomizeVersion: v4.5.7
serverVersion:
  buildDate: "2022-10-12T10:49:09Z"
  compiler: gc
  gitCommit: 434bfd82814af038ad94d62ebe59b133fcb50506
  gitTreeState: clean
  gitVersion: v1.25.3
  goVersion: go1.19.2
  major: "1"
  minor: "25"
  platform: linux/amd64

> minikube start
minikube v1.28.0 on Ubuntu 22.04
...
...
Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default

> kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   10h   v1.25.3

> minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

```

## Kubectl core commands

### Basic commands

```bash
# First off, start the K8s cluster
> minikube start

# A set of master nodes is called a control-pane
> kubectl get nodes
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   10h   v1.25.3

# Note there are no pods
> kubectl get pods
No resources found in default namespace.

> kubectl get services
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   10h

```

### CRUD of K8s component

In this case we are looking at the CRUD operations on the Deployment K8s component. The same applies to other K8s components as well.

```bash
# Usage
kubectl create deployment NAME --image=image -- [COMMAND] [args...] [options]
kubectl (edit|delete) deployment NAME

# Create deployment
# -----------------
> kubectl create deployment httpd --image=httpd
deployment.apps/httpd created

# Status: Deployment not yet ready
> kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
httpd   0/1     1            0           12s

# Status: Deployment now ready
> kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
httpd   1/1     1            1           42s

# Status: Get replica sets of the deployment
> kubectl get replicasets
NAME                   DESIRED   CURRENT   READY   AGE
httpd-574c8fb7c5   1         1         1       115s

# Status: Get pods -- Note that the replicaset name is prefixed to the pod's name
> kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
httpd-574c8fb7c5-k9nh6   1/1     Running   0          90s

# Debug: Log of pods
# ------------------
> kubectl logs httpd-574c8fb7c5-k9nh6
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.5. Set the 'ServerName' directive globally to suppress this message
[Wed Dec 07 04:34:40.810356 2022] [mpm_event:notice] [pid 1:tid 140054806654272] AH00489: Apache/2.4.54 (Unix) configured -- resuming normal operations

# Debug: Get interactive terminal
# -------------------------------
> kubectl exec -it httpd-574c8fb7c5-k9nh6 -- bash

# Edit deployment
# -----------
> kubectl edit httpd

# Delete deployment
# -----------------
> kubectl delete httpd
deployment.apps "httpd" deleted
```
