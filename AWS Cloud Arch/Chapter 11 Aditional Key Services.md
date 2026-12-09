---
tags:
- aws
- saa-c03
- cloudfront
- storage-gateway
- kms
- cloudhsm
- cloudtrail
- kinesis
- emr
- data-pipeline
- cloudformation
- elastic-beanstalk
- opsworks
- config
- obsidian
aliases:
- Serviços Essenciais AWS - Armazenamento, Segurança, Analytics e DevOps
- CloudFront, Storage Gateway, KMS, CloudTrail, EMR, Kinesis e DevOps
---

# Serviços Essenciais na AWS — Armazenamento, Segurança, *Analytics* e *DevOps*

> [!abstract] Objetivo do capítulo
> Consolidar os serviços adicionais da AWS agrupados em **armazenamento e entrega de conteúdo**, **segurança**, ***analytics* e movimentação de dados** e ***DevOps*** para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Armazenamento e entrega de conteúdo

### Amazon CloudFront

O **Amazon CloudFront** é um serviço global de *CDN* (*Content Delivery Network*) integrado a outros serviços da AWS para distribuir conteúdo estático e dinâmico com baixa latência, altas taxas de transferência e sem compromissos mínimos de uso.

- **Funcionamento e *Edge Locations*:** identifica a localização geográfica do usuário por geolocalização e serve/*cacheia* o conteúdo no *Edge Location* (*ponto de presença*) mais próximo para reduzir a latência.
- **Quando usar e quando evitar:** ideal para conteúdo estático e dinâmico popular com usuários distribuídos geograficamente. Menos indicado quando todos os usuários estão em um único local ou acessam exclusivamente via *VPN* corporativa.
- **Origens (*Origins*) e múltiplas origens:** ao criar uma distribuição, você define a origem e o tipo de distribuição, gerando um nome de domínio do *CloudFront*. Origens suportadas incluem *buckets* do *Amazon S3* (ou *websites* estáticos no *S3*) e servidores *HTTP* no *Amazon EC2* ou *on-premises*. Uma única distribuição pode combinar **múltiplas origens**, **múltiplos *cache behaviors*** e strings de caminho (*path strings*) para direcionar diferentes conteúdos a diferentes origens.
- **Conteúdo privado:** pode ser entregue com *Origin Access Identity* (*OAI*) / *Origin Access Control* (*OAC*) para restringir o acesso direto ao *bucket* *S3*, além de *Signed URLs* e *Signed Cookies*.

### AWS Storage Gateway

O **AWS Storage Gateway** conecta um *appliance* de *software* *on-premises* ao armazenamento em nuvem da AWS, mantendo dados acessados com frequência localmente enquanto criptografa e armazena os dados na AWS (*Amazon S3* ou *Glacier*).

| Configuração | Funcionamento e caso de uso |
| :--- | :--- |
| **Gateway-Cached Volumes** | Expande o armazenamento local para o *Amazon S3* e mantém em *cache* localmente apenas os dados acessados com mais frequência — ideal quando o *data center* está sem espaço local para todo o volume (ex.: 200 TB de vídeos, acessando os mais recentes localmente). |
| **Gateway-Stored Volumes** | Mantém todo o conjunto de dados disponível localmente no *on-premises* e faz replicação assíncrona para o *Amazon S3*. |
| **Gateway-VTL** (*Virtual Tape Library*) | Substitui fitas físicas mantendo *softwares* e processos de *backup* em fita existentes, armazenando os dados na nuvem. |

---

## 2. Segurança — Identidade, Chaves e Auditoria

| Categoria | Serviço | Função principal | Detalhes essenciais para a prova |
| :--- | :--- | :--- | :--- |
| **Identidade (*Identity Management*)** | **AWS Directory Service** | Diretórios gerenciados com usuários, grupos, computadores e recursos | Três tipos: **AWS Directory Service for Microsoft Active Directory (Enterprise Edition)** (*Microsoft AD*), **Simple AD** e **AD Connector**. Use *Microsoft AD* com mais de 5.000 usuários ou quando precisar de *trust relationship* com *AD* *on-premises*; *AD Connector* encaminha solicitações ao *AD* *on-premises* sem relação de confiança. |
| **Chaves (*Key Management*)** | **AWS KMS** (*Key Management Service*) | Criação e controle de chaves criptográficas gerenciadas (*CMKs* / *KMS keys*) e *envelope encryption* | Chaves mestras (*CMKs* / *KMS keys*) nunca saem do serviço sem criptografia; exige o mesmo *encryption context* na descriptografia se tiver sido usado na criptografia. |
| **Chaves (*Key Management*)** | **AWS CloudHSM** | *Appliances* dedicados de *Hardware Security Module* (*HSM*) na AWS | Atende a requisitos corporativos, contratuais e regulatórios de conformidade com módulo de *hardware* resistente a adulteração. |
| **Auditoria (*Audit*)** | **AWS CloudTrail** | Registra chamadas de *API* feitas na conta e entrega *logs* ao *Amazon S3* | Grava nome da *API*, identidade do chamador, horário, parâmetros de requisição e elementos de resposta para auditoria, rastreamento e *troubleshooting*. |

---

## 3. *Analytics* e movimentação de dados

### Amazon Kinesis

Plataforma para ingestão e análise de dados em *streaming* em larga escala:

- **Amazon Kinesis Firehose:** carrega grandes volumes de dados em *streaming* para destinos como o *Amazon S3* (ex.: ingestão contínua de milhares de sensores/estações para armazenamento posterior).
- **Amazon Kinesis Analytics:** analisa dados em *streaming* em tempo real usando *SQL* padrão.
- **Amazon Kinesis Streams:** permite criar aplicações customizadas para processar ou analisar *streams* de dados em tempo real com controle especializado.

### Amazon EMR, AWS Data Pipeline e Import/Export (*Snowball*)

- **Amazon EMR** (*Elastic MapReduce*): *framework* *Hadoop* gerenciado sob demanda para processar grandes volumes de dados (*big data*, *logs*, *clickstream*, genômica).
  - **Persistent clusters:** ficam em execução contínua, preservando dados no *HDFS* baseado em instância.
  - **Transient clusters:** são provisionados para uma tarefa específica e encerrados após a conclusão, acessando dados no *Amazon S3* via *EMRFS* — ótimo custo-benefício para *jobs* periódicos (ex.: *jobs* mensais de 24h sobre dados no *S3*).
- **AWS Data Pipeline:** orquestra processamento e movimentação periódica de dados (*ETL* em lote) entre serviços AWS (*S3*, *RDS*, *DynamoDB*, *EMR*) e fontes *on-premises*.
- **AWS Import/Export e AWS Snowball:** aceleram a transferência de grandes volumes de dados contornando limitações de banda da Internet com dispositivos físicos (*Snowball* para *S3* e *on-premises*; *Import/Export Disk* conforme o escopo do capítulo).

---

## 4. *DevOps* e governança na AWS

| Serviço | Finalidade principal | Características-chave |
| :--- | :--- | :--- |
| **AWS OpsWorks** | Gerenciamento de configuração com *Chef* | Define arquitetura, pacotes, configuração de *software* e recursos usando receitas (*recipes*) *Chef* para iniciar, configurar e implantar aplicações. |
| **AWS CloudFormation** | Infraestrutura como código (*IaC*) | Modela, provisiona, atualiza e recria ambientes de forma controlada, previsível e reproduzível (ideal para ambientes de teste/desenvolvimento limpos e versionados). |
| **AWS Elastic Beanstalk** | *PaaS* para implantação rápida de aplicações | Recebe o código da aplicação e gerencia automaticamente provisionamento, *load balancing*, *Auto Scaling* e monitoramento. |
| **AWS Config** | Inventário, histórico e conformidade de configurações | Registra histórico de configurações, alterações e conformidade de recursos contra regras para auditoria, segurança e *troubleshooting*. |

> [!important] Atenção para a prova
> Não confunda **AWS CloudTrail** (registra chamadas de *API* na conta) com **AWS Config** (registra o estado e o histórico de configuração dos recursos para auditoria e conformidade) nem com **AWS Trusted Advisor** (ferramenta *online* com recomendações de custo, desempenho, disponibilidade, segurança e limites de serviço).

> [!tip] Regra rápida para questões de cenário
> - *Cache* local com grande volume remoto no *S3* sem espaço no *data center* $\rightarrow$ **AWS Storage Gateway (Gateway-Cached Volumes)**
> - *Job* periódico (*ex.: 24h*) lendo dados no *S3* sem manter *cluster* ligado o tempo todo $\rightarrow$ **Transient Amazon EMR cluster**
> - Ingerir *stream* contínuo diretamente para o *Amazon S3* $\rightarrow$ **Amazon Kinesis Firehose**
> - Ambientes de teste/desenvolvimento reproduzíveis e padronizados via *template* $\rightarrow$ **AWS CloudFormation**
> - Implantar aplicação rapidamente sem gerenciar servidores, *load balancers* ou *Auto Scaling* $\rightarrow$ **AWS Elastic Beanstalk**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Quais servidores de origem (*origin servers*) são suportados pelo *Amazon CloudFront*? (Escolha 3 respostas.)**
- A. Uma *Hosted Zone* do *Amazon Route 53*
- B. Um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*)
- C. Um servidor *HTTP* executando no *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- D. Um *Amazon EC2 Auto Scaling Group*
- E. Um servidor *HTTP* executando *on-premises*

2. **Quais das alternativas a seguir são bons casos de uso para o *Amazon CloudFront*? (Escolha 2 respostas.)**
- A. Um site popular de *download* de *software* que atende usuários ao redor do mundo, com conteúdo dinâmico que muda rapidamente
- B. Um site corporativo que entrega vídeos de treinamento para funcionários. A maioria dos funcionários está em dois campi corporativos na mesma cidade.
- C. Um serviço de *streaming* de vídeo e música muito utilizado que exige que o conteúdo seja entregue apenas a assinantes pagantes
- D. Um site corporativo de *RH* que atende uma força de trabalho global. Como o site contém dados sensíveis, todos os usuários devem se conectar por meio de uma *Virtual Private Network* (*VPN*) corporativa.

3. **Você tem uma aplicação *web* que contém tanto conteúdo estático em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*) — principalmente imagens e arquivos *CSS* — quanto conteúdo dinâmico atualmente servido por uma aplicação *web* *PHP* executando no *Amazon Elastic Compute Cloud* (*Amazon EC2*). Quais recursos do *Amazon CloudFront* podem ser usados para suportar essa aplicação com uma única distribuição do *Amazon CloudFront*? (Escolha 2 respostas.)**
- A. Múltiplos *Origin Access Identifiers*
- B. Múltiplas *Signed URLs*
- C. Múltiplas origens (*Multiple origins*)
- D. Múltiplos *Edge Locations*
- E. Múltiplos *cache behaviors* (*Multiple cache behaviors*)

4. **Você está construindo uma aplicação *web* de compartilhamento de mídia que entrega arquivos de vídeo para usuários finais em *PCs* e dispositivos móveis. Os arquivos de mídia são armazenados como objetos em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*), mas devem ser entregues por meio do *Amazon CloudFront*. Qual é a maneira mais simples de garantir que apenas o *Amazon CloudFront* tenha acesso aos objetos no *bucket* do *Amazon S3*?**
- A. Criar *Signed URLs* para cada objeto do *Amazon S3*.
- B. Usar um *Amazon CloudFront Origin Access Identifier* (*OAI*).
- C. Usar chaves públicas e privadas com *signed cookies*.
- D. Usar uma política de *bucket* do *AWS Identity and Access Management* (*IAM*).

5. **O *data center* da sua empresa está completamente lotado, mas o grupo de vendas identificou a necessidade de armazenar 200 TB de vídeos de produtos. Os vídeos foram criados ao longo dos últimos anos, sendo os mais recentes acessados com mais frequência pela equipe de vendas. Os dados precisam ser acessados localmente, mas não há espaço no *data center* para instalar dispositivos de armazenamento locais para armazenar esses dados. Qual serviço de nuvem da AWS atenderá aos requisitos de vendas?**
- A. *AWS Storage Gateway Gateway-Stored volumes*
- B. Instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*) com volumes *Amazon EBS* anexados
- C. *AWS Storage Gateway Gateway-Cached volumes*
- D. *AWS Import/Export Disk*

6. **Sua empresa deseja estender sua capacidade existente do *Microsoft Active Directory* para uma *Amazon Virtual Private Cloud* (*Amazon VPC*) sem estabelecer uma relação de confiança (*trust relationship*) com o *Active Directory* *on-premises* existente. Qual das abordagens a seguir é a melhor para atingir esse objetivo?**
- A. Criar e conectar um *AWS Directory Service AD Connector*.
- B. Criar e conectar um *AWS Directory Service Simple AD*.
- C. Criar e conectar um *AWS Directory Service for Microsoft Active Directory* (*Enterprise Edition*).
- D. Nenhuma das anteriores.

7. **Quais das chaves a seguir do *AWS Key Management Service* (*AWS KMS*) nunca sairão da AWS sem criptografia?**
- A. Chaves de dados do *AWS KMS* (*AWS KMS data keys*)
- B. Chaves de *envelope encryption* (*Envelope encryption keys*)
- C. *Customer Master Keys* (*CMKs*) do *AWS KMS*
- D. A e C

8. **Qual método criptográfico é usado pelo *AWS Key Management Service* (*AWS KMS*) para criptografar dados?**
- A. Criptografia baseada em senha (*Password-based encryption*)
- B. Assimétrica (*Asymmetric*)
- C. Segredo compartilhado (*Shared secret*)
- D. *Envelope encryption*

9. **Qual serviço da AWS registra chamadas de *Application Programming Interface* (*API*) feitas na sua conta e entrega arquivos de *log* para o seu *bucket* do *Amazon Simple Storage Service* (*Amazon S3*)?**
- A. *AWS CloudTrail*
- B. *Amazon CloudWatch*
- C. *Amazon Kinesis*
- D. *AWS Data Pipeline*

10. **Você está tentando descriptografar um *ciphertext* com o *AWS KMS* e a operação de descriptografia está falhando. Quais das alternativas a seguir são causas possíveis? (Escolha 2 respostas.)**
- A. A chave privada não corresponde à chave pública no *ciphertext*.
- B. O *plaintext* foi criptografado junto com um *encryption context*, e você não está fornecendo o *encryption context* idêntico ao chamar a *API* `Decrypt`.
- C. O *ciphertext* que você está tentando descriptografar não é válido.
- D. Você não está fornecendo a chave simétrica correta para a *API* `Decrypt`.

11. **Sua empresa possui 30 anos de registros financeiros que ocupam 15 TB de armazenamento *on-premises*. Há regulamentação exigindo que você mantenha esses registros, mas no ano em que você trabalhou na empresa ninguém nunca solicitou nenhum desses dados. Considerando que o *data center* da empresa já está ocupando toda a largura de banda da sua conexão com a Internet, qual é uma forma alternativa de armazenar os dados no armazenamento em nuvem mais apropriado?**
- A. *AWS Import/Export* para o *Amazon Simple Storage Service* (*Amazon S3*)
- B. *AWS Import/Export* para o *Amazon Glacier*
- C. *Amazon Kinesis*
- D. *Amazon Elastic MapReduce* (*AWS EMR*)

12. **Sua empresa coleta informações dos caixas de ponto de venda em todas as suas franquias. A cada mês, esses processos coletam 200 TB de informações armazenadas no *Amazon Simple Storage Service* (*Amazon S3*). *Jobs* de *analytics* que levam 24 horas são executados para extrair conhecimento desses dados. Qual das opções a seguir permitirá realizar essas análises de forma econômica?**
- A. Copiar os dados para um *cluster* persistente do *Amazon Elastic MapReduce* (*Amazon EMR*) e executar os *jobs* *MapReduce*.
- B. Criar uma aplicação que lê as informações do *bucket* do *Amazon S3* e as envia por um *stream* do *Amazon Kinesis*.
- C. Executar um *cluster* transitório (*transient*) do *Amazon EMR* e rodar os *jobs* *MapReduce* diretamente sobre os dados no *Amazon S3*.
- D. Iniciar uma instância *Amazon Elastic Compute Cloud* (*Amazon EC2*) `d2.8xlarge` (32 *vCPU*, 244 GB de *RAM*) e executar uma aplicação para ler e processar cada objeto sequencialmente.

13. **Qual serviço permite processar *streams* de dados em trânsito quase ilimitados?**
- A. *Amazon Kinesis Firehose*
- B. *Amazon Elastic MapReduce* (*Amazon EMR*)
- C. *Amazon Redshift*
- D. *Amazon Kinesis Streams*

14. **Qual combinação de serviços permite copiar diariamente 50 TB de dados para o armazenamento da *Amazon*, processar os dados no *Hadoop* e armazenar os resultados em um grande *data warehouse*?**
- A. *Amazon Kinesis*, *Amazon Data Pipeline*, *Amazon Elastic MapReduce* (*Amazon EMR*) e *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- B. *Amazon Elastic Block Store* (*Amazon EBS*), *Amazon Data Pipeline*, *Amazon EMR* e *Amazon Redshift*
- C. *Amazon Simple Storage Service* (*Amazon S3*), *Amazon Data Pipeline*, *Amazon EMR* e *Amazon Redshift*
- D. *Amazon S3*, *Amazon Simple Workflow*, *Amazon EMR* e *Amazon DynamoDB*

15. **Sua empresa possui 50.000 estações meteorológicas pelo país que enviam atualizações a cada 2 segundos. Qual serviço permitirá ingerir esse *stream* de dados e armazená-lo no *Amazon Simple Storage Service* (*Amazon S3*) para processamento futuro?**
- A. *Amazon Simple Queue Service* (*Amazon SQS*)
- B. *Amazon Kinesis Firehose*
- C. *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- D. *Amazon Data Pipeline*

16. **Sua organização usa *Chef* intensamente para sua automação de *deployment*. Qual serviço de nuvem da AWS fornece integração com receitas *Chef* para iniciar novas instâncias de servidor de aplicação, configurar o *software* do servidor de aplicação e implantar aplicações?**
- A. *AWS Elastic Beanstalk*
- B. *Amazon Kinesis*
- C. *AWS OpsWorks*
- D. *AWS CloudFormation*

17. **Uma empresa está movendo sua plataforma de testes para a AWS para fornecer aos desenvolvedores acesso instantâneo a ambientes limpos de teste e desenvolvimento. O principal requisito da empresa é tornar os ambientes facilmente reproduzíveis e intercambiáveis (*fungible*). Qual serviço ajudará a empresa a atender aos seus requisitos?**
- A. *AWS CloudFormation*
- B. *AWS Config*
- C. *Amazon Redshift*
- D. *AWS Trusted Advisor*

18. **A equipe de gestão de *TI* da sua empresa procura uma ferramenta *online* para fornecer recomendações para economizar dinheiro, melhorar a disponibilidade e o desempenho do sistema e ajudar a fechar lacunas de segurança. O que pode ajudar a equipe de gestão?**
- A. *Cloud-init*
- B. *AWS Trusted Advisor*
- C. *AWS Config*
- D. *Configuration Recorder*

19. **Sua empresa trabalha com dados que exigem auditorias frequentes do seu ambiente AWS para garantir conformidade com políticas internas e melhores práticas. Para realizar essas auditorias, você precisa de acesso a configurações históricas dos seus recursos para avaliar alterações relevantes de configuração. Qual serviço fornecerá as informações necessárias para suas auditorias?**
- A. *AWS Config*
- B. *AWS Key Management Service* (*AWS KMS*)
- C. *AWS CloudTrail*
- D. *AWS OpsWorks*

20. **Todos os *deployments* de *websites* são atualmente feitos pela equipe de desenvolvimento da sua empresa. Com um aumento na popularidade do *website*, a empresa busca maneiras de ser mais ágil nos *deployments*. Qual serviço de nuvem da AWS pode ajudar os desenvolvedores a focar mais em escrever código em vez de gastar tempo gerenciando e configurando servidores, bancos de dados, *load balancers*, *firewalls* e redes?**
- A. *AWS Config*
- B. *AWS Trusted Advisor*
- C. *Amazon Kinesis*
- D. *AWS Elastic Beanstalk*

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **B, C e E** — O *Amazon CloudFront* suporta *buckets* do *Amazon S3* e servidores *HTTP* no *Amazon EC2* ou *on-premises* como origens (*origins*).
> 2. **A e C** — *CloudFront* é indicado para distribuição global de conteúdo (inclusive dinâmico/com *cache* adequado) e *streaming* com controle de acesso para assinantes; locais concentrados ou *VPN* corporativa única não se beneficiam da mesma forma.
> 3. **C e E** — Uma única distribuição do *CloudFront* pode ter **múltiplas origens** (*S3* e *EC2*) e **múltiplos *cache behaviors*** roteando por caminho para cada origem.
> 4. **B** — Usar um *Origin Access Identity* (*OAI*) associado à política do *bucket* restringe o acesso aos objetos do *S3* para que ocorra pelo *CloudFront*.
> 5. **C** — **Gateway-Cached Volumes** armazena os dados no *S3* e mantém em *cache* localmente os arquivos acessados com mais frequência sem exigir espaço local para todo o volume.
> 6. **A** — O **AD Connector** encaminha solicitações de diretório ao *Active Directory* *on-premises* sem criar um diretório gerenciado separado nem exigir *trust relationship*.
> 7. **C** — As *Customer Master Keys* (*CMKs* / *KMS keys*) nunca deixam o *AWS KMS* sem criptografia.
> 8. **D** — O *AWS KMS* utiliza **envelope encryption** (criptografia em envelope) para proteger dados com chaves de dados cifradas por uma chave mestra.
> 9. **A** — O **AWS CloudTrail** registra chamadas de *API* na conta e entrega os arquivos de *log* no *Amazon S3*.
> 10. **B e C** — Se um *encryption context* foi fornecido na criptografia, o mesmo contexto deve ser enviado na descriptografia (`Decrypt`); um *ciphertext* inválido também causa falha.
> 11. **B** — No contexto do capítulo, *AWS Import/Export* para *Amazon Glacier* atende ao envio físico de grandes volumes históricos pouco acessados com restrição de banda de Internet.
> 12. **C** — Um *cluster* **transient** do *Amazon EMR* roda os *jobs* diretamente sobre os dados no *S3* e é encerrado após a execução, reduzindo custos.
> 13. **D** — O **Amazon Kinesis Streams** permite processar *streams* de dados em trânsito de forma contínua e customizada.
> 14. **C** — **Amazon S3** (armazenamento), **AWS Data Pipeline** (orquestração/movimentação), **Amazon EMR** (processamento *Hadoop*) e **Amazon Redshift** (*data warehouse*).
> 15. **B** — O **Amazon Kinesis Firehose** ingere fluxos contínuos de dados e os entrega diretamente ao *Amazon S3* para armazenamento e processamento posterior.
> 16. **C** — O **AWS OpsWorks** integra-se com receitas *Chef* para provisionar, configurar e implantar aplicações.
> 17. **A** — O **AWS CloudFormation** permite criar e recriar ambientes padronizados, reproduzíveis e intercambiáveis por meio de *templates*.
> 18. **B** — O **AWS Trusted Advisor** fornece recomendações *online* sobre custo, desempenho, disponibilidade, segurança e limites de serviço.
> 19. **A** — O **AWS Config** mantém inventário, histórico de configurações e alterações de recursos para auditoria e conformidade.
> 20. **D** — O **AWS Elastic Beanstalk** automatiza o provisionamento, *load balancing*, *Auto Scaling* e monitoramento para que os desenvolvedores foquem no código.

---

## 6. Referências oficiais

- [Amazon CloudFront Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
- [AWS Storage Gateway Documentation](https://docs.aws.amazon.com/storagegateway/latest/userguide/WhatIsStorageGateway.html)
- [AWS Directory Service Documentation](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html)
- [AWS Key Management Service Documentation](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
- [AWS CloudTrail Documentation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [Amazon Kinesis Data Firehose / Data Streams Documentation](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)
- [Amazon EMR Documentation](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [AWS CloudFormation Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [AWS Elastic Beanstalk Documentation](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html)
- [AWS Config Documentation](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)