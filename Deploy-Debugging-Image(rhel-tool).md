## Description
When administrator find a pod suddenly can not resolve host name or can not access to somewhere. In this case, admin want to test something inside pod but it is almost impossible because official images does not have debugging command like dig. In order to test properly, admin should create their own image which install debugging packages.

However, there is already a useful debugging image from Red Hat.(rhel-tool)

### How to deploy rhel-tool image
~~~
$ oc run rheltest --image=registry.access.redhat.com/rhel7/rhel-tools --restart=Never --attach -i --tty
~~~
Note: when you finish to use this pod, you need to delete the pod manually.
~~~
$ oc delete pod rhel-tools
~~~