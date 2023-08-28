### Helm
```bash
SEARCH=__name__
helm  list  -A  |  grep  "${SEARCH}"
```
The order matters, so try each one till an uninstall succeeds.
```bash
helm  uninstall  -n __namespace__   __release_name__  --no-hooks
```

### Resources
#### Check if anything is left behind
```bash
SEARCH=__name__
kubectl  get  -A  all,ingress,clusterrolebinding,clusterrole,customresourcedefinition,mutatingwebhookconfigurations,validatingwebhookconfigurations,apiservice,namespace,configmaps  |  grep  "${SEARCH}"
```
#### Delete resources
```bash
SEARCH=__name__
kubectl  get  -A  all,ingress,clusterrolebinding,clusterrole,customresourcedefinition,mutatingwebhookconfigurations,validatingwebhookconfigurations,apiservice,namespace,configmaps  -o name  |  grep "${SEARCH}"  |  xargs -n1 -t  kubectl patch -p '{"metadata":{"finalizers":null},"spec":{"finalizers":null}}' --type=merge
kubectl  get  -A  all,ingress,clusterrolebinding,clusterrole,customresourcedefinition,mutatingwebhookconfigurations,validatingwebhookconfigurations,apiservice,namespace,configmaps  -o name  |  grep "${SEARCH}"  |  xargs  -t  kubectl delete --force
```

### API Resources
#### List custom API resources
```bash
SEARCH=__name__
kubectl  api-resources  | grep  -i  "${SEARCH}"
```
#### Find resources using custom API resource
``` bash
SEARCH=__name__

kubectl  get  -A  \
  $(kubectl api-resources  -o name | grep  -i  "${SEARCH}" | paste -sd "," -)
```
#### Delete resources using custom API resource
```bash
SEARCH=__name__

kubectl  get  -A  \
  $(kubectl api-resources  -o name | grep  -i  "${SEARCH}" | paste -sd "," -) \
  --no-headers -o custom-columns=NS:.metadata.namespace,KIND:.kind,NAME:.metadata.name \
  | awk '{print "kubectl delete -n ",$1,$2,$3}' | eval
```

### Known fixes
Rancher Monitoring
```
kubectl delete apiservices  v1beta1.custom.metrics.k8s.io
```