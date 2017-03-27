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

3. Edit DeploymentConfig to make new pod fail
~~~
# oc edit dc cakephp-example
..
rollingParams:
      intervalSeconds: 1
      maxSurge: 25%
      maxUnavailable: 25%
      timeoutSeconds: 1        <====( changed )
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

## Reference
- https://docs.openshift.com/container-platform/3.3/admin_guide/pruning_resources.html#pruning-deployments
