# Various helpful docs and bash scripts for Kubernetes and Docker deployments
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

