### Build and Install The Provider Manually

> :warning: The master version needs to be compiled and installed manually and can only be used for testing. Please use the latest release version in production.

#### 1. Build the provider

Clone repository

```bash
git clone git@github.com:harvester/terraform-provider-harvester
```

Enter the provider directory and build the provider

This will build the provider and put the provider binary in `./bin`.

```bash
cd terraform-provider-harvester
make
```

#### 2. Install the provider
The expected location for the Harvester provider for that target platform within one of the local search directories would be like the following:
```bash
<location for locally-installed providers>/registry.terraform.io/harvester/harvester/<version>/<arch>/terraform-provider-harvester_v<version>
```

The default location for locally-installed providers is one of the following, depending on which operating system you are running Terraform under:
* Windows: %APPDATA%\terraform.d\plugins
* All other systems: ~/.terraform.d/plugins

Place the provider into the plugins directory, for example:
```bash
version=0.0.0-master
arch=linux_amd64
terraform_harvester_provider_bin=./bin/terraform-provider-harvester
terraform_harvester_providers_dir="${HOME}/.terraform.d/plugins/registry.terraform.io/harvester/harvester"
terraform_harvester_provider_dir="${terraform_harvester_providers_dir}/${version}/${arch}/"
mkdir -p "${terraform_harvester_provider_dir}"
cp ${terraform_harvester_provider_bin} "${terraform_harvester_provider_dir}/terraform-provider-harvester_v${version}"
```

After placing it into your plugins directory, copy and paste this code into your Terraform configuration. Then, run `terraform init` to initialize it.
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
  # Configuration options
}
```

If you want to switch back to the Harvester provider from registry.terraform.io after testing, you need to delete the local build manually via:
```bash
terraform_harvester_providers_dir="${HOME}/.terraform.d/plugins/registry.terraform.io/harvester/harvester"
rm -r ${terraform_harvester_providers_dir}
```
Otherwise, you will get an error: "Failed to query available provider packages".