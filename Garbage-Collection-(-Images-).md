## Docker Images GC
This is executed based on percent of disk usage NOT time base.

### How to configure

*/etc/origin/node/node-config.yaml*
~~~
kubeletArguments:
  image-gc-high-threshold:
    - "90"
  image-gc-low-threshold:
    - "80"
~~~

### Description
- The percent of disk usage (expressed as an integer) which triggers image garbage collection. The default is **90**.

- The percent of disk usage (expressed as an integer) to which image garbage collection attempts to free. Default is **80**.



## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/garbage_collection.html