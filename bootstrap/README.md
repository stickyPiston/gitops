```sh
helm upgrade --install argocd argo/argo-cd -n argocd --create-namespace -f ./argocd.yaml --wait
helm upgrade --install root argo/argocd-apps -n argocd -f ./root-app.yaml
```