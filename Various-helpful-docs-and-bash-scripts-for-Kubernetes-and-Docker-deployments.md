# Various helpful docs and bash scripts for Kubernetes and Docker deployments
## Kube Context and Namespace Tool
[Kubectx](https://github.com/ahmetb/kubectx)

[Cli Fuzzy Finder](https://github.com/junegunn/fzf)

## Azure CLI
[Creating an AKS Cluster](https://docs.microsoft.com/en-us/azure/aks/kubernetes-walkthrough#create-aks-cluster)

Samples:

```
az aks create --resource-group <resource-group> --name <aks-cluster-name> --node-count 1 --service-principal <service-principal-guid> --client-secret <secret-guid> --generate-ssh-keys

az aks get-credentials --resource-group <resource-group> --name <aks-cluster-name>
```

## Kubectl
[Kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

[Kubectl Overview](https://kubernetes.io/docs/reference/kubectl/overview/)

[Kubectl References and Commands](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)

Useful commands:

```
alias k='kubectl'

k config view

k get services

k describe pod <pod-name-or-prefix>

k logs <pod-name>

k port-forward <pod-name> 8080:8080

k apply -f deployment.yaml

k delete -f deployment.yaml

k exec -it <pod-name> -- sh

k port-forward -n prometheus svc/prometheus-server 9090:80

k port-forward -n grafana svc/grafana 3000:80

k get secret -n grafana grafana -o yaml

echo '<encoded byte64 str>' | base64 --decode
```

## Connecting to a Private Container Registry
[Azure Container Registry Documentation](https://docs.microsoft.com/en-us/azure/container-registry/)

[Create through Azure Cli](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-azure-cli)

[Create through Azure Portal](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal)

```

kubectl create secret docker-registry <regcred-name> --docker-server=<repository-url> --docker-username <rbac-appId> --docker-password <rbac-password>

kubectl get secret <regcred-name> --output="jsonpath={.data.\.dockerconfigjson}" | base64 --decode

kubectl get secret <regcred-name> --output=yaml

```

## Fabrikate Deployment Commands
Get latest release version [here.](https://github.com/Microsoft/fabrikate/releases)

```
bash
FAB_VER=0.3.0
```
Clone the Cloud Native Fabrikate stack
```
git clone https://github.com/timfpark/fabrikate-cloud-native/
cd fabrikate-cloud-native
```
Download Fabrikate (assuming you are using MacOS and need a Darwin release)
```
curl https://github.com/Microsoft/fabrikate/releases/download/${FAB_VER}/fab-v${FAB_VER}-darwin-amd64.zip -Lo fab.zip
unzip fab.zip
rm fab.zip
```
Add incubator repository to helm
```
helm repo add incubator https://kubernetes-charts-incubator.storage.googleapis.com/
```
Generate k8s resources; neither command will actually install anything to your cluster
```
./fab install
./fab generate prod --no-validation
```
Apply the generate resources definitions
You may encounter the following errors when applying the diff:

`Error from server (NotFound): error when creating "elasticsearch-fluentd-kibana/elasticsearch-curator.yaml": namespaces "elasticsearch" not found`

`Error from server (NotFound): error when creating "prometheus-grafana/grafana.yaml": namespaces "grafana" not found`
These are caused due to the cluster not creating the namespaces in time before creating resources in them.
`kubectl apply` is an idempotent function, so it is safe to retry the command below to try and redeploy after a few seconds.
```
cd generated/prod
kubectl apply --recursive -f .
```
## Misc Docs and Links
### Kubernetes
- [Managing Computing Resources](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/)
- [Assign Memory Resources](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)
- [Using a private repository](https://kubernetes.io/docs/concepts/containers/images/#using-a-private-registry)
- [Kubernetes - Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes - Distribute Credentials Securely Using Secrets](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/)
- [Annotations](https://www.weave.works/docs/cloud/latest/tasks/monitor/configuration-k8s/)

### Prometheus and Grafana
- [Spring Boot and Grafana](https://dzone.com/articles/monitoring-using-spring-boot-2-prometheus-and-graf)
- [Spring Boot and Grafana 2](https://dzone.com/articles/monitoring-using-spring-boot-20-prometheus-and-gra)
- [Grafana Dashboards](https://prometheus.io/docs/visualization/grafana/)

### Jaeger/Tracing
- [Java - configiguration via environment variables](https://github.com/jaegertracing/jaeger-client-java/tree/master/jaeger-core )
- [Jaeger - ports and protocols](https://www.jaegertracing.io/docs/1.6/getting-started/#all-in-one-docker-image)
- [Jaeger help](https://medium.com/jaegertracing/help-something-is-wrong-with-my-jaeger-installation-68874395a7a6)
- [Using OpenTracing with Jaeger to collect Application Metrics in Kubernetes](https://developers.redhat.com/blog/2017/07/10/using-opentracing-with-jaeger-to-collect-application-metrics-in-kubernetes/)
- [Distributed Tracing with Java “MicroDonuts”, Kubernetes and the Ambassador API Gateway](https://blog.getambassador.io/distributed-tracing-with-java-microdonuts-kubernetes-and-the-ambassador-api-gateway-ace15b62a89e)

### Remote Debugging
- [Java Remote Debug for Applications Running in Kubernetes](http://blog.christianposta.com/kubernetes/java-remote-debug-for-applications-running-in-kubernetes/)
- [Remote debugging Spring Boot on Kubernetes](https://itnext.io/remote-debugging-spring-boot-on-kubernetes-a5f96a40e5c0)
- [How to Remotely Debug Application Running on Tomcat From Within Intellij IDEA](https://blog.trifork.com/2014/07/14/how-to-remotely-debug-application-running-on-tomcat-from-within-intellij-idea/)

