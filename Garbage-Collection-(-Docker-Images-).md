## Docker Images GC
This is executed based on percent of disk usage **NOT** time base. (Every 5 mins detect)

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


### Detecting Images for Deletion (From official Doc)

Two lists of images are retrieved in each garbage collector run:

- A list of images currently running in at least one pod

- A list of images available on a host

As new containers are run, new images appear. All images are marked with a time stamp. If the image is running (the first list above) or is newly detected (the second list above), it is marked with the current time. The remaining images are already marked from the previous spins. All images are then sorted by the time stamp.

Once the collection starts, the oldest images get deleted first until the stopping criterion is met.



## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/garbage_collection.html#container-garbage-collection