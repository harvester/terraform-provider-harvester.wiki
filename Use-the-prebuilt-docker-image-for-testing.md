### Use the prebuilt docker image for testing
> :warning: The docker image can only be used for testing. Please use the latest release version in production.

```bash
BRANCH=master
docker pull rancher/terraform-provider-harvester:${BRANCH}-head-amd64
docker rm -f terraform-provider-harvester-${BRANCH}-head
docker run -itd --name terraform-provider-harvester-${BRANCH}-head rancher/terraform-provider-harvester:${BRANCH}-head-amd64 bash
docker cp ~/.kube/config terraform-provider-harvester-${BRANCH}-head:/tmp/kubeconfig
docker exec -it terraform-provider-harvester-${BRANCH}-head bash
```

In the container `terraform-provider-harvester-${BRANCH}-head`, copy and paste this code into your Terraform configuration. Then, run `terraform init` to initialize it.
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