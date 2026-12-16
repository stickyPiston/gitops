```sh
# Preparation
kubectl create ns argocd
kubectl create secret generic bw-auth-token -n argocd --from-literal=token='<bw-secrets-token>'

# Set up argocd and load the root project into it
helmfile apply --skip-diff-on-install
```