\# Experiment 2: Trace kubectl Create Deployment End to End



\## Subject

Kubernetes and Container Orchestration



\## Objective

To follow a Kubernetes Deployment from the kubectl command to running containers and understand the roles of the API server, etcd, controllers, scheduler, kubelet and kube-proxy.



\## Tools Used

\- Docker Desktop

\- Kubernetes

\- kubectl

\- kind

\- Windows PowerShell



\## Experiment Steps

1\. Prepare the Kubernetes cluster.

2\. Create a Deployment using kubectl.

3\. Check Kubernetes events.

4\. Verify ReplicaSet and Pod ownership.

5\. Inspect etcd storage.

6\. Check containers using crictl.

7\. Verify Pod IP and kubelet logs.

8\. Create a Service and check EndpointSlices.

9\. Generate a 409 Conflict error.

10\. Clean up the resources.



\## Result

Successfully traced the Kubernetes Deployment process and observed how different Kubernetes components work together.

