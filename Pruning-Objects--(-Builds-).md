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

### Example

Description: It will create 2 builds using Dockerfile and try to prune old builds.

1. Create new project  &  temp dir
~~~
# oc new-project fl
# mkdir test; cd test
~~~

2. Create test dockerfile
~~~
# cat << EOF >Dockerfile 
FROM rhel7.2
RUN ls -al
EOF
~~~

3. Create buildConfig
~~~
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
~~~

4. Build source
~~~
# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-1" started
~~~

5. Build source again
~~~
# oc start-build build1 --from-dir=.
Uploading directory "." as binary input for the build ...
build "build1-2" started
~~~

6. See there are 2 build pods and build objects
~~~
# oc get pod
NAME             READY     STATUS      RESTARTS   AGE
build1-1-build   0/1       Completed   0          5m
build1-2-build   0/1       Completed   0          3m

# oc get build
NAME       TYPE      FROM      STATUS     STARTED             DURATION
build1-1   Docker    Binary    Complete   About an hour ago   4s
build1-2   Docker    Binary    Complete   About an hour ago   4s
~~~

7. (Dry-Run) Try to prune build object except the last complete build object.
~~~
# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m
Dry run enabled - no modifications will be made. Add --confirm to remove builds
NAMESPACE   NAME
fl          build1-1
~~~
**===> Will delete fl/build1-1 because it is older than 1min(--keep-younger-than=1m) and there is another complete  build object(--keep-complete=1)**
 
8. Delete objects in real.
~~~
# oadm prune builds --orphans --keep-complete=1 --keep-younger-than=1m --confirm
NAMESPACE   NAME
fl          build1-1


# oc get build
NAME       TYPE      FROM      STATUS     STARTED             DURATION
build1-2   Docker    Binary    Complete   About an hour ago   4s
~~~


## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/pruning_resources.html#pruning-builds
