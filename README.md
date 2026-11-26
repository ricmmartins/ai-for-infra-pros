# AI para Profissionais de Infraestrutura

O Guia Prático para Engenheiros de Infraestrutura Entrando na Era da IA.

[![Deploy MkDocs](https://github.com/ricmmartins/ai-for-infra-pros/actions/workflows/deploy-mkdocs.yml/badge.svg)](https://github.com/ricmmartins/ai-for-infra-pros/actions/workflows/deploy-mkdocs.yml)

Disponível em Inglês: [Read in English](https://github.com/ricmmartins/ai-for-infra-pros/tree/en-us)

Você não precisa ser cientista de dados para trabalhar com IA. Precisa entender como ela funciona, escala, quebra e custa dinheiro.

**Leia online em [www.ai4infra.com](https://www.ai4infra.com)**

Projeto irmão: [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects) (decisões de system design para arquitetos).

![AI para Profissionais de Infraestrutura](/docs/images/ai4infrapros.png "AI para Profissionais de Infraestrutura")

---

## Sobre Este Livro

Todo modelo de IA que chega à produção está sobre uma infraestrutura que alguém precisou construir, escalar, proteger e manter funcionando. Esse alguém é você.

Este guia traduz conceitos de IA para a linguagem que engenheiros de infraestrutura, cloud e DevOps já conhecem. Oferece a profundidade prática para arquitetar, implantar, monitorar e operar cargas de trabalho de IA em escala de produção.

Este não é um livro acadêmico de IA/ML. É um guia prático. Cada capítulo inclui exemplos de nível de produção, matrizes de decisão, laboratórios práticos e lições de operação de infraestrutura de IA.

Se você precisa da camada de decisão arquitetural (trade-offs de training vs inference vs agents, quando usar open weights, padrões híbridos), veja o handbook irmão [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).

---

## O Que Você Vai Aprender

- Arquitetura GPU e computação: famílias de VMs, CUDA cores vs Tensor Cores, nvidia-smi e a matemática de memória por trás de erros OOM
- Pipelines de dados para IA: arquitetura de armazenamento, BlobFuse2, staging NVMe e por que I/O é o gargalo oculto
- Infraestrutura como Código: Terraform e Bicep para clusters GPU, node pools AKS e CI/CD com OIDC
- MLOps sob a perspectiva de infra: registros de modelos, CI/CD para modelos, infraestrutura de testes A/B e segurança da cadeia de suprimentos
- Monitoramento e observabilidade: DCGM, Managed Prometheus, consultas KQL e as seis dimensões de observabilidade de IA
- Segurança de IA: defesa contra injeção de prompt, endpoints privados, identidades gerenciadas e guardrails de segurança de conteúdo
- Engenharia de custos: modelagem de custos GPU, VMs spot para treinamento, economia de PTU e práticas de FinOps
- Operações de plataforma em escala: multi-tenancy, scheduling GPU, design de SLA e gerenciamento de frota
- Troubleshooting de produção: 10 cenários reais de falha com diagnóstico e resolução
- Caminhos de carreira: AI Infra Engineer, MLOps Engineer, AI Platform Engineer

---

## Sumário

### Parte I — Fundamentos

| # | Capítulo | Descrição |
|---|---------|-------------|
| 1 | [Por Que a IA Precisa de Você](docs/chapters/01-introduction.md) | O caso do engenheiro de infraestrutura para entrar no mundo da IA |
| 2 | [Dados: O Combustível Que Move Tudo](docs/chapters/02-data.md) | Arquitetura de armazenamento, gargalos de I/O e ciclo de vida dos dados para IA |
| 3 | [Computação: Onde a Inteligência Ganha Vida](docs/chapters/03-compute.md) | Famílias de VMs GPU, clustering, InfiniBand e treinamento distribuído |
| 4 | [O Mergulho Profundo na GPU](docs/chapters/04-gpu-deep-dive.md) | CUDA, hierarquia de memória, estratégias multi-GPU, nvidia-smi e debugging |

### Parte II — Construindo e Automatizando

| # | Capítulo | Descrição |
|---|---------|-------------|
| 5 | [Infraestrutura como Código para IA](docs/chapters/05-iac.md) | Terraform, Bicep, GitHub Actions e governança para infraestrutura de IA |
| 6 | [Ciclo de Vida de Modelos e MLOps sob a Perspectiva de Infra](docs/chapters/06-mlops.md) | Registros de modelos, CI/CD para modelos, testes A/B e segurança da cadeia de suprimentos |

### Parte III — Operando e Protegendo

| # | Capítulo | Descrição |
|---|---------|-------------|
| 7 | [Monitoramento e Observabilidade para Cargas de Trabalho de IA](docs/chapters/07-monitoring.md) | Métricas GPU, monitoramento Azure OpenAI, consultas KQL e estratégia de alertas |
| 8 | [Segurança em Ambientes de IA](docs/chapters/08-security.md) | Identidade, segredos, isolamento de rede, segurança de conteúdo e resiliência |
| 9 | [Engenharia de Custos para Cargas de Trabalho de IA](docs/chapters/09-cost-engineering.md) | Modelagem de custos GPU, VMs spot, economia de PTU e práticas de FinOps |

### Parte IV — Escalando e Solucionando Problemas

| # | Capítulo | Descrição |
|---|---------|-------------|
| 10 | [Operações de Plataforma de IA em Escala](docs/chapters/10-platform-ops.md) | Multi-tenancy, scheduling GPU, design de SLA e gerenciamento de frota |
| 11 | [Azure OpenAI: Tokens, Throughput e Capacidade Provisionada](docs/chapters/11-azure-openai.md) | TPM, RPM, PTU, mitigação de throttling e padrões de alta disponibilidade |
| 12 | [O Playbook de Troubleshooting de Produção](docs/chapters/12-troubleshooting.md) | 10 cenários reais de falha com sintomas, diagnóstico e resolução |

### Parte V — Estratégia e Referência

| # | Capítulo | Descrição |
|---|---------|-------------|
| 13 | [Casos de Uso de IA para Engenheiros de Infraestrutura](docs/chapters/13-ai-use-cases.md) | Falha preditiva, copilots de operação, caminhos de carreira e plano de 30 dias |
| 14 | [O Framework de Adoção de IA](docs/chapters/14-adoption-framework.md) | Um roadmap de 6 fases de AI-curioso a AI-capaz |
| 15 | [Glossário Visual: Guia de Tradução Infra para IA](docs/chapters/15-visual-glossary.md) | 55+ termos de IA explicados através de analogias de infraestrutura |

---

## Guia de Início Rápido

Cada capítulo é autocontido. Escolha seu ponto de partida baseado no que você precisa.

---

## Para Quem É Este Livro

Este guia é escrito para profissionais com 5+ anos de experiência em infraestrutura que são novos em IA mas tecnicamente afiados.

Nenhum conhecimento prévio de IA/ML é necessário. Cada conceito é explicado através de analogias de infraestrutura que você já conhece.

---

## Créditos

Criado por **Ricardo Martins**
Principal Solutions Engineer @ Microsoft
[rmmartins.com](https://rmmartins.com)

---

**Aviso:** Este é um projeto independente e pessoal, não uma publicação oficial da Microsoft. As opiniões e o conteúdo são exclusivamente do autor.

---

A IA precisa de infraestrutura. E infraestrutura precisa de engenheiros que entendam IA. Este livro é a ponte.
