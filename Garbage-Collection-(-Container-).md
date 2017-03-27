## Container GC
This is executed based on total number of dead containers NOT timebase.

### Notice
- The `maximum-dead-containers` setting takes precedence over the `maximum-dead-containers-per-container` setting when there is a conflict

### How to configure:

*/etc/origin/node/node-config.yaml*
~~~
kubeletArguments:
  minimum-container-ttl-duration:
    - "10s"
  maximum-dead-containers-per-container:
    - "2"
  maximum-dead-containers:
    - "100"
~~~

### Description
- The minimum age that a container is eligible for garbage collection. The default is **1m** (one minute). Use **0** for no limit. Values for this setting can be specified using unit suffixes such as **h** for hour, **m** for minutes, **s** for seconds.

- The number of instances to retain per pod container. The default is **2**.

- The maximum number of total dead containers in the node. The default is **100**.

## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/garbage_collection.html#container-garbage-collection
