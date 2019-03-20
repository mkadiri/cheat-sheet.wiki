### exec on to container on namespace
kubectl exec -ti --namespace=mkadiri mysql-0 bash

### exec mysql command on container
kubectl exec --namespace=mkadiri -ti mysql-0 mysql <<< "show tables;"

### run commands on container
kubectl exec --namespace=mkadiri -ti $MKADIRI_MASTER_CONTAINER -- bash -c "echo 'hello world'"

### backup database on mysql container
kubectl exec --namespace=mkadiri -ti mysql-0 -- bash -c "mysql -u root --password=root my-db < ~/my-db.sql" 

### list clusters
kubectl config get-contexts

### list pods on a namespace
kubectl get pods --context="aws1-test" --namespace="mkadiri"

### view all of the containers in this pod.
kubectl describe pod/quidco-web-app-84dbf4f4f9-rc4c5 -n mkadiri

### view logs of a container
kubectl --namespace=staging logs -f search-6db7577d85-hd4mx