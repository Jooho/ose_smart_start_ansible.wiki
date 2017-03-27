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
