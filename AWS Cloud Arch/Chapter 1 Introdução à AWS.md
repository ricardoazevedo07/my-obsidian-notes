---
tags:
- aws
- saa-c03
- cloud-computing
- infraestrutura-global
- regioes
- availability-zones
- obsidian
aliases:
- Fundamentos de Cloud Computing e Infraestrutura Global AWS
- Cloud Computing, Regiões e Availability Zones AWS
---

# Fundamentos de *Cloud Computing* e Infraestrutura Global na AWS

> [!abstract] Objetivo do capítulo
> Consolidar os fundamentos de *cloud computing*, o modelo híbrido, a **infraestrutura global da AWS** (**Regiões** e **Availability Zones**) e a visão geral de serviços essenciais para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Fundamentos de *cloud computing* e modelo híbrido

O termo ***cloud computing*** (*computação em nuvem*) refere-se à entrega sob demanda de recursos de *TI* pela Internet com cobrança *pay-as-you-go* (*pague conforme o uso*). Em vez de comprar, possuir e manter *data centers* e servidores, as organizações adquirem computação, armazenamento, bancos de dados e outros serviços conforme a necessidade.

- **Elasticidade e custos:** a capacidade cresce ou diminui instantaneamente, permitindo pagar apenas pelo que é utilizado e mudando a forma como a tecnologia é obtida, gerenciada e orçada.
- **Segurança e confiança:** a AWS gerencia e mantém a infraestrutura tecnológica em um ambiente seguro, priorizando confidencialidade, integridade e disponibilidade de sistemas e dados.
- **Modelo híbrido (*Hybrid Deployment Model*):** padrão arquitetural que fornece conectividade de infraestrutura e aplicações entre recursos na nuvem e recursos existentes fora dela (como ambientes *on-premises*).

---

## 2. Infraestrutura global da AWS — *Regions* e *Availability Zones*

A AWS disponibiliza uma plataforma de infraestrutura global altamente disponível composta por **Regiões** (*Regions*) e **Availability Zones** (*Zonas de Disponibilidade*), permitindo posicionar recursos e dados em múltiplos locais do mundo.

| Conceito | Definição | Características essenciais para a prova |
| :--- | :--- | :--- |
| **Region** (*Região*) | Localização geográfica física composta por um agrupamento de *data centers* | Totalmente independente e isolada das demais regiões para máxima tolerância a falhas e estabilidade; recursos **não** são replicados entre regiões a menos que você configure explicitamente. |
| **Availability Zone** (*AZ*) | Um ou mais *data centers* dentro de uma *Region*, isolados de falhas de outras *AZs* | Possui conectividade de rede de baixo custo e baixa latência com outras *AZs* da mesma região; distribuir recursos em múltiplas *AZs* protege contra interrupções em um único local. |

---

## 3. Panorama de serviços essenciais na arquitetura AWS

A AWS oferece um conjunto amplo de serviços de computação, armazenamento, banco de dados, *analytics*, aplicação, rede e implantação para construir aplicações distribuídas escaláveis e resilientes:

- **Monitoramento e visibilidade:** **Amazon CloudWatch** oferece visibilidade do sistema inteiro sobre utilização de recursos, desempenho de aplicações e saúde operacional.
- **Bancos de dados:** **Amazon DynamoDB** é um banco de dados *NoSQL* totalmente gerenciado (enquanto **Amazon RDS** é voltado a bancos relacionais e **Amazon ElastiCache** a *cache* em memória).
- **Elasticidade de computação:** **Auto Scaling** ajusta dinamicamente a capacidade computacional a picos de tráfego (como *flash sales*).
- **Entrega de conteúdo global:** **Amazon CloudFront** acelera a distribuição global de arquivos (como imagens e conteúdo estático/dinâmico) com baixa latência.
- **Armazenamento em bloco persistente:** **Amazon EBS** (*Elastic Block Store*) persiste volumes/sistemas de arquivos anexados a instâncias *Amazon EC2* mesmo quando a instância é desligada.
- **Rede virtual isolada:** **Amazon VPC** (*Virtual Private Cloud*) provê uma seção logicamente isolada da nuvem AWS onde você define sua rede virtual.
- **Desacoplamento por fila:** **Amazon SQS** (*Simple Queue Service*) desacopla aplicações de serviços *back-end* sob picos intensos de requisições (como milhões de votos em curto intervalo).

> [!important] Atenção para a prova
> Cada **Region** é isolada das outras e **não** replica recursos automaticamente entre regiões sem configuração explícita. Já as **Availability Zones** ficam dentro de uma mesma região, são isoladas entre si contra falhas locais e ligadas por rede de baixa latência para alta disponibilidade e tolerância a falhas.

> [!tip] Regra rápida para questões de cenário
> - Agrupamento de *data centers* em localização geográfica isolada $\rightarrow$ **Region**
> - Um ou mais *data centers* isolados dentro de uma região para alta disponibilidade/tolerância a falhas $\rightarrow$ **Availability Zone**
> - Conectar infraestrutura *on-premises* à nuvem $\rightarrow$ **Hybrid deployment**
> - Persistir sistema de arquivos de instância *EC2* ao desligá-la $\rightarrow$ **Amazon EBS**
> - Desacoplar pico massivo de requisições de *front-end* e *back-end* $\rightarrow$ **Amazon SQS**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito.

1. **Qual das alternativas a seguir descreve uma localização física ao redor do mundo onde a AWS agrupa *data centers*?**
- A. *Endpoint*
- B. *Collection*
- C. *Fleet*
- D. *Region*

2. **Cada região da AWS é composta por dois ou mais locais que oferecem às organizações a capacidade de operar sistemas de produção com maior disponibilidade, tolerância a falhas e escalabilidade do que seria possível usando um único *data center*. Como esses locais são chamados?**
- A. *Availability Zones*
- B. *Replication areas*
- C. *Geographic districts*
- D. *Compute centers*

3. **Qual é o termo de implantação para um ambiente que estende uma infraestrutura *on-premises* existente para a nuvem a fim de conectar recursos na nuvem a sistemas internos?**
- A. *All-in deployment*
- B. *Hybrid deployment*
- C. *On-premises deployment*
- D. *Scatter deployment*

4. **Qual serviço da AWS Cloud permite às organizações obter visibilidade em todo o sistema sobre utilização de recursos, desempenho de aplicações e saúde operacional?**
- A. *AWS Identity and Access Management* (*IAM*)
- B. *Amazon Simple Notification Service* (*Amazon SNS*)
- C. *Amazon CloudWatch*
- D. *AWS CloudFormation*

5. **Qual dos serviços a seguir da AWS Cloud é um banco de dados *NoSQL* totalmente gerenciado?**
- A. *Amazon Simple Queue Service* (*Amazon SQS*)
- B. *Amazon DynamoDB*
- C. *Amazon ElastiCache*
- D. *Amazon Relational Database Service* (*Amazon RDS*)

6. **Sua empresa passa por flutuações nos padrões de tráfego do seu *e-commerce* com base em promoções relâmpago (*flash sales*). Qual serviço pode ajudar sua empresa a adequar dinamicamente a capacidade computacional necessária ao pico de tráfego durante as *flash sales*?**
- A. *Auto Scaling*
- B. *Amazon Glacier*
- C. *Amazon Simple Notification Service* (*Amazon SNS*)
- D. *Amazon Virtual Private Cloud* (*Amazon VPC*)

7. **Sua empresa oferece um serviço *online* de compartilhamento de fotos. A equipe de desenvolvimento busca formas de entregar arquivos de imagem com a menor latência aos usuários finais para que o conteúdo do *website* seja entregue com o melhor desempenho possível. Qual serviço pode ajudar a acelerar a distribuição desses arquivos de imagem para usuários ao redor do mundo?**
- A. *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- B. *Amazon Route 53*
- C. *AWS Storage Gateway*
- D. *Amazon CloudFront*

8. **Sua empresa executa periodicamente uma instância do *Amazon Elastic Compute Cloud* (*Amazon EC2*) para realizar um *job* de processamento em lote (*batch processing*) sobre um sistema de arquivos grande e crescente. Ao final do *job* em lote, você desliga a instância do *Amazon EC2* para economizar dinheiro, mas precisa persistir o sistema de arquivos da instância do *Amazon EC2* a partir das execuções anteriores em lote. Qual serviço da AWS Cloud você pode utilizar para atender a esses requisitos?**
- A. *Amazon Elastic Block Store* (*Amazon EBS*)
- B. *Amazon DynamoDB*
- C. *Amazon Glacier*
- D. *AWS CloudFormation*

9. **Qual serviço da AWS Cloud fornece uma seção logicamente isolada da AWS Cloud onde as organizações podem iniciar recursos da AWS em uma rede virtual definida por elas?**
- A. *Amazon Simple Workflow Service* (*Amazon SWF*)
- B. *Amazon Route 53*
- C. *Amazon Virtual Private Cloud* (*Amazon VPC*)
- D. *AWS CloudFormation*

10. **Sua empresa oferece uma aplicação móvel de votação para um programa de *TV* popular, e de 5 a 25 milhões de espectadores votam em um intervalo de 15 segundos. Qual mecanismo você pode usar para desacoplar a aplicação de votação dos seus serviços *back-end* que contabilizam os votos?**
- A. *AWS CloudTrail*
- B. *Amazon Simple Queue Service* (*Amazon SQS*)
- C. *Amazon Redshift*
- D. *Amazon Simple Notification Service* (*Amazon SNS*)

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **D** — Uma **Region** é uma localização geográfica física composta por um agrupamento de *data centers*.
> 2. **A** — Cada região possui múltiplas **Availability Zones** (*AZs*) isoladas para alta disponibilidade, tolerância a falhas e escalabilidade.
> 3. **B** — **Hybrid deployment** conecta recursos na nuvem a ambientes *on-premises* existentes.
> 4. **C** — O **Amazon CloudWatch** fornece monitoramento e visibilidade operacional sobre recursos, aplicações e saúde do sistema.
> 5. **B** — O **Amazon DynamoDB** é um banco de dados *NoSQL* totalmente gerenciado.
> 6. **A** — O **Auto Scaling** ajusta automaticamente a capacidade computacional conforme picos e quedas de demanda.
> 7. **D** — O **Amazon CloudFront** distribui conteúdo globalmente por *Edge Locations* com baixa latência.
> 8. **A** — Volumes do **Amazon EBS** persistem os dados do sistema de arquivos anexado a instâncias *EC2* mesmo quando a instância é desligada.
> 9. **C** — A **Amazon VPC** (*Virtual Private Cloud*) isola logicamente uma rede virtual definida por você na AWS.
> 10. **B** — O **Amazon SQS** atua como fila de mensagens para desacoplar o *front-end* de votação do processamento *back-end* sob picos elevados.

---

## 6. Referências oficiais

- [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Overview of Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html)
- [Amazon CloudWatch Documentation](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)