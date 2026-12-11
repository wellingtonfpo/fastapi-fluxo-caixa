# Arquitetura 3: ECS Fargate + ECR + RDS (grupo05)

Responsável: Emanuel. Região: us-east-2 (Ohio). Deploy feito em 11/12/2026, reutilizando o RDS e os Security Groups criados pelo grupo.

```
Internet --80--> ALB grupo05-ecs-alb (grupo05-alb-sg)
                  --8000--> task Fargate (grupo05-ecs-sg)
                              --5432--> RDS grupo05-fluxo-caixa-db
                              --443---> ECR e CloudWatch Logs
```

## Recursos criados

| Recurso | Nome | Configuração |
|---|---|---|
| Repositório ECR | `grupo05-fluxo-caixa` | imagem `latest`, build `linux/amd64` |
| Target Group | `grupo05-ecs-tg` | tipo IP, HTTP 8000, health check `/health` |
| Load Balancer | `grupo05-ecs-alb` | internet-facing, 2 sub-redes da Default VPC, SG `grupo05-alb-sg`, listener HTTP:80 |
| Cluster ECS | `grupo05-fluxo-caixa-cluster` | Fargate |
| Task Definition | `grupo05-fluxo-caixa-task` | Linux/X86_64, 0.25 vCPU / 0.5 GB, porta 8000, `ecsTaskExecutionRole`, logs em `/ecs/grupo05-fluxo-caixa` |
| Service | `grupo05-ecs-service` | 1 task, IP público ativado, SG `grupo05-ecs-sg`, atrás do ALB |

## O que foi feito

1. **ECR:** criei o repositório `grupo05-fluxo-caixa`, construí a imagem com `docker build --platform linux/amd64` no AWS CloudShell e enviei a tag `latest`.
2. **Target Group:** `grupo05-ecs-tg`, tipo IP, HTTP na porta 8000, health check em `/health`, na VPC `vpc-0adc6db817d3cf848`.
3. **ALB:** `grupo05-ecs-alb`, voltado para a internet, em 2 sub-redes da Default VPC, com o SG `grupo05-alb-sg` e listener HTTP:80 encaminhando para `grupo05-ecs-tg`.
4. **ECS:** cluster Fargate `grupo05-fluxo-caixa-cluster`, log group `/ecs/grupo05-fluxo-caixa` e Task Definition `grupo05-fluxo-caixa-task` com a imagem do ECR, porta 8000 e a variável `DATABASE_URL`.
5. **Service:** `grupo05-ecs-service` com 1 task Fargate, IP público ativado, SG `grupo05-ecs-sg` e ligado ao ALB na porta 8000.

A `DATABASE_URL` entra como variável de ambiente da Task Definition, como o grupo definiu. Ela contém a senha do banco e por isso não está neste repositório.

## Problemas encontrados e correções

O passo a passo do grupo não bastou para a task subir. Três ajustes foram necessários:

1. **Role de execução restrita a outra região.** O service falhava com "unable to assume the role". A política de confiança da `ecsTaskExecutionRole` só aceitava o ECS de `us-east-1`. Foi adicionado `arn:aws:ecs:us-east-2:<conta>:*` ao lado do us-east-1.
2. **Task sem saída para a internet.** A task ficava presa em Pendente com `ResourceInitializationError ... i/o timeout` ao buscar credenciais do ECR. O `grupo05-ecs-sg` só tinha uma regra de saída (TCP 8000 para o SG do ALB). Foram adicionadas as saídas TCP 443 para `0.0.0.0/0` (ECR e logs) e TCP 5432 para o SG do RDS.
3. **ALB sem acesso à task.** Os alvos ficavam em `draining` e o ALB respondia 503/timeout. O `grupo05-ecs-sg` não tinha regra de entrada. A regra "8000 a partir do SG do ALB" tinha sido cadastrada como saída. Foi adicionada a entrada TCP 8000 com origem `grupo05-alb-sg`.

## Testes

Pelo DNS do ALB:

```bash
curl http://DNS_DO_ALB/health
# {"status":"ok"}
curl http://DNS_DO_ALB/fluxo-caixa/saldo
# {"total_entradas":"0","total_saidas":"0","saldo":"0"}
```

A resposta de `/fluxo-caixa/saldo` confirma que a API alcança o RDS. O Swagger fica em `http://DNS_DO_ALB/docs`.

## Limpeza

O ALB e o Fargate geram cobrança enquanto estiverem ligados.

```bash
aws ecs update-service --cluster grupo05-fluxo-caixa-cluster --service grupo05-ecs-service --desired-count 0
aws ecs delete-service --cluster grupo05-fluxo-caixa-cluster --service grupo05-ecs-service --force
aws ecs delete-cluster --cluster grupo05-fluxo-caixa-cluster
aws elbv2 delete-load-balancer --load-balancer-arn ARN_DO_ALB
aws elbv2 delete-target-group --target-group-arn ARN_DO_TG
aws ecr delete-repository --repository-name grupo05-fluxo-caixa --force
```

O RDS e os Security Groups são do grupo: só remova depois que todas as arquiteturas forem avaliadas.
