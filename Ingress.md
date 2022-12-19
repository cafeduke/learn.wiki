# Ingress

Consider a simple K8s cluster with a deployment and service (See  [K8s/01-basic](K8s/01-basic) project for example). Here, the service is exposed to external request by configuring the `type: LoadBalancer` and exposing `nodePort: 30000`. The service was accessed using the NodeIP (minikube ip)

Ideally a K8s cluster must be as follows

- The service should **not** expose external port (via LB external service)
- The service should be accessible via a domain name
- The service should be accessible via HTTPS protocol

## Ingress Component

Ingress provides routing rules and is the entry point into the K8s cluster.

```yaml
##
# spec.rules
#   - When request comes to host route the request to "backend" service
#   - In this case the backend service is myapp-internal-service
#   - Since it's internal service we use internal service port
#   - The service is of defualt type (ClusterIP) and the nodePort config is removed
##
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
    - host: myapp.com
      http:
        paths:
          - backend:
              serviceName: myapp-internal-service
              servicePort: 8080
```

## Ingress Controller

An Ingress Component is not enough for the Ingress routing rules to work. We also need an **Ingress Controller**.

- An Ingress Controller is the actual implementation of Ingress.
- An Ingress Controller is a pod (or set of pods) within K8s cluster that evaluate and process routing rules
- An Ingress Controller manages all traffic, **redirects requests** to corresponding service.
- An Ingress Controller is the single **entry point** into the cluster.
- There are many third party implementations of Ingress Controller. The K8s implementation is `K8s Nginx Ingress Controller`



## External Cloud LB deployment

This is the typical deployment of a K8s cluster.

- An external cloud loadbalancer (LB) shall front-end all customer requests and shall forward the request to `IngressController`
- The LB shall have a public IP registered with domain `my-app.com`

```mermaid
flowchart RL

  subgraph CloudLB
    direction LR
    lb1(N1)
    lb2(N2)
    lb3(N3)

    lb1---lb2---lb3
  end

  subgraph MyK8sCluster
    direction TB
    c1(MyApp):::node
    c2(my-service):::service
    c3(my-ingress):::ingress
    c4(IngressController):::ctl

    c4-->c3-->c2-->c1
  end

   CloudLB-->c4

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
  classDef service fill:#2864dc,color:white,stroke:#64a0ff;
  classDef ingress fill:#b47800,color:white,stroke:#c88c00;
  classDef ctl     fill:#8c6400,color:white,stroke:#b47800;
```



## External Proxy Server deployment

The deployment uses an external proxy server

- An external proxy server could be a hardware or software solution.
- The proxy shall be the only entry point to customer requests and shall forward the request to `IngressController`
- The proxy shall have a public IP registered with domain `my-app.com`

```mermaid
flowchart RL

  subgraph ProxyServer
    direction LR
    p1(Proxy Server)
  end

  subgraph MyK8sCluster
    direction TB
    c1(MyApp):::node
    c2(my-service):::service
    c3(my-ingress):::ingress
    c4(IngressController):::ctl

    c4-->c3-->c2-->c1
  end

   ProxyServer-->c4

  classDef node    fill:#b4dcff,color:black,stroke:#2864dc;
  classDef service fill:#2864dc,color:white,stroke:#64a0ff;
  classDef ingress fill:#b47800,color:white,stroke:#c88c00;
  classDef ctl     fill:#8c6400,color:white,stroke:#b47800;
```

## MiniKube deployment

### Enable Ingress Controller

```bash
# Automatically starts the K8s-Nginx implementation of Ingress Controller
> minikube addons enable ingress

# List namespaces
> kubectl get namespaces
NAME              STATUS   AGE
default           Active   6d20h
ingress-nginx     Active   4m11s
kube-node-lease   Active   6d20h
kube-public       Active   6d20h
kube-system       Active   6d20h

# K8s IngressController runs in ingress-nginx namespace
# Note: ingress-nginx-controller-5959f988fd-76rbx
> kubectl get pods -n ingress-nginx
NAME                                        READY   STATUS      RESTARTS   AGE
ingress-nginx-admission-create-ml8t8        0/1     Completed   0          4m3s
ingress-nginx-admission-patch-7vjd6         0/1     Completed   0          4m3s
ingress-nginx-controller-5959f988fd-76rbx   1/1     Running     0          4m3s

```

## Dashboard for K8s

### Enable dashboard

```bash
> minikube dashboard

> kubectl get ns
NAME                   STATUS   AGE
default                Active   6d20h
ingress-nginx          Active   9m22s
kube-node-lease        Active   6d20h
kube-public            Active   6d20h
kube-system            Active   6d20h
kubernetes-dashboard   Active   2m17s

> kubectl get services -n kubernetes-dashboard
NAME                        TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
dashboard-metrics-scraper   ClusterIP   10.100.197.148   <none>        8000/TCP   3m41s
kubernetes-dashboard        ClusterIP   10.109.91.91     <none>        80/TCP     3m41s

```

### Configure Ingress

```yaml
##
# Ingress
# -------
# metadata.namespace
#   - We need to use this to specify that we are using 'kubernetes-dashboard' namespace and NOT default.
#
# spec.rules[0].host
#   - Need to add the host to /etc/hosts
#
# spec.rules[0].http.paths[0].backend.serviceName
#   - The serviceName must match the actual service running in the cluster
#   - In this case, in the kubernetes-dashboard namespace, kubernetes-dashboard service is runnning
#
##
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: my-dashboard-ingress
  namespace: kubernetes-dashboard
spec:
  rules:
    - host: my.k8s.com
      http:
        paths:
          - backend:
              serviceName: kubernetes-dashboard
              servicePort: 80
```

### Apply Ingress Component

```bash
> kubectl apply -f myapp-ingress.yml

# Wait for kubernetes to assign a Public IP for ingres
> kubectl get ingress -n kubernetes-dashboard --watch

# Use the PublicIP provided by K8s in /etc/hosts
<ip-provided-by-k8s> my.k8s.com

# Access
http://my.k8s.com
```

## Default back-end

Ingress has an attribute called `Default backend` that maps to a service named `default-http-backend:80`. Any request that Ingress receives that does not match any routing rule shall be directed here. This can be used to provide a custom error page.

```yaml
##
#  metadata.name :
#    - The name should be 'default-http-backend' as Ingress looks for a servcie by the name
#    - We need to have pods listening at 8080 that provide custom error page
##
apiVersion: v1
kind: Service
metadata:
  name: default-http-backend
spec:
  selector:
    app: my-error-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
```

## Ingress routing use-cases

### Path prefix based routing

- Here `http://myapp.com/prefix1` shall route the request to Service `prefix1-service`
- Here `http://myapp.com/prefix2` shall route the request to Service `prefix2-service`

```yaml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
    - host: myapp.com
      http:
        paths:
          - path: /prefix1
            backend:
              serviceName: prefix1-service
              servicePort: 8080
          - path: /prefix2
            backend:
              serviceName: prefix2-service
              servicePort: 9090

```

### Sub-domain based routing

Here the prefix is part of the domain.

```yaml
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
spec:
  rules:
    - host: prefix1.myapp.com
      http:
        paths:
          - backend:
              serviceName: prefix1-service
              servicePort: 8080
    - host: prefix2.myapp.com
      http:
        paths:
          - backend:
              serviceName: prefix2-service
              servicePort: 9090

```

## Ingress TLS Certificates

### Ingress Config

```yaml
##
# spec.tls.hosts
#   - The domain hosted by the K8s cluster
#
#  spec.tls.secretName
#    - A reference to the secret component
##
apiVersion: networking.k8s.io/v1beta1
kind: Ingress
metadata:
  name: myapp-ingress
  namespace: default
spec:
  tls:
    - hosts:
      - myapp.com
      secretName: myapp-secret-tls
  rules:
    - host: myapp.com
      http:
        paths:
          - backend:
              serviceName: my-service
              servicePort: 8080
```

### TLS Certificate secret component

> The secret has to be created in the same namespace as the Ingress component

```yaml
##
# TLS Certificate secret
# ----------------------
# data.tls.crt, data.tls.key
#   - These are actual certificate contents -- NOT path
#
# metadata.namespace
#   - The ingress myapp-ingress and the secret myapp-cert-secert must be in same namespace
#   - Components can access Secert/ConfigMap only in the same namespace
##
apiVersion: v1
kind: Secret
metadata:
  name: myapp-cert-secret
  namespace: default
data:
  tls.crt: <base64 encoded cert>
  tls.key: <base64 encoded cert private key>
type: kubernetes.io/tls
```
