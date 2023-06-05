```bash
# build a dev image and exec to the container
./setup-test-env.sh ~/.kube/config

# terraform init (in the tf container)
alias tf="terraform"
tf init
```