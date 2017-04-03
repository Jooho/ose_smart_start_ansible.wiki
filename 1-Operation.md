Openshift is PaaS platform using Docker so there can be a lot of orphan resources such as dead containers, images so on. For operator perspective, this kind of garbage objects around nodes is not good news because it could affect system itself. Therefore, it needs to be monitored periodically. This doc will explain which features are needed and what is the best practice for Dev and Prod environment.

Management Node Resources:
- [Prune Objects ( build/deployment/image )](https://github.com/Jooho/ose_smart_start_ansible/wiki/Pruning-Objects)
- [Garbage Collections ( docker containers/images)](https://github.com/Jooho/ose_smart_start_ansible/wiki/Garbage-Collection)
- Allocation Node Resources
- [Evict](https://github.com/Jooho/ose_smart_start_ansible/wiki/Eviction)
- [OverCommit](https://github.com/Jooho/ose_smart_start_ansible/wiki/Overcommit)

Management Project Resources:
- Quota
- Limit Range
- Backup & Restore

Monitor Resources:
- Image/ImageStream 

TroubleShooting Tips:
- [Deploy Debugging Image(rhel-tool)](https://github.com/Jooho/ose_smart_start_ansible/wiki/Deploy-Debugging-Image(rhel-tool)) : Test something from deployed container like normal webapp
  - Can not resolve host name
  - Check accessibility to other end point 

Frequent Issues:
- OOM

Recommend:
 - [Infra](https://github.com/Jooho/ose_smart_start_ansible/wiki/Recommend-(-infra-))