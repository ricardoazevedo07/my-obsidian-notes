---
tags:
- aws
- saa-c03
- elasticache
- redis
- memcached
- cache
- obsidian
aliases:
- Amazon ElastiCache - Redis e Memcached
- ElastiCache na AWS
---

# Cache na Nuvem com Amazon ElastiCache — Redis e Memcached

> [!abstract] Objetivo do capítulo
> Consolidar os conceitos, motores (*engines*), escalonamento, *backup/restore*, segurança, padrões de acesso e cenários de uso do **Amazon ElastiCache** (**Memcached** e **Redis**) para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Visão geral do Amazon ElastiCache

O **Amazon ElastiCache** permite implantar e gerenciar rapidamente *clusters* de *cache* em memória na nuvem executando **Memcached** ou **Redis**, reduzindo a latência das aplicações, aliviando a carga sobre bancos de dados *back-end* e melhorando a experiência do usuário.

- **Gerenciamento simplificado:** transfere tarefas administrativas de provisionamento e operação dos *clusters* para a AWS, permitindo foco na aplicação.
- **Nós e tipos de nó:** cada *cache cluster* contém um ou mais nós (*nodes*). Você escolhe o tipo de nó conforme a combinação adequada de computação e memória para o seu caso de uso.
- **Escalonamento vertical:** tanto *clusters* *Memcached* quanto *Redis* podem escalar verticalmente alterando o tipo de nó para um maior ou menor conforme a demanda.
- **Candidatos a *cache*:** consultas frequentes ou operações caras identificadas pela análise de padrões de uso, dados lidos em todo carregamento de página ou requisição que mudam pouco (como catálogo de produtos, estado de sessão e carrinho de compras), e até dados que mudam com frequência quando há altíssimo volume de leituras.

---

## 2. Comparação entre Memcached e Redis

| Aspecto | Memcached | Redis |
| :--- | :--- | :--- |
| **Modelo e foco** | Armazenamento simples em memória, fácil de particionar e escalar horizontalmente | Armazenamento avançado em memória com recursos nativos ricos |
| **Escalonamento horizontal** | Adicionando ou removendo nós (*cache nodes*) no *cluster* | Criando um *replication group* e adicionando réplicas de leitura (*read replicas*) / *shards* |
| **Persistência e *backup*** | Apenas em memória; **não** suporta *backup* e restauração nativos | Suporta *snapshots* automáticos (diários) e manuais para recuperação ou clonagem |
| **Recursos adicionais** | *Auto Discovery* via biblioteca cliente para acompanhar nós adicionados/removidos | Ordenação/classificação (*sort and rank*), *leaderboards*, réplicas de leitura e *failover* |

---

## 3. Escalonamento, *backup* e *cache-aside*

### Escalonamento horizontal e *Auto Discovery*

- **Memcached:** escala horizontalmente adicionando ou removendo nós no *cluster*. A biblioteca cliente do *Amazon ElastiCache* suporta **Auto Discovery**, permitindo descobrir nós adicionados ou removidos sem precisar fixar (*hardcode*) a lista de nós na aplicação.
- **Redis:** escala horizontalmente criando um *replication group* com réplicas de leitura (*read replicas*) para distribuir leituras e aumentar a disponibilidade.

### *Backup* e recuperação

- **Redis:** suporta *snapshots* **automáticos** (diários) e **manuais** sob demanda. Um *snapshot* pode ser restaurado para recuperar de falhas ou clonar ambientes.
- **Memcached:** é puramente em memória e **não** oferece *backup* e restauração nativos.

### Padrão *cache-aside* e migração

- **Padrão *Cache-Aside*:** a aplicação consulta primeiro o *cache* para obter os resultados; em caso de ausência (*cache miss*), consulta o banco de dados, grava o resultado no *cache* e retorna à aplicação.
- **Migração com poucas alterações:** para migrar uma aplicação que já usa *Memcached* para o *Amazon ElastiCache* com o mínimo de mudanças, atualize o arquivo de configuração com o *endpoint* do *cluster* e configure o *Security Group* permitindo o acesso a partir dos servidores da aplicação.

---

## 4. Segurança em ambientes ElastiCache

- **Camada de rede:** utilize *Security Groups* (principal mecanismo de controle de acesso para restringir o tráfego de entrada nos *clusters* ativos) e *Network ACLs* (*NACLs*).
- **Camada de infraestrutura/API:** controle ações da API por meio de políticas do *AWS Identity and Access Management* (*IAM*).

> [!important] Atenção para a prova
> Apenas o **Redis** suporta *snapshots* (automáticos e manuais) e réplicas de leitura no *ElastiCache*; o **Memcached** não persiste dados nem faz *backup* nativo. Para acompanhar mudanças dinâmicas de nós no *Memcached* sem alterar manualmente a lista de *endpoints*, utilize **Auto Discovery** no lado do cliente.

> [!tip] Regra rápida para questões de cenário
> - *Leaderboard* / *ranking* / ordenação nativa + *snapshots* ou réplicas de leitura $\rightarrow$ **Amazon ElastiCache (Redis)**
> - *Cache* simples em memória com adição/remoção de nós e *Auto Discovery* $\rightarrow$ **Amazon ElastiCache (Memcached)**
> - Padrão de leitura *cache* primeiro e, se não achar, banco $\rightarrow$ **Cache-aside**
> - Restringir acesso de rede aos *clusters* $\rightarrow$ **Security Groups** (principal) e **Network ACLs**; permissões de API $\rightarrow$ **IAM**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Quais dos objetos a seguir são bons candidatos para armazenar em *cache*? (Escolha 3 respostas.)**
- A. Estado de sessão (*Session state*)
- B. Carrinho de compras (*Shopping cart*)
- C. Catálogo de produtos (*Product catalog*)
- D. Saldo de conta bancária (*Bank account balance*)

2. **Quais dos motores de *cache* a seguir são suportados pelo *Amazon ElastiCache*? (Escolha 2 respostas.)**
- A. *MySQL*
- B. *Memcached*
- C. *Redis*
- D. *Couchbase*

3. **Quantos nós você pode adicionar a um *cluster* do *Amazon ElastiCache* executando *Memcached*?**
- A. 1
- B. 5
- C. 20
- D. 100

4. **Quantos nós você pode adicionar a um *cluster* do *Amazon ElastiCache* executando *Redis*?**
- A. 1
- B. 5
- C. 20
- D. 100

5. **Uma aplicação atualmente usa *Memcached* para armazenar em *cache* consultas frequentes ao banco de dados. Quais etapas são necessárias para migrar a aplicação para o *Amazon ElastiCache* com o mínimo de alterações? (Escolha 2 respostas.)**
- A. Recompilar a aplicação para usar as bibliotecas do *Amazon ElastiCache*.
- B. Atualizar o arquivo de configuração com o *endpoint* do *cluster* do *Amazon ElastiCache*.
- C. Configurar um *Security Group* para permitir acesso a partir dos servidores da aplicação.
- D. Conectar-se aos nós do *Amazon ElastiCache* usando *Secure Shell* (*SSH*) e instalar a versão mais recente do *Memcached*.

6. **Como você pode fazer *backup* dos dados armazenados no *Amazon ElastiCache* executando *Redis*? (Escolha 2 respostas.)**
- A. Criar uma imagem da instância do *Amazon Elastic Compute Cloud* (*Amazon EC2*).
- B. Configurar *snapshots* automáticos para fazer *backup* do ambiente de *cache* todas as noites.
- C. Criar um *snapshot* manualmente.
- D. *Clusters* *Redis* não podem ter *backup*.

7. **Como você pode proteger um *cluster* do *Amazon ElastiCache*? (Escolha 3 respostas.)**
- A. Alterar a senha *root* do *Memcached*.
- B. Restringir ações da *Application Programming Interface* (*API*) usando políticas do *AWS Identity and Access Management* (*IAM*).
- C. Restringir o acesso de rede usando *Security Groups*.
- D. Restringir o acesso de rede usando uma *Network Access Control List* (*ACL*).

8. **Você está trabalhando em uma aplicação de jogos móveis e construindo o recurso de *leaderboard* para acompanhar as maiores pontuações entre milhões de usuários. Quais serviços da AWS são mais adequados para esse caso de uso?**
- A. *Amazon Redshift*
- B. *Amazon ElastiCache* usando *Memcached*
- C. *Amazon ElastiCache* usando *Redis*
- D. *Amazon Simple Storage Service* (*S3*)

9. **Você construiu uma grande aplicação web que usa o *Amazon ElastiCache* com *Memcached* para armazenar resultados de consultas frequentes. Você planeja expandir tanto a frota web quanto a frota de *cache* várias vezes ao longo do próximo ano para suportar o aumento do tráfego de usuários. Como minimizar a quantidade de alterações necessárias quando ocorrer um evento de escalonamento?**
- A. Configurar *AutoDiscovery* no lado do cliente
- B. Configurar *AutoDiscovery* no lado do servidor
- C. Atualizar o arquivo de configuração cada vez que houver um novo *cluster*
- D. Usar um *Elastic Load Balancer* para fazer *proxy* das requisições

10. **Quais motores de *cache* o *Amazon ElastiCache* suporta? (Escolha 2 respostas.)**
- A. *Memcached*
- B. *Redis*
- C. *Membase*
- D. *Couchbase*

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **A, B e C** — Estado de sessão, carrinho de compras e catálogo de produtos são ótimos candidatos a *cache*; saldo bancário exige consistência estrita/forte diretamente no banco transacional.
> 2. **B e C** — O *Amazon ElastiCache* suporta **Memcached** e **Redis** (além do suporte da AWS ao *Valkey*, compatível com *Redis OSS*, conforme a documentação atual).
> 3. **C** — No material de estudo desta questão, a alternativa indicada é **20** (na documentação oficial atual da AWS, as cotas padrão de nós por *cluster* variam conforme o motor e a configuração, podendo chegar a dezenas de nós por *cluster*, sujeitas a *Service Quotas*).
> 4. **B** — No material de estudo desta questão, a alternativa indicada é **5** (na documentação atual da AWS, um *shard* de replicação suporta de 0 a 5 réplicas de leitura, além do nó primário, e *clusters* com modo de *cluster* habilitado podem ter múltiplos *shards*).
> 5. **B e C** — Basta apontar a aplicação para o *endpoint* do *ElastiCache* e liberar o acesso no *Security Group* a partir das instâncias da aplicação, sem necessidade de *SSH* ou recompilação.
> 6. **B e C** — *Redis* suporta *snapshots* automáticos (noturnos/diários) e manuais.
> 7. **B, C e D** — A segurança envolve políticas *IAM* para ações de API, *Security Groups* para controle de acesso de rede aos *clusters* e *Network ACLs* no nível de sub-rede.
> 8. **C** — **Amazon ElastiCache usando Redis** é ideal para *leaderboards*, ordenação/classificação (*sort and rank*) e estruturas de dados avançadas em memória.
> 9. **A** — Configurar **Auto Discovery** no lado do cliente permite que a aplicação detecte automaticamente nós adicionados ou removidos sem atualização manual constante.
> 10. **A e B** — Os dois motores clássicos do *Amazon ElastiCache* cobertos no capítulo são **Memcached** e **Redis**.

---

## 6. Referências oficiais

- [Amazon ElastiCache Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [ElastiCache Components and Features](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.Components.html)
- [ElastiCache Quotas and Limits](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/quota-limits.html)