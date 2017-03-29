

## Recommend

### Kernel Options
|command|description|
|---|---|
|$ sysctl -w vm.overcommit_memory=1| Always allow memory overcommit |
|$ sysctl -w vm.panic_on_oom=0|When OOM happen, panic does not happen|
|$ swapoff -a|Disable SWAP|

### System/Kube memory
~~~
kubeletArguments:
  kube-reserved:
    - "cpu=200m,memory=2G"
  system-reserved:
    - "cpu=200m,memory=2G"
~~~

**Allocatable Calculation**
~~~
capacity = 10 Gi
eviction-threshold = 10 Gi * .05 = .5 Gi
system-reserved = (10Gi * .01) + eviction-threshold = 1.5 Gi
allocatable = capacity - system-reserved = 8.5 Gi
~~~ 

### Quota/Limit

### Evict

*node-config.yaml*
~~~
kubeletArguments:
  eviction-hard: 
    - "memory.available<3%"
  eviction-soft: 
    - "memory.available<5%"
  eviction-soft-grace-period
    - "memory.available=30s"
~~~

### Useful Commands:
- systemContainers stats summary :
  curl -X GET -H "Authorization: Bearer <token>" https://openshift.redhat.com:8443/api/v1/nodes/cluster.node22/proxy/stats/summary

### Tip.
1. DaemonSets have to use Guaranteed pods.

