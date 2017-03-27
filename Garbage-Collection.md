# Garbage Collection

This is operation task handling container and images on each node. To avoid filling up storage on node, administrator should monitor garbage containers and unused images on each node. If administrator do not delete them, scheduler never assign new pod to the node because of insufficient storage. Moreover, it can affect running containers.

## Overview (from official doc)

The OpenShift Container Platform node performs two types of garbage collection:

*   [Container garbage collection](https://docs.openshift.com/container-platform/3.3/admin_guide/garbage_collection.html#container-garbage-collection): Removes terminated containers. Typically run every minute.

*   [Image garbage collection](https://docs.openshift.com/container-platform/3.3/admin_guide/garbage_collection.html#image-garbage-collection): Removes images not referenced by any running pods. Typically run every five minutes.

## Detail Information
- [Container GC](https://github.com/Jooho/ose_smart_start_ansible/wiki/Garbage-Collection-(-Container-))
- [Docker Image GC](https://github.com/Jooho/ose_smart_start_ansible/wiki/Garbage-Collection-(-Docker-Images-))