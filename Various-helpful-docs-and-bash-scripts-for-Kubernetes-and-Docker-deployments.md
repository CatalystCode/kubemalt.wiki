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

```

## Connecting to a Private Container Registry
