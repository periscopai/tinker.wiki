# Setting default name space.

```
$ kubectl get namespace # Check if the namespace exists
NAME                 STATUS   AGE
kube-system          Active   31d
kube-public          Active   31d
kube-node-lease      Active   31d
default              Active   31d
istio-system         Active   31d
container-registry   Active   31d
laurent              Active   18h
$ kubectl create namespace laurent # create it otherwise
$ kubectl config set-context --current --namespace=laurent # set the default
```

## The config sub command

It appears to be possible to manage multiple k8s clusters using the k8s command. 

```
$ kubectl config get-contexts
CURRENT   NAME       CLUSTER            AUTHINFO   NAMESPACE
*         microk8s   microk8s-cluster   admin      default
```
The ``--current`` refers to the current cluster which is highlighted with ``*`` in the printout above. 
You can also use the config name instead of current. 

For instance, this is equivalent to the command issued above. 
```
$ kubectl config set-context microk8s --namespace=laurent 
Context "microk8s" modified.
$ kubectl config get-contexts                                
CURRENT   NAME       CLUSTER            AUTHINFO   NAMESPACE
*         microk8s   microk8s-cluster   admin      laurent
```
