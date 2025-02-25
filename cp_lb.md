# LoadBalancer Services

This section describes the support for LoadBalancer Services. A LoadBalancer (LB) provides external access to Kubernetes services. The Kubernetes Cloud Provider Interface for OpenNebula implements this by deploying a properly configured VirtualRouter (VR) VM, enhancing scalability and optimizing traffic flow.

## Testing LoadBalancer Services

To verify the functionality of LoadBalancer Services, a sample Nginx application with multiple instances is deployed. The application is exposed externally using a Kubernetes LoadBalancer service.

In this case, the test is performed with a OneKE cluster, but it can also be conducted with a deployment managed by Cluster API for OpenNebula (CAPONE). For more information on using CAPONE, a dedicated [Wiki](https://github.com/OpenNebula/cluster-api-provider-opennebula/wiki) is available.

Please note that the steps outlined in the [Installation and Requirements section](cp_install) must be completed prior to this deployment.


### Step 1: Create a Nginx Deployment

The YAML below defines a Deployment for a Nginx application with two replicas:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
        ports:
        - containerPort: 80
```

Apply the Deployment using:
```shell
kubectl apply -f deployment.yaml
```

### Step 2: Create a LoadBalancer Service

Next, define a LoadBalancer Service to expose the Nginx deployment externally:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: LoadBalancer
```

Apply the Service using:
```shell
kubectl apply -f service.yaml
```

### Step 3: Verify the Deployment and Service

First, verify that after creating the service, a new VM has been created, in this case, a VirtualRouter named `vr-default-lb-0`.

```shell
ID USER     GROUP    NAME                     STAT   CPU     MEM  HOST              TIME
4  oneadmin oneadmin vr-default-lb-0          runn     1    512M  localhost     0d 00h46
3  oneadmin oneadmin worker_0_(service_1)     runn     2      3G  localhost     0d 01h14
2  oneadmin oneadmin master_0_(service_1)     runn     2      3G  localhost     0d 01h14
1  oneadmin oneadmin vnf_0_(service_1)        runn     1    512M  localhost     0d 01h14
```


To ensure that the Deployment is running correctly, execute:
```shell
$ kubectl get deployment
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   2/2     2            2           45m

```

Next, verify the status of the LoadBalancer Service:
```shell
$ kubectl get svc
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
kubernetes       ClusterIP      10.43.0.1       <none>          443/TCP        72m
nginx-service    LoadBalancer   10.43.114.115   <EXTERNAL-IP>   80:31214/TCP   45m

```

Once the LoadBalancer Service is created, it will provide a public-facing IP that directs incoming traffic to the Nginx deployment. Look for the EXTERNAL-IP column in the output and access the application in your browser or via curl:

```shell
curl http://<EXTERNAL-IP>
```