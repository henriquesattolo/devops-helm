# devops-helm 🎡

Deploy de aplicação no Kubernetes usando Helm Charts.

## Stack

- **Helm** — gerenciador de pacotes Kubernetes
- **kind** — cluster Kubernetes local leve
- **Docker** — imagem da aplicação

## Como executar

```bash
# Criar cluster
kind create cluster --name devops

# Instalar o chart
helm install devops-app charts/devops-app --kubeconfig ~/.kube/config

# Verificar pods
kubectl get pods

# Acessar aplicação
export NODE_PORT=$(kubectl get --namespace default -o jsonpath="{.spec.ports[0].nodePort}" services devops-app)
export NODE_IP=$(kubectl get nodes --namespace default -o jsonpath="{.items[0].status.addresses[0].address}")
curl http://$NODE_IP:$NODE_PORT

# Atualizar versão
helm upgrade devops-app charts/devops-app --kubeconfig ~/.kube/config

# Remover
helm uninstall devops-app --kubeconfig ~/.kube/config
```

## Autor

**Henrique Sattolo** — github.com/henriquesattolo
