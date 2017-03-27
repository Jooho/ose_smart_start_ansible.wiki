## Overview (from official doc)
Over time,[API objects](https://docs.openshift.com/container-platform/3.3/architecture/core_concepts/index.html#architecture-core-concepts-index) created in OpenShift Container Platform can accumulate in the [etcd data store](https://docs.openshift.com/container-platform/3.3/architecture/infrastructure_components/kubernetes_infrastructure.html#masterthrough) normal user operations, such as when building and deploying applications.

As an administrator, you can periodically prune older versions of objects from your OpenShift Container Platform instance that are no longer needed. For example, by pruning images you can delete older images and layers that are no longer in use, but are still taking up disk space.

## Basic Command Syntax

~~~
$ oadm prune [builds|deployments|images] <options>
~~~

## Deployments
This command delete DC(DeploymentConfig) and DC related objects such as RC(Replication Controller) and Pod.

~~~
oadm prune deployments --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm
~~~

**Description**

- Prune all deployments whose deployment config no longer exists, status is complete or failed, and replica count is zero.

- Keep the last N deployments whose status is complete and replica count is zero

- keep the last N deployments whose status is failed and replica count is zero.

- Do not prune any object that is younger than `<duration>` relative to the current time

**Example**
1. Create Sample Application
~~~
# oc new-app --template=cakephp-example
--> Deploying template "cakephp-example" in project "openshift"

     cakephp-example
     ---------
     An example CakePHP application with no database
     .....
    deploymentconfig "cakephp-example" created
--> Success
    Build scheduled, use 'oc logs -f bc/cakephp-example' to track its progress.
    Run 'oc status' to view your app.
~~~

2. Check pod list
~~~
# oc get pod
NAME                      READY     STATUS      RESTARTS   AGE
cakephp-example-1-build   0/1       Completed   0          13m
cakephp-example-1-enf42   1/1       Running     0          11m
~~~

3. Edit DeploymentConfig to trigger a new pod
~~~
# oc edit dc cakephp-example
..
rollingParams:
      intervalSeconds: 1
      maxSurge: 25%
      maxUnavailable: 25%
      timeoutSeconds: 10        <====( changed )
      updatePeriodSeconds: 1
    type: Rolling

  image: 172.30.5.193:5000/test/cakephp-exampl@sha256:8fee025629bb708d2a952f5de433387e5ec27c546b1ec0e554fe91e45a630051    (delete 'e' of cakephp-example in the url)
..
~~~

4. See one more pod is created but it failed
~~~
# oc get pod
NAME                       READY     STATUS         RESTARTS   AGE
cakephp-example-1-build    0/1       Completed      0          19m
cakephp-example-3-lg231    1/1       Running        0          5m
cakephp-example-5-deploy   0/1       Error          0          18s
~~~

5. Deploy pod with latest version of DC
~~~
# oc deploy cakephp-example --latest
~~~

6. See one more pod is created but it failed again
~~~
# oc get pod
NAME                       READY     STATUS         RESTARTS   AGE
cakephp-example-1-build    0/1       Completed      0          24m
cakephp-example-3-lg231    1/1       Running        0          7m
cakephp-example-5-deploy   0/1       Error          0          3m
cakephp-example-6-deploy   0/1       Error          0          2m
~~~

7. Check RC list
~~~
# oc get rc
NAME                          DESIRED                                      CURRENT       AGE
rc/cakephp-example-1          0                                            0             23m
rc/cakephp-example-2          0                                            0             11m
rc/cakephp-example-3          1                                            1             9m
rc/cakephp-example-4          0                                            0             8m
rc/cakephp-example-5          0                                            0             3m
rc/cakephp-example-6          0                                            0             2m
~~~

**Now, it is ready to test prune deployment resource**

8. Dry run `oadm prune` command
~~~
# oadm prune deployments --orphans --keep-complete=1 --keep-failed=1 --keep-younger-than=1m 
Dry run enabled - no modifications will be made. Add --confirm to remove deployments
NAMESPACE   NAME
test        cakephp-example-1
test        cakephp-example-5
test        cakephp-example-4

~~~
*==> Keep test/cakephp-example-1 (keep-complete), test/cakephp-example-6 (keep-fail)*


9. Execute `oadm prune` in real.
~~~
# oadm prune deployments --orphans --keep-complete=1 --keep-failed=1 --keep-younger-than=1m  --confirm
NAMESPACE   NAME
test        cakephp-example-1
test        cakephp-example-5
test        cakephp-example-4
~~~

10.The other resources related with deployment are also cleaned.
~~~
# oc get pod
NAME                       READY     STATUS      RESTARTS   AGE
cakephp-example-1-build    0/1       Completed   0          29m
cakephp-example-3-lg231    1/1       Running     0          12m
cakephp-example-6-deploy   0/1       Error       0          5m
~~~

## Builds 
This command delete BuildConfig and BC related objects such as Build and Pod.

~~~
oadm prune builds --orphans --keep-complete=5 --keep-failed=1 --keep-younger-than=60m --confirm
~~~

**Description**
- Prune all builds whose build config no longer exists, status is complete, failed, error, or canceled.

- Per build config, keep the last N builds whose status is complete

- Per build config, keep the last N builds whose status is failed, error, or canceled 

- Do not prune any object that is younger than `<duration>` relative to the current time. 

**Example**
~~~
# oc new-project fl

# cat << EOF >Dockerfile 
FROM rhel7.2
RUN ls -al
EOF

# oc new-build --strategy=docker --binary=true --name=build1
    * A Docker build using binary input will be created
      * The resulting image will be pushed to image stream "build1:latest"
      * Use 'start-build --from-dir=DIR|--from-repo=DIR|--from-file=FILE' to trigger a new build
      * WARNING: a binary build was created, you must specify one of --from-dir|--from-file|--from-repo when starting builds

--> Creating resources with label build=build1 ...
    imagestream "build1" created
    buildconfig "build1" created
--> Success

# oc get all
NAME        TYPE                          FROM      LATEST
bc/build1   Docker                        Binary    0
NAME        DOCKER REPO                   TAGS      UPDATED
is/build1   172.30.5.193:5000/fl/build1             

# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-1" started

# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-2" started

# oc get pod
NAME             READY     STATUS      RESTARTS   AGE
build1-1-build   0/1       Completed   0          5m
build1-2-build   0/1       Completed   0          3m

# oc get build
NAME       TYPE      FROM      STATUS     STARTED             DURATION
build1-1   Docker    Binary    Complete   About an hour ago   4s
build1-2   Docker    Binary    Complete   About an hour ago   4s

# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m
Dry run enabled - no modifications will be made. Add --confirm to remove builds
NAMESPACE   NAME
fl          build1-1

===> Will delete fl/build1-1 because it is older than 1min(--keep-younger-than=1m) and there is another complete  build object(--keep-complete=1)
 

# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m --confirm
NAMESPACE   NAME
fl          build1-1


# oc get build
NAME       TYPE      FROM      STATUS     STARTED             DURATION
build1-2   Docker    Binary    Complete   About an hour ago   4s

~~~



## Images
This command delete IS(ImageStream) and IS related objects such as Image, Pod and so on. 

**NOTICES**
- There is **NO** support for pruning from external registries.

- Currently, to prune images you must first [log in to the CLI](https://docs.openshift.com/container-platform/3.3/cli_reference/get_started_cli.html#basic-setup-and-login) as a user with an [access token](https://docs.openshift.com/container-platform/3.3/architecture/additional_concepts/authentication.html#oauth). The user must also have the [cluster role](https://docs.openshift.com/container-platform/3.3/architecture/additional_concepts/authorization.html#roles) **system:image-pruner** or greater

- Pruning images removes data from the integrated registry. For this operation to work properly, ensure your [registry is configured](https://docs.openshift.com/container-platform/3.3/install_config/registry/extended_registry_configuration.html#docker-registry-configuration-reference-storage) with ``**storage:delete:enabled**`` set to **true**. 

~~~
$ oadm prune images --keep-tag-revisions=3 --keep-younger-than=60m --confirm

$ oadm prune images --prune-over-size-limit --confirm
~~~

**Description**
- For each image stream, keep up to at most N image revisions per tag.

- Do not prune any image that is younger than `<duration>` or referenced by any other object relative to the current time. 

- Prune each image that exceeds the smallest https://docs.openshift.com/container-platform/3.3/admin_guide/limits.html#image-limits[limit] defined in the same project. This flag cannot be combined with `--keep-tag-revisions` nor `--keep-younger-than`.

**Example**
~~~
# oc new-project fl

# cat << EOF >Dockerfile 
FROM rhel7.2
RUN ls -al
EOF

# oc new-build --strategy=docker --binary=true --name=build1
    * A Docker build using binary input will be created
      * The resulting image will be pushed to image stream "build1:latest"
      * Use 'start-build --from-dir=DIR|--from-repo=DIR|--from-file=FILE' to trigger a new build
      * WARNING: a binary build was created, you must specify one of --from-dir|--from-file|--from-repo when starting builds

--> Creating resources with label build=build1 ...
    imagestream "build1" created
    buildconfig "build1" created
--> Success

# oc new-build --strategy=docker --binary=true --name=build2
    * A Docker build using binary input will be created
      * The resulting image will be pushed to image stream "build2:latest"
      * Use 'start-build --from-dir=DIR|--from-repo=DIR|--from-file=FILE' to trigger a new build
      * WARNING: a binary build was created, you must specify one of --from-dir|--from-file|--from-repo when starting builds

--> Creating resources with label build=build2 ...
    imagestream "build2" created
    buildconfig "build2" created
--> Success

# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-1" started

# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-2" started

# oc start-build build2 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build2-1" started

# oc get build,pod,is
NAME                TYPE                          FROM        STATUS     STARTED         DURATION
builds/build1-1     Docker                        Binary      Complete   4 minutes ago   3s
builds/build1-2     Docker                        Binary      Complete   4 minutes ago   3s
builds/build2-1     Docker                        Binary      Complete   4 minutes ago   1s
NAME                READY                         STATUS      RESTARTS   AGE
po/build1-1-build   0/1                           Completed   0          4m
po/build1-2-build   0/1                           Completed   0          4m
po/build2-1-build   0/1                           Completed   0          4m
NAME                DOCKER REPO                   TAGS        UPDATED
is/build1           172.30.5.193:5000/fl/build1   latest      4 minutes ago
is/build2           172.30.5.193:5000/fl/build2   latest      4 minutes ago

# oc get image|grep build1
sha256:65a50c95d4dc96eb738e5b29a23dcea86fd681f7debc2e4b40684b0a12046adf   172.30.5.193:5000/fl/build1@sha256:65a50c95d4dc96eb738e5b29a23dcea86fd681f7debc2e4b40684b0a12046adf
sha256:d4856b589ed72138e136fc19119a0d6342512157b2687084ae32ddbfccfe36f9   172.30.5.193:5000/fl/build1@sha256:d4856b589ed72138e136fc19119a0d6342512157b2687084ae32ddbfccfe36f9

# oc get image|grep build2
sha256:49bae8949a38a74f293bafafcc32dbb64ef3427a8aee09a1971c53c76790525b   172.30.5.193:5000/fl/build2@sha256:49bae8949a38a74f293bafafcc32dbb64ef3427a8aee09a1971c53c76790525b

# oadm prune images --keep-tag-revisions=1 --keep-younger-than=1m
Dry run enabled - no modifications will be made. Add --confirm to remove images
Deleting references from image streams to images ...
STREAM      IMAGE                                                                     TAGS
fl/build1   sha256:d4856b589ed72138e136fc19119a0d6342512157b2687084ae32ddbfccfe36f9   latest

Deleting registry repository manifest data ...
REPO        IMAGE
fl/build1   sha256:d4856b589ed72138e136fc19119a0d6342512157b2687084ae32ddbfccfe36f9

Deleting images from server ...
IMAGE
sha256:d4856b589ed72138e136fc19119a0d6342512157b2687084ae32ddbfccfe36f9


==> Will delete fl/build1 because it is generated older than 1 min and there is second revision(fl/build1-2)


# oadm prune images --keep-tag-revisions=1 --keep-younger-than=1m --confirm

# oc get build,pod,is
NAME                TYPE                          FROM        STATUS     STARTED         DURATION
builds/build1-1     Docker                        Binary      Complete   9 minutes ago   3s
builds/build1-2     Docker                        Binary      Complete   9 minutes ago   3s
builds/build2-1     Docker                        Binary      Complete   9 minutes ago   1s
NAME                READY                         STATUS      RESTARTS   AGE
po/build1-1-build   0/1                           Completed   0          9m
po/build1-2-build   0/1                           Completed   0          9m
po/build2-1-build   0/1                           Completed   0          9m
NAME                DOCKER REPO                   TAGS        UPDATED
is/build1           172.30.5.193:5000/fl/build1   latest      9 minutes ago
is/build2           172.30.5.193:5000/fl/build2   latest      9 minutes ago

# oc get image|grep build1
sha256:65a50c95d4dc96eb738e5b29a23dcea86fd681f7debc2e4b40684b0a12046adf   172.30.5.193:5000/fl/build1@sha256:65a50c95d4dc96eb738e5b29a23dcea86fd681f7debc2e4b40684b0a12046adf

==> Only image is deleted.

# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m
Dry run enabled - no modifications will be made. Add --confirm to remove builds
NAMESPACE   NAME
fl          build1-1

# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m --confirm
NAMESPACE   NAME
fl          build1-1

# oc get build,pod,is
NAME                TYPE                          FROM        STATUS     STARTED          DURATION
builds/build1-2     Docker                        Binary      Complete   11 minutes ago   3s
builds/build2-1     Docker                        Binary      Complete   11 minutes ago   1s
NAME                READY                         STATUS      RESTARTS   AGE
po/build1-2-build   0/1                           Completed   0          11m
po/build2-1-build   0/1                           Completed   0          11m
NAME                DOCKER REPO                   TAGS        UPDATED
is/build1           172.30.5.193:5000/fl/build1   latest      11 minutes ago
is/build2           172.30.5.193:5000/fl/build2   latest      11 minutes ago

==>  builds,pod and is are deleted now
~~~


## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/pruning_resources.html
