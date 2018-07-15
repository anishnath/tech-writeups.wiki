# kubernetes  Dashboard
Dashboard is a web-based Kubernetes user interface. You can use Dashboard to deploy containerized applications to a Kubernetes cluster, troubleshoot your containerized application, and manage the cluster itself along with its attendant resources. These are the required steps to to bring up the kubernetes  Dashboard

`export KUBECONFIG=/etc/kubernetes/admin.conf`

```
[root@kube-master ~] kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/master/src/deploy/recommended/kubernetes-dashboard.yaml
```
**The output**
```
secret/kubernetes-dashboard-certs created
serviceaccount/kubernetes-dashboard created
role.rbac.authorization.k8s.io/kubernetes-dashboard-minimal created
rolebinding.rbac.authorization.k8s.io/kubernetes-dashboard-minimal created
deployment.apps/kubernetes-dashboard created
service/kubernetes-dashboard created
```

Once the Dashboard is created verify the **svc/deployments** are up and running 

### Verify Dashboard Service is running 
```
root@kube-master ~]kubectl get services -n kube-system
NAME                   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)         AGE
kube-dns               ClusterIP   10.96.0.10     <none>        53/UDP,53/TCP   1m
kubernetes-dashboard   ClusterIP   10.101.22.21   <none>        443/TCP         8s
```

### Describe the Kubernetes Dashboard 
```
[root@kube-master kubeadm-ansible]# kubectl describe svc/kubernetes-dashboard -n kube-system
```

### Verify the kubernetes-dashboard pods is up and running 
```
[root@kube-master ~]# kubectl get pods --all-namespaces
NAMESPACE     NAME                                   READY     STATUS    RESTARTS   AGE
kube-system   kubernetes-dashboard-6948bdb78-76686   1/1       Running   0          7m
```

You can grant full admin privileges to Dashboard's Service Account by creating below ClusterRoleBinding. Copy the YAML file based on chosen installation method and save as, i.e. dashboard-admin.yaml. Use kubectl create -f dashboard-admin.yaml to deploy it. Afterwards you can use Skip option on login page to access Dashboard.

```
root@kube-master:/home/ansible# cat dashboard-admin.yaml
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-dashboard
  labels:
    k8s-app: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
```
```
root@kube-master:/home/ansible# kubectl create -f dashboard-admin.yaml
clusterrolebinding.rbac.authorization.k8s.io/kubernetes-dashboard created
```

## Kubernetes Dashbaord Access 

Set the proxy 

`kubectl proxy --address 0.0.0.0 --accept-hosts '.*'`

Acess the Kubernetes dashboard 

`http://<IP>:<PORT>/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/login`

## Delete Kubernetes dashboard Servcie 

check from where the service needs to be deleted `daemonsets,replicasets,services,deployments,pods,rc --all`
```
kubectl delete replicasets/kubernetes-dashboard -n kube-system
kubectl delete svc/kubernetes-dashboard -n kube-system
kubectl delete deployments/kubernetes-dashboard -n kube-system
kubectl -n kube-system delete $(kubectl -n kube-system get pod -o name | grep dashboard)
```
## Edit Kubernetes dashboard Service 
```
kubectl edit svc/kubernetes-dashboard -n kube-system
```

Login URL 

```
http://localhost:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/login
```

```
 kubectl get secret -n kube-system | grep k8sadmin | cut -d " " -f1 | xargs -n 1 | xargs kubectl get secret  -o 'jsonpath={.data.token}' -n kube-system | base64 --decode
```

Generated Token 
```
eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlLXN5c3RlbSIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJrOHNhZG1pbi10b2tlbi1zZmh3MiIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJrOHNhZG1pbiIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50LnVpZCI6IjZjYjgwNjk3LTg4MWUtMTFlOC04NTk2LWZhMTYzZWU3MzM2MCIsInN1YiI6InN5c3RlbTpzZXJ2aWNlYWNjb3VudDprdWJlLXN5c3RlbTprOHNhZG1pbiJ9.uOX-gJ_SirqBhrt3PW6MvDXi9NQA7ZQA45-cPjoqmDvCq9Z3jrfctCfMT9DxRqD04oyZFB2C2LHGNWFN5kFjVUleaXfiTdRZ3Mp1-Jjv7ujEvkTxFCPTYjH_NUkwsPBm5dBx-2H2L4rY0YtNwVDBIxXl3LAoSTbfLpqgLBzn7e1SBg2LTHCJIWckqL51HbHgX6-NAb9tvNA4ejMtJEUseg-G7WbRjT3D3woNlfiuzjM2O0FyXKbamik7DAnfcPPP-WNndNWAkxbWQGKDCbENNh4cXiJRKyy7HLqqD5MgN5adXwWWl0lQOvLKsoAvIZLVPTO_VGX_ySktDbwYLFXSoQ
```