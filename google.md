**Google Cloud Platform (GCP)**  
---

Instructions for launching a slurm cluster on GCP [[LINK]](https://cloud.google.com/solutions/deploying-slurm-cluster-compute-engine)

1) Clone the appropriate github code from the google [cloud shell](https://cloud.google.com/shell)
```
git clone https://github.com/SchedMD/slurm-gcp.git

>ls -l
>drwxr-xr-x 6 tkind tkind   4096 May  5 13:15 slurm-gcp
```

2) Define configurations for the SLURM deployment. Zones are important in terms of price and also availability of services. Not all zones have all available computational capacity. California has higher energy prices and is therefore more expensive on a daily basis. Recommendations for the US are us-central1-a, us-central1-b. Check [zones](https://cloud.google.com/compute/docs/regions-zones)
```
# a unique name for your cluster deployment, ie "small-deployment"
export CLUSTER_DEPLOY_NAME="may-deployment"

# a unique name for your cluster, ie "small-cluster"
export CLUSTER_NAME="small-cluster"

# the region where you deploy the cluster, ie "us-central1"
export CLUSTER_REGION="us-central1"

#  the zone where you deploy the cluster, ie "a", "b", "c"
export CLUSTER_ZONE="b"
```

Switch to slurm-gcp and copy the YAML configuration file
```
cd slurm-gcp
cp slurm-cluster.yaml ${CLUSTER_DEPLOY_NAME}.yaml

>ls
>CONTRIBUTING.md  etc  LICENSE  may-deployment.yaml  README.md  
>scripts  slurm-cluster.yaml  slurm.jinja  slurm.jinja.schema  tf
```



---

**Links:**  
[GCP Showcase](https://cloud.google.com/blog/products/gcp/guest-post-using-gcp-for-massive-drug-discovery-virtual-screening) - Drug virtual screening with 16,000 CPU cores

**Slurm on Google Cloud**  
[Google Code Labs](https://codelabs.developers.google.com/codelabs/hpc-slurm-on-gcp/#0) - Deploy an Auto-Scaling HPC Cluster with Slurm  
[Google Code Labs](https://codelabs.developers.google.com/codelabs/hpc-slurm-federated-on-gcp/#0) - Building Federated HPC Clusters with Slurm  
[Easy SLurm on GCP](https://cloud.google.com/blog/products/gcp/easy-hpc-clusters-on-gcp-with-slurm) - GCP SLURM deployment blog post  
[ShedMD GCP](https://github.com/SchedMD/slurm-gcp) - The developer of SLURM for GCP on Github  
[SLURM GCP](https://groups.google.com/forum/#!forum/google-cloud-slurm-discuss) - Discussion of SLURM on Google Cloud  
[Fluid Dynamics Slurm](https://console.cloud.google.com/marketplace/details/fluid-cluster-ops/fluid-slurm-gcp) - Fluid Dynamics supported SLURM deployment on GCP  
[CloudyCluster](https://console.cloud.google.com/marketplace/details/omnibond/cloudycluster) - System for deployment of millions of CPU cores on the Google Cloud  
[CloudyCluster Guide](http://docs.gcp.cloudycluster.com/gcp-quickstart-deployment-guide/) - Deployment guide for Omnibond CloudyCluster  

**Videos:**  
[]() - NA
