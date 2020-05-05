**Google Cloud Platform (GCP)**  
---

Instructions for launching a slurm cluster on GCP [[LINK]](https://cloud.google.com/solutions/deploying-slurm-cluster-compute-engine)

1) Clone the appropriate github code from the google [cloud shell](https://cloud.google.com/shell)
```
git clone https://github.com/SchedMD/slurm-gcp.git

ls -l
drwxr-xr-x 6 tkind tkind   4096 May  5 13:15 slurm-gcp
```

2) Define configurations for the SLURM deployment
```
# a unique name for your cluster deployment.
export CLUSTER_DEPLOY_NAME="cluster-deployment-name"

# a unique name for your cluster.
export CLUSTER_NAME="cluster-name"

# the region where you deploy the cluster
export CLUSTER_REGION="cluster-region"

#  the zone where you deploy the cluster.
export CLUSTER_ZONE="cluster-zone"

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
