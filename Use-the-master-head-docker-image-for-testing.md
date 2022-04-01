### Use the master-head docker image for testing
> :warning: The master-head version can only be used for testing. Please use the latest release version in production.

```bash
docker pull rancher/terraform-provider-harvester:master-head-amd64
docker rm -f terraform-provider-harvester-master-head
docker run -itd --name terraform-provider-harvester-master-head rancher/terraform-provider-harvester:master-head-amd64 bash
docker cp ~/.kube/config terraform-provider-harvester-master-head:/tmp/kubeconfig
docker exec -it terraform-provider-harvester-master-head bash
```

In the container `terraform-provider-harvester-master-head`, copy and paste this code into your Terraform configuration. Then, run `terraform init` to initialize it.
```hcl
terraform {
  required_providers {
    harvester = {
      source = "harvester/harvester"
      version = "0.0.0-master"
    }
  }
}

provider "harvester" {
  kubeconfig = "/tmp/kubeconfig"
}
```