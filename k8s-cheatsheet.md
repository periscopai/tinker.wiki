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
