# Prometheus To Azure Monitor
A Service to export queryable Prometheus Metrics to Azure Monitor for aggregation, persistence, and alerting.

[Sample Jackson exposed Prometheus Metrics.](http://52.158.233.156/api/actuator/prometheus)

## Fabrikate Deployment:
References for deploying through [Fabrikate](https://github.com/microsoft/fabrikate):

* [Helm chart](https://github.com/mtarng/prometheus-to-azure-monitor)
* [Sample Fabrikate HLD](https://github.com/mtarng/prom2azure-hld)
  * Modify [/config/common.yaml](https://github.com/mtarng/prom2azure-hld/blob/master/config/common.yaml) to change prometheus queries.
  * Modify [/config/prod.yaml](https://github.com/mtarng/prom2azure-hld/blob/master/config/prod.yaml) or whichever env component to add service principal auth components needed to write to Azure Metrics. (requirements listed below)
* [OSS Repository for source code](https://github.com/microsoft/prometheus-to-azure-monitor)

## Example Service:
### [Prometheus Exporter for Azure Monitor](https://csefy19.visualstudio.com/CSE-ART-Escalations/_git/CSE-ART-Escalations?path=%2FInsideSales%2FREADME.md&version=GBmaster)
A solution built for a customer (Inside Sales) by Devdatta Waghdhare and Vinicius Souza. Permission has been given to open source this into a generic service/library. We need to look into steps needed to audit this first. Where can we find resources for this? Are there other tools?:
* **https://docs.opensource.microsoft.com/tools/cg.html**
* https://docs.opensource.microsoft.com/
* **https://opensource.microsoft.com/resources/release**
* https://opensource.microsoft.com/ 
* https://microsoft.sharepoint.com/teams/msopensource/Pages/default.aspx
* https://cloudblogs.microsoft.com/opensource/
* https://docs.opensource.microsoft.com/
* https://microsoft.sharepoint.com/teams/OpenSourceMicrosoft
* [Adjacent Teams discussion](https://teams.microsoft.com/l/message/19:900036777f76488d8492373309dd4642@thread.skype/1551443237924?tenantId=72f988bf-86f1-41af-91ab-2d7cd011db47&groupId=b8a00908-737f-42a5-848c-19213120688e&parentMessageId=1551443237924&teamName=CSE%20FTE%20FY19&channelName=General&createdTime=1551443237924)
	

### Steps to deploy this service to a cluster with Prometheus running:
* Requirements:
  * Active configured Prometheus Service
  * Azure RBAC role with `Contributor` and `Monitoring Metrics Publisher` roles for targeted Resource(eg. AzureCluster)
* Steps:
  * Configure Prometheus URL, custom metric namespace and queried metrics in [values.yaml](https://csefy19.visualstudio.com/CSE-ART-Escalations/_git/CSE-ART-Escalations?path=%2FInsideSales%2FPrometheusToAzureMonitor%2Fcharts%2Fpromazuremonitor%2Fvalues.yaml&version=GBmaster&line=22&lineStyle=plain&lineEnd=37&lineStartColumn=9&lineEndColumn=12) and cronjob schedule.
  * In `deployment` directory, deploy via script: `sh install_helm_chart.sh -a <AzureResourceID> -b <AzureADClientID> -c <AzureADClientSecret> -d <AzureADTenantID> -e <AzureMonitorRegion> -f <tag> -g <AksNamespace> -h <PromToAzureMonitorCMD> -i <RepoImageName> -n <ChartName> -m <helmLog:Boolean> -o <deleteBeforeUpdate:Boolean>` where: 
    * `<AzureResourceID>`
      * Full resource ID
        * `az aks show --resource-group <resource group> --name <cluster name> --query "id" --output table`
      * `/subscriptions/<SubscriptionID>/resourcegroups/<resourcegroup>/providers/Microsoft.ContainerService/managedClusters/<ClusterName>`
    * `<AzureADClientID>`
      * Azure AD Application ID of RBAC role
      * `<ApplicationID>`
    * `<AzureADClientSecret>`
      * Azure AD Application Key
        * Settings -> Keys -> Create password/key and get value
      * `<password key value string>`
    * `<AzureADTenantID>`
      * Aka Directory ID
        * In portal: Azure Active Directory -> Properties -> Directory ID
      * `<DirectoryID>`
    * `<AzureMonitorRegion>`
      * Region where the resource exists. [Must be a Azure Monitor supported region](#supported-regions)
      * eg. `westus2`
    * `<tag>`
      * Docker image tag name
      * eg. `v0.1`
    * `<AksNamespace>`
      * Kubernetes Name space for this service
      * eg. `prom2azure`
    * `<PromToAzureMonitorCMD>`
      * Command to run with cron job
      * ie. `pull` or `push`
    * `<RepoImageName>`
      * Docker/Azure container repository and image name
      * eg. `mtarng/prom2azure`
    * `<ChartName>`
      * Helm chart name
      * eg. `prom2azurechart `
    * `<helmLog:Boolean>`
      * Helm install debug dry-run
      * ie. `true` or `false`
    * `<deleteBeforeUpdate:Boolean>`
      * Helm delete before update
      * ie. `true` or `false`

### Troubleshooting
If the docker image is unable to be built or run, try adding this to the Dockerfile:

`RUN mkdir /lib64 && ln -s /lib/libc.musl-x86_64.so.1 /lib64/ld-linux-x86-64.so.2`

## Prometheus
* [Querying Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
* [Querying Examples](https://prometheus.io/docs/prometheus/latest/querying/examples/)

## Azure Monitor
[Custom Metrics in Azure Monitor](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/metrics-custom-overview)

### Current limitations as defined by Documentation

[Identified bug that prevents query/metric names with commas](https://dev.azure.com/csefy19/CSE%20Feedback/_workitems/edit/207419)

##### [REST API Documentation](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/metrics-store-custom-rest-api)

##### [Supported Regions](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/metrics-custom-overview#supported-regions)

##### [Quotas and Limits](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/metrics-custom-overview#quotas-and-limits)
| Category                                 | Limit  |
| ---                                      | ---    |
| Active time series/subscriptions/region* | 50,000 |
| Dimension keys per metric                |    10  |
| String length for metric namespaces, metric names, dimension keys, and dimension values | 256 characters |

**An active time series is defined as any unique combination of metric, dimension key, or dimension value that has had metric values published in the past 12 hours.*

Data is limited at 1 minute intervals.

Alerting via Azure Monitor may take up to 1.5 minutes.

##### [Custom Metrics](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/metrics-custom-overview)
> Azure Monitor stores all metrics at one-minute granularity intervals.

[Azure Monitor Rest API](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/rest-api-walkthrough)

[Azure Monitor Rest API Reference](https://docs.microsoft.com/en-us/rest/api/monitor/)


[Azure Keyvault](https://docs.microsoft.com/en-us/azure/key-vault/quick-create-cli)

[Kubernetes-KeyVault-FlexVolume](https://github.com/Azure/kubernetes-keyvault-flexvol#option-1---service-principal)
