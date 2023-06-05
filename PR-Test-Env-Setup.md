```bash
# build dev image
./setup-test-env.sh ~/.kube/config

# terraform init (in the tf container)
alias tf="terraform"
tf init
```