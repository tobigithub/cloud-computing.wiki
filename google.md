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

3) Switch to slurm-gcp and copy the YAML configuration file to a new file (may-deployment.yaml)
```
cd slurm-gcp
cp slurm-cluster.yaml ${CLUSTER_DEPLOY_NAME}.yaml

>ls
>CONTRIBUTING.md  etc  LICENSE  may-deployment.yaml  README.md  
>scripts  slurm-cluster.yaml  slurm.jinja  slurm.jinja.schema  tf
```

4) Check the quotas in the google cloud terminal, for example  with a limit of 10 high-memory-nodes, one can not exceed the limit unless a quota increase is requested. Depending on the account details or limits in the specific region this might be declined. 
```
# us-central1	a, b, c, f	Council Bluffs, Iowa, USA
# us-east1	b, c, d	Moncks Corner, South Carolina, USA
# us-east4	a, b, c	Ashburn, Northern Virginia, USA
# us-west1	a, b, c	The Dalles, Oregon, USA
# us-west2	a, b, c	Los Angeles, California, USA
# us-west3	a, b, c	Salt Lake City, Utah, USA
# us-west4	a, b, c	Las Vegas, Nevada, USA

# output current quotas to the console
gcloud compute regions describe us-central1

# save current quotas for regions of interest in date stamped file
gcloud compute regions describe us-west1 > us-west1-may5-2020.txt
gcloud compute regions describe us-central1 > us-central1-may5-2020.txt
``` 


5) Edit the new YAML file (here may-deployment.yaml) for the environment. The types are defined in the file slurm.jinja.schema. For price savings and definitions check the preemptible instance guide [[LINK]](https://cloud.google.com/compute/docs/instances/preemptible)


````
````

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
