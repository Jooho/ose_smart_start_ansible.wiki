
Important tips:
- Disable swap
 - Failure to disable swap memory makes the node not recognize it is under MemoryPressure. In order to take advantage of memory based evictions, operators must disable swap.


## Eviction Policy:
Using eviction policies, a node can proactively monitor for and prevent against total starvation of a compute resource.

### Eviction Signals
| Eviction Signal  | Description                                                                     |
|------------------|---------------------------------------------------------------------------------|
| memory.available | memory.available := node.status.capacity[memory] - node.stats.memory.workingSet |
| nodefs.available   | nodefs.available := node.stats.fs.available |
| nodefs.inodesFree | nodefs.inodesFree := node.stats.fs.inodesFree |
| imagefs.available | imagefs.available := node.stats.runtime.imagefs.available |
| imagefs.inodesFree | imagefs.inodesFree := node.stats.runtime.imagefs.inodesFree |

### SOFT EVICTION THRESHOLDS
~~~
--eviction-soft="": A set of eviction thresholds (e.g. memory.available<1.5Gi) that if met over a corresponding grace period would trigger a pod eviction.
--eviction-soft-grace-period="": A set of eviction grace periods (e.g. memory.available=1m30s) that correspond to how long a soft eviction threshold must hold before triggering a pod eviction.
--eviction-max-pod-grace-period="0": Maximum allowed grace period (in seconds) to use when terminating pods in response to a soft eviction threshold being met.
~~~

~~~
 curl -X GET -H "Authorization: Bearer <token>" https://<master>/api/v1/nodes/<node>/proxy/stats/summary --insecure
~~~
  
### HARD EVICTION THRESHOLDS
 If a hard eviction threshold is met, the node kills the pod immediately with no graceful termination.

~~~
eviction-hard: a set of eviction thresholds (for example, memory.available<1Gi) that, if met, triggers a pod eviction.
~~~

## Oscillation of Node Conditions
If a node is oscillating above and below a soft eviction threshold, but not exceeding its associated grace period, the corresponding node condition oscillates between true and false, which can confuse the scheduler.
~~~
eviction-pressure-transition-period: the duration that the node has to wait before transitioning out of an eviction pressure condition.
~~~


### Eviction Monitoring Interval
The node evaluates and monitors eviction thresholds every 10 seconds and the value can not be modified.


### Eviction of Pods
A Guaranteed pod will never be evicted because of another pod’s resource consumption unless a system daemon (node, docker, journald, etc) is consuming more resources than were reserved via system-reserved, or kube-reserved allocations or if the node has only Guaranteed pods remaining.

### Scheduler
The scheduler views node conditions when placing additional pods on the node. For example, if the node has an eviction threshold like the following:
~~~
eviction-hard is "memory.available<500Mi"
~~~
and available memory falls below 500Mi, the node reports a value in **Node.Status.Conditions** as **MemoryPressure as true**.

This means that if the scheduler sees the node reporting MemoryPressure it will not place BestEffort pods on that node.

## Recommend:
It is recommended that the soft eviction threshold is always less than the hard eviction threshold, but the time period is operator specific. The system reservation should also cover the soft eviction threshold.


In general, DaemonSets should not create BestEffort pods to avoid being identified as a candidate pod for eviction. Instead DaemonSets should ideally launch Guaranteed pods.

### Reference

- https://github.com/kubernetes/community/blob/master/contributors/design-proposals/kubelet-eviction.md#enforce-node-allocatable