## Allocation Node Resources

### Description
To provide more reliable scheduling and minimize node resource overcommitment, each node can reserve a portion of its resources for use by all underlying node components (e.g., kubelet, kube-proxy, Docker) and the remaining system components (e.g., sshd, NetworkManager) on the host. Once specified, the scheduler has more information about the resources (e.g., memory, CPU) a node has allocated for pods

#### For System Processes
**Using Pod**

~~~
apiVersion: v1
kind: Pod
metadata:
  name: resource-reserver
spec:
  containers:
  - name: sleep-forever
    image: gcr.io/google_containers/pause:0.8.0
    resources:
      limits:
        cpu: 100m 
        memory: 150Mi
~~~

You can save your definition to a file, for example `resource-reserver.yaml`, then place the file in the node configuration directory, for example `/etc/origin/node/` or the `--config=<dir>` location if otherwise specified.
Additionally, the node server needs to be configured to read the definition from the node configuration directory, by naming the directory in the kubeletArguments.config field of the node configuration file (usually named `node-config.yaml`):

~~~
kubeletArguments:
  config:
    - "/etc/origin/node" 
~~~
*If `--config=<dir>` is specified, use `<dir>` here.*

With the `resource-reserver.yaml` file in place, starting the node server also launches the sleep-forever container. The scheduler takes into account the remaining capacity of the node, adjusting where to place cluster pods accordingly.
To remove the resource-reserver pod, you can delete or move the `resource-reserver.yaml` file from the node configuration directory.


#### For System Processes / Node Components
Using config:




|Setting	|Description|
|---|---|
|kube-reserved |Resources reserved for node components. Default is none.|
|system-reserved|Resources reserved for the remaining system components. Default is none.|
-----

You can set these in the kubeletArguments section of the node configuration file (the /etc/origin/node/node-config.yaml file by default) using a set of <resource_type>=<resource_quantity> pairs (e.g., cpu=200m,memory=30G). Add the section if it does not already exist:

~~~
kubeletArguments:
  kube-reserved:
    - "cpu=200m,memory=30G"
  system-reserved:
    - "cpu=200m,memory=30G"
~~~


### Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/allocating_node_resources.html