## Overview (from official doc)
Over time,[API objects](https://docs.openshift.com/container-platform/3.3/architecture/core_concepts/index.html#architecture-core-concepts-index) created in OpenShift Container Platform can accumulate in the [etcd data store](https://docs.openshift.com/container-platform/3.3/architecture/infrastructure_components/kubernetes_infrastructure.html#masterthrough) normal user operations, such as when building and deploying applications.

As an administrator, you can periodically prune older versions of objects from your OpenShift Container Platform instance that are no longer needed. For example, by pruning images you can delete older images and layers that are no longer in use, but are still taking up disk space.

## Basic Command Syntax

~~~
$ oadm prune [builds|deployments|images] <options>
~~~

## Detail Information
- [Prune Object ( Builds )](https://github.com/Jooho/ose_smart_start_ansible/wiki/Pruning-Objects--(-Builds-))

- [Prune Object ( Deployments )](https://github.com/Jooho/ose_smart_start_ansible/wiki/Pruning-Objects--(-Deployments-))

- [Prune Object ( Images )](https://github.com/Jooho/ose_smart_start_ansible/wiki/Pruning-Objects--(-Images-))