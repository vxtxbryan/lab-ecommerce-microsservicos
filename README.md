# Laboratório de e-commerce no Amazon EKS

[![CI](https://github.com/vxtxbryan/lab-ecommerce-microsservicos/actions/workflows/ci.yml/badge.svg)](https://github.com/vxtxbryan/lab-ecommerce-microsservicos/actions/workflows/ci.yml)

Laboratório de Cloud e DevOps que reúne **infraestrutura AWS com Terraform**, **CI com GitHub Actions e Trivy** e **entrega GitOps com Argo CD e Helm**. Quatro APIs FastAPI simulam um checkout: `orders` valida o usuário, reserva estoque e solicita o pagamento. Cada serviço tem sua própria tabela DynamoDB.

## O que o projeto demonstra

- **Infraestrutura e operação no EKS.** VPC em duas zonas, nós em subnets privadas, provisionamento e consolidação com Karpenter e ALB interno para `/orders`. O Terraform mantém o state remoto no S3. [Infraestrutura](infra/terraform)
- **CI e promoção de imagens.** A pipeline testa as APIs com pytest e DynamoDB Local, valida Terraform, Helm e scripts e executa scans Trivy. Com a publicação habilitada, a `main` envia imagens com tags imutáveis por SHA ao ECR via OIDC e abre um PR de promoção. [Workflow](.github/workflows/ci.yml)
- **GitOps e Kubernetes.** Após o merge da promoção, o Argo CD reconcilia as quatro aplicações com o padrão app-of-apps. Um chart Helm compartilhado define Deployments, Services, probes e limites, com values por serviço. [Manifests GitOps](gitops) · [Chart](helm/microservice) · [Commit de promoção](https://github.com/vxtxbryan/lab-ecommerce-microsservicos/commit/391918e2fc9c9abdd4fc4e218bf364697362f1a9)
- **Identidade e segredos.** Cada API acessa sua tabela via IRSA. O External Secrets Operator (ESO) usa outra role IRSA, com leitura restrita ao prefixo do laboratório no AWS Secrets Manager. O Git guarda as referências aos segredos. [Política IAM do ESO](infra/terraform/external-secrets.tf) · [Guia de segredos](docs/EXTERNAL-SECRETS.md)
- **Observabilidade.** As APIs expõem métricas para Prometheus e registram logs JSON. O dashboard Grafana acompanha tráfego, erros, latência p95 e saúde dos Deployments. [Guia de monitoramento](docs/OBSERVABILITY.md)

## Validações e evidências

Em **27/11/2026**, o laboratório foi recriado temporariamente no **EKS 1.35.9**. O [registro da execução](docs/ROADMAP.md#estado-de-encerramento-27112026) documenta os seguintes resultados:

- **Argo CD** instalado no EKS e sincronização concluída para as quatro aplicações. A [validação local dos manifests](scripts/validate-gitops.sh) cobre a configuração declarativa.
- **Checkout e persistência** confirmados após reiniciar os quatro Deployments. Repetir o pedido com a mesma chave de idempotência preservou o resultado. A role de `payments` leu a própria tabela e recebeu acesso negado ao tentar ler a de `users`.
- **Karpenter e ALB interno** verificados em execução. O Karpenter provisionou capacidade e consolidou um nó vazio. Pelo DNS interno do ALB, o checkout e a repetição idempotente funcionaram e `/users` retornou HTTP 404.
- **Prometheus e Grafana** verificados com quatro targets ativos e dashboard disponível. O alerta de indisponibilidade disparou ao escalar `payments` a zero e resolveu após a recuperação.

**External Secrets — validado em runtime segundo relato do autor.** A configuração e a validação local estão documentadas. O repositório ainda carece de evidência independente da execução em runtime. O roadmap e o guia de segredos ainda descrevem o status anterior. [Commit da integração](https://github.com/vxtxbryan/lab-ecommerce-microsservicos/commit/cf641d5d57c2f8b758083029b3f8e9ccee61d63e)

Confira as capturas de uma execução do laboratório. [nós do EKS](docs/img/kubectl-get-nodes.png) · [Pods e Services](docs/img/kubectl-get-pods-svc.png) · [releases do deploy via Helm](docs/img/helm-list.png) · [checkout com recusa simulada](docs/img/pedido-recusado.png).

## Rode localmente

Com Git e Docker Compose, clone o repositório e, na raiz, execute:

```bash
docker compose up --build
```

Quando as APIs estiverem disponíveis, execute em outro terminal:

```bash
bash scripts/test-order.sh
```

O teste cria um usuário e um produto e envia um pedido para `orders`. A resposta pode ser `confirmed` ou `payment_declined`, conforme o simulador. A documentação interativa de pedidos fica em [localhost:8001/docs](http://localhost:8001/docs). Encerre com `docker compose down`. O volume do DynamoDB Local preserva os dados.

## Execução na AWS

1. Em `infra/terraform`, configure o [backend S3](infra/terraform/backend.hcl.example) e as [variáveis do ambiente](infra/terraform/variables.tf), incluindo o CIDR de acesso à API do EKS. Revise o plano antes do apply. Use Terraform 1.10 ou superior e execute `terraform init -backend-config=backend.hcl` antes de `terraform plan` e `terraform apply`. O código atual define Kubernetes `1.37` como padrão para um novo apply.
2. Publique as quatro imagens no ECR com [o script de build](scripts/build-and-push.sh) ou pela CI habilitada com `AWS_PUBLISH_ENABLED` e `AWS_ROLE_ARN`. Para um fork, ajuste a configuração OIDC e as referências GitOps. Confira a conta AWS e faça commit dos SHAs publicados nos [values lidos pelo Argo CD](helm/values).
3. Configure o kubeconfig e instale [Karpenter](scripts/install-karpenter.sh), [AWS Load Balancer Controller](scripts/install-alb-controller.sh) e [External Secrets](docs/EXTERNAL-SECRETS.md). Execute `make gitops` e confira a sincronização com `kubectl get applications -n argocd`. Para exercitar o ALB, rode [o teste de Ingress](scripts/test-orders-ingress.sh) de uma rede com acesso à VPC.

Para reproduzir os dashboards e alertas, siga o [guia de monitoramento](docs/OBSERVABILITY.md).

O deploy gera cobrança. Para desmontar, execute os scripts de [GitOps e ALB](scripts/remove-gitops.sh), [monitoramento](scripts/remove-monitoring.sh), [External Secrets](scripts/remove-external-secrets.sh) e [Karpenter](scripts/remove-karpenter.sh), nessa ordem e enquanto o cluster estiver acessível. Para remover toda a infraestrutura do laboratório, esvazie os repositórios ECR e rode `terraform destroy` em `infra/terraform`. O destroy remove as tabelas e seus dados. O bucket de state e os budgets têm ciclo de vida próprio. [Calculadora AWS](https://calculator.aws/)

## Escopo do laboratório

O ambiente usa um NAT Gateway compartilhado e uma réplica por serviço. O ALB é interno e o pagamento é simulado. A recuperação de um pagamento sem resposta conclusiva depende de o cliente repetir o pedido com a mesma chave de idempotência. Os logs ficam acessíveis por `kubectl logs`. [Roadmap e limitações](docs/ROADMAP.md)

[Licença MIT](LICENSE)
