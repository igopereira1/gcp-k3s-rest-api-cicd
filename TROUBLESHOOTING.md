# Guia de Troubleshooting e Relato de Experiência: Deploy de API REST no K3s (Google Cloud)

Este documento registra os aprendizados, os obstáculos superados e o passo a passo prático para realizar o deploy de uma API REST conteinerizada em um cluster K3s no Google Cloud, contrastando a tentativa frustrada anterior com a abordagem simplificada e bem-sucedida de hoje.

---

## 1. Contexto e Histórico do Problema

- **Ontem:** Tentativa de seguir o laboratório padrão utilizando os múltiplos arquivos manifestos YAML separados (`namespace.yml`, `deployment.yml`, `service.yml`, `ingress.yml`) fornecidos pelo material didático. O processo resultou em falhas consecutivas, erros de configuração de portas (conflito do LoadBalancer com o Traefik) e problemas de rastreabilidade entre os arquivos.
- **Hoje:** Decisão de começar **literalmente do zero** (novo fork, recriação do cluster e consolidação de uma estratégia mais enxuta com um arquivo unificado `k8s/app.yaml`).

---

## 2. A Abordagem Vencedora: O Manifesto Único (`app.yaml`)

Em vez de gerenciar quatro arquivos separados, a estratégia bem-sucedida consistiu em unificar o **Deployment** e o **Service** em um único arquivo de manifesto (`k8s/app.yaml`), utilizando o tipo `LoadBalancer` na porta `8000` para validação direta e rápida.

### O que precisou ser ajustado no arquivo:

1. **Substituição da Imagem:** Substituir o placeholder genérico pela URL real gerada no Artifact Registry do Google Cloud na região configurada (ex.: `southamerica-east1`):
   `<GCP_REGISTRY_ENDPOINT>/<GCP_PROJECT_ID>/<GCP_REPOSITORY>/<IMAGE_NAME>:latest`
   *(Exemplo descritivo: `southamerica-east1-docker.pkg.dev/<SEU_GCP_PROJECT_ID>/ar-ybytu-apps/orders-api:latest`)*
2. **Inclusão do `imagePullSecrets`:** Adição explícita do bloco de credenciais do registry dentro da especificação do pod para permitir que o K3s autentique e baixe a imagem privada:
   ```yaml
   spec:
     imagePullSecrets:
       - name: gcp-registry-secret
     containers:
       - name: orders-api
         image: <GCP_REGISTRY_ENDPOINT>/<GCP_PROJECT_ID>/<GCP_REPOSITORY>/<IMAGE_NAME>:latest
   ```

---

## 3. O Nó Crítico: O Mistério do `gcp-registry-secret`

Uma das maiores dúvidas do processo foi entender como o cluster e o Artifact Registry conversam.

### A Dúvida:

> _"Será que apenas criando o repositório no Artifact Registry do Google Cloud o cluster já cria o `gcp-registry-secret` automaticamente?"_

### A Realidade Diagnóstica:

- O script de criação do cluster (`k3s.sh`) possui rotinas que _podem_ tentar vincular o registry e gerar o secret automaticamente em alguns cenários.
- Porém, na prática do ambiente, o pod inicializou retornando o erro:
  `authorization failed: no basic auth credentials`
- **O Diagnóstico:** O secret gerado de forma automatizada pelo script ou não estava propagado corretamente para o namespace de trabalho, ou continha divergências de metadados.
- **A Solução Definitiva:** Foi necessário **deletar o secret existente** e **recriá-lo manualmente via linha de comando (`kubectl`)** utilizando a CLI do Kubernetes para injetar de forma explícita o servidor e a chave JSON da Service Account do Google Cloud Artifact Registry:

  ```bash
  kubectl delete secret gcp-registry-secret -n default

  kubectl create secret docker-registry gcp-registry-secret \
    --namespace default \
    --docker-server=southamerica-east1-docker.pkg.dev \
    --docker-username=_json_key \
    --docker-password="$(cat sa-key.json)"
  ```

- Com o secret recriado limpo e diretamente no namespace correto, o K3s finalmente conseguiu negociar a autenticação com o Artifact Registry do Google Cloud.

---

## 4. Conclusão e Validação Final

Após o ajuste do manifesto e a recriação manual do secret, o rollout foi reiniciado:

```bash
kubectl rollout restart deployment/orders-api
```

E o resultado foi o status `1/1 Running` nos Pods e a resposta bem-sucedida do endpoint de saúde:

```bash
$ curl -i "http://IP_PUBLICO_DA_VM:8000/health"
HTTP/1.1 200 OK
{"status":"ok"}
```

O fluxo de ponta a ponta (Git ➔ GitHub Actions ➔ Artifact Registry ➔ K3s) foi validado com sucesso.
