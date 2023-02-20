```bash

# build binary
CGO_ENABLED=0 go build -mod=vendor -o bin/terraform-provider-harvester .

# build dev image
TAG=dev make package

# create tf container
unset REPO
docker rm -f tf
docker run -itd --name tf rancher/terraform-provider-harvester:dev bash

# copy kubeconfig to the tf container
docker cp ~/.kube/config tf:/tmp/kubeconfig

# exec to the tf container
docker exec -it tf bash

# terraform init (in the tf container)
alias tf="terraform"
cat >provider.tf <<EOF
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
EOF
tf init
```