---
tags:
  - aws
  - saa-c03
  - rds
  - redshift
  - dynamodb
  - bancos-de-dados
  - obsidian
aliases:
  - Bancos de Dados AWS - RDS, Redshift e DynamoDB
  - RDS, Redshift e DynamoDB
---

# Bancos de Dados na AWS — Amazon RDS, Amazon Redshift e Amazon DynamoDB

> [!abstract] Objetivo do capítulo
> Consolidar os conceitos, características, diferenças operacionais e cenários de uso do **Amazon RDS**, **Amazon Redshift** e **Amazon DynamoDB**, além de **OLTP vs. OLAP**, **Multi-AZ vs. Read Replicas** e **RPO vs. RTO** para a certificação AWS.

## 1. Visão geral

Este capítulo apresenta três serviços de banco de dados gerenciados da AWS voltados a diferentes necessidades de dados e cargas de trabalho.

| Serviço | Categoria | Principal finalidade | Carga / foco |
| :--- | :--- | :--- | :--- |
| **Amazon RDS** | Relacional | Aplicações transacionais e SQL | OLTP |
| **Amazon Redshift** | Data Warehouse | Análises, BI e relatórios | OLAP |
| **Amazon DynamoDB** | NoSQL | Aplicações escaláveis e de baixa latência | Alta escala e leitura/escrita rápida |

---

## 2. Amazon RDS — Banco de dados relacional

O **Amazon Relational Database Service (RDS)** é um serviço gerenciado para bancos de dados relacionais no qual a AWS assume grande parte da administração da infraestrutura, permitindo focar em dados, *schemas* e otimização de consultas.

### Principais características

- **Mecanismos suportados:** Microsoft SQL Server, MySQL, Oracle, PostgreSQL, MariaDB e Amazon Aurora.
- **Gerenciamento pela AWS:** manutenção da infraestrutura, aplicação de *patches*, administração do sistema operacional subjacente, backups automatizados e *snapshots* manuais.
- **Segurança e rede:** integração com IAM, *Security Groups* e criptografia.
- **Sem acesso direto ao SO:** não permite acesso via SSH ou RDP à instância do sistema operacional subjacente. Se precisar instalar softwares personalizados ou acessar o SO, considere hospedar em uma instância **Amazon EC2**.

### Multi-AZ vs. Read Replicas

> [!important] Atenção para a prova
> **Multi-AZ** está ligado a **alta disponibilidade e *failover* automático**; **Read Replicas** estão ligadas à **escalabilidade de leitura**.

- **Multi-AZ (Alta disponibilidade):**
  - Mantém uma instância secundária em outra *Availability Zone* (AZ) para resiliência e tolerância a falhas.
  - Em caso de indisponibilidade da primária, ocorre *failover* automático e a AWS atualiza o *endpoint* DNS sem exigir alteração manual da *connection string*.
  - A instância secundária de um Multi-AZ não é usada para distribuir leituras como uma *Read Replica*.
- **Read Replicas (Escalabilidade de leitura):**
  - Distribuem cargas intensas de leitura e melhoram o desempenho de aplicações com muitas consultas.
  - Podem existir na mesma região ou em regiões diferentes, usando replicação assíncrona.
  - No material de referência, aparecem associadas a MySQL, PostgreSQL, MariaDB e Amazon Aurora.

### RPO e RTO

- **RPO (*Recovery Point Objective*):** quantidade máxima de dados que a organização aceita perder em um incidente.
- **RTO (*Recovery Time Objective*):** tempo máximo aceitável para recuperar o serviço após uma interrupção.

Recursos como *snapshots*, *Read Replicas* e implantações *Multi-AZ* ajudam a atender diferentes requisitos de RPO e RTO.

---

## 3. Amazon Redshift — Data Warehouse

O **Amazon Redshift** é o serviço de *Data Warehouse* da AWS projetado para análise de grandes volumes de dados (inclusive na escala de petabytes), *Business Intelligence* (BI) e relatórios gerenciais em operações **OLAP**.

### Principais características e armazenamento colunar

- **Armazenamento orientado a colunas (*Columnar Storage*):** em vez de armazenar por linhas como bancos relacionais tradicionais, lê apenas as colunas necessárias para a consulta, reduzindo operações de I/O, melhorando o desempenho analítico e favorecendo a compressão dos dados.
- **Execução paralela e integração:** processa consultas em paralelo entre múltiplos nós computacionais, aceita clientes SQL via *drivers* JDBC/ODBC, integra-se a ferramentas de *Analytics* e ETL e importa grandes volumes de dados do Amazon S3 usando o comando `COPY`.

---

## 4. Amazon DynamoDB — Banco de dados NoSQL

O **Amazon DynamoDB** é um banco de dados NoSQL totalmente gerenciado, altamente escalável e de baixa latência, sem exigência de *schema* relacional rígido.

### Características, estrutura e recursos

- **Escalabilidade e operação:** gerencia automaticamente infraestrutura, particionamento, distribuição de dados/tráfego e replicação entre *Availability Zones*, suportando alto volume de leitura e escrita.
- **Modelos NoSQL e estrutura de dados:** entre modelos NoSQL (chave-valor, documento, grafo e *wide-column*), atua principalmente como chave-valor e documento. As tabelas usam chave primária (*Primary Key* — como *Partition Key* e opcionalmente *Sort Key*) e atributos flexíveis dos tipos **Scalar** (*String*, *Number*, etc.), **List** e **Map**.
- **Segurança:** integra-se ao IAM e oferece controle de acesso granular (*Fine-Grained Access Control*) até o nível de itens e atributos.
- **DynamoDB Streams:** captura alterações nas tabelas (inserções, atualizações e exclusões), apoiando processamento em tempo real e arquiteturas orientadas a eventos.

---

## 5. OLTP vs. OLAP

| Critério | OLTP (*Online Transaction Processing*) | OLAP (*Online Analytical Processing*) |
| :--- | :--- | :--- |
| **Tipo de operação** | Inserções, atualizações, exclusões e consultas simples | Consultas analíticas complexas e consolidação de grandes volumes |
| **Objetivo** | Operações do dia a dia da aplicação | Relatórios gerenciais, BI e análises históricas |
| **Exemplo** | Registrar um pedido ou consultar o preço de um produto | Analisar vendas de todos os produtos nos últimos cinco anos |
| **Serviço típico** | Amazon RDS | Amazon Redshift |

> [!tip] Regra rápida para questões de cenário
> - Banco SQL gerenciado $\rightarrow$ **Amazon RDS**
> - Alta disponibilidade e *failover* automático no RDS $\rightarrow$ **Multi-AZ**
> - Escalar consultas de leitura $\rightarrow$ **Read Replicas**
> - *Data Warehouse* para análises OLAP em grandes volumes $\rightarrow$ **Amazon Redshift**
> - Banco NoSQL de baixa latência e alta escala $\rightarrow$ **Amazon DynamoDB**
> - Capturar mudanças em itens da tabela NoSQL $\rightarrow$ **DynamoDB Streams**

---

## 6. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Qual serviço de banco de dados da AWS é mais indicado para aplicações tradicionais de processamento de transações (OLTP)?**
   - A. Amazon Redshift
   - B. Amazon Relational Database Service (Amazon RDS)
   - C. Amazon Glacier
   - D. Elastic Database

2. **Qual serviço de banco de dados da AWS é mais indicado para bancos de dados não relacionais (NoSQL)?**
   - A. Amazon Redshift
   - B. Amazon Relational Database Service (Amazon RDS)
   - C. Amazon Glacier
   - D. Amazon DynamoDB

3. **Em um site de mídia com uma instância EC2 rodando MySQL, você recomenda migrar para o Amazon RDS Multi-AZ para resiliência. Sabendo que ~99% do tráfego é de leitura de artigos e ~1% é de escrita, o que recomendar para melhorar o desempenho?**
   - A. Apontar a *connection string* de escrita para a instância secundária do Multi-AZ.
   - B. Apontar a *connection string* de escrita para a instância primária do Multi-AZ.
   - C. Usar *Read Replicas* e distribuir o tráfego de leitura entre várias réplicas.
   - D. Migrar o MySQL para o Amazon Redshift pelo armazenamento colunar.

4. **Qual serviço da AWS é mais indicado para processamento analítico online (OLAP)?**
   - A. Amazon Redshift
   - B. Amazon Relational Database Service (Amazon RDS)
   - C. Amazon Glacier
   - D. Amazon DynamoDB

5. **Em uma instância Amazon RDS com backups automatizados, um membro da equipe apaga acidentalmente uma tabela importante durante manutenção. Como recuperar os dados minimizando a indisponibilidade?**
   - A. Executar uma operação de *undo* para recuperar a tabela.
   - B. Restaurar o banco de dados a partir de um *snapshot* automatizado recente.
   - C. Restaurar apenas a tabela excluída diretamente do *snapshot* do banco.
   - D. Os dados não podem ser recuperados.

6. **Quais mecanismos de banco de dados do Amazon RDS oferecem suporte à implantação Multi-AZ?**
   - A. Todos eles.
   - B. Microsoft SQL Server, MySQL e Oracle.
   - C. Oracle, Amazon Aurora e PostgreSQL.
   - D. MySQL.

7. **Quais mecanismos de banco de dados do Amazon RDS oferecem suporte a *Read Replicas*?**
   - A. Microsoft SQL Server e Oracle.
   - B. MySQL, MariaDB, PostgreSQL e Aurora.
   - C. Aurora, Microsoft SQL Server e Oracle.
   - D. MySQL e PostgreSQL.

8. **Durante testes de um sistema de pedidos em múltiplas AZs, a equipe quer verificar o comportamento da aplicação em um *failover* do banco. Como habilitar esse teste?**
   - A. Forçar um *failover* Multi-AZ entre AZs reinicializando a instância primária pelo console do Amazon RDS.
   - B. Encerrar a instância, criar outra e atualizar a *connection string*.
   - C. Abrir um chamado no suporte da AWS pedindo um *failover*.
   - D. Não é possível testar um *failover*.

9. **Você recebe um alerta via CloudWatch/SNS informando que a instância primária do RDS (com Multi-AZ habilitado) ficou indisponível de madrugada. O que fazer para garantir o *failover* rápido?**
   - A. Atualizar o DNS manualmente para o IP da instância secundária.
   - B. Conectar via SSH e alterar *connection strings* para a secundária.
   - C. Criar *snapshot* da secundária, subir nova instância e trocar a *connection string*.
   - D. Nenhuma ação manual é necessária: a aplicação usa o *endpoint* do banco, que a AWS atualiza automaticamente para a nova instância primária.

10. **Uma pequena empresa sem DBA dedicado precisa instalar rapidamente o Microsoft SQL Server Enterprise Edition no Amazon RDS para uma aplicação interna de contabilidade. O que fazer?**
    - A. Criar uma instância RDS com SQL Server Enterprise Edition usando *Bring Your Own License* (BYOL).
    - B. Provisionar o SQL Server Enterprise Edition usando *License Included* no console do Amazon RDS.
    - C. O SQL Server Enterprise Edition só está disponível via CLI.
    - D. Não é possível usar SQL Server Enterprise Edition no RDS; deve ir para uma EC2 dedicada.

11. **Para uma aplicação corporativa com acessos ocasionais ao longo do dia, qual tipo de armazenamento escolher como padrão no RDS?**
    - A. *Magnetic Storage* (armazenamento magnético).
    - B. *General Purpose SSD* (SSD de uso geral).
    - C. *Provisioned IOPS SSD* (SSD com IOPS provisionadas).
    - D. *Storage Area Network* (SAN).

12. **Qual tecnologia é mais indicada para armazenar o estado das sessões de centenas de milhares de usuários simultâneos em um e-commerce?**
    - A. Banco relacional com Amazon RDS.
    - B. Banco NoSQL com Amazon DynamoDB.
    - C. *Data Warehouse* com Amazon Redshift.
    - D. Amazon S3.

13. **Quais técnicas ajudam a atender aos requisitos de RPO e RTO? (Escolha 3 alternativas)**
    - A. *DB Snapshots*.
    - B. *DB Option Groups*.
    - C. *Read Replicas*.
    - D. Implantação *Multi-AZ*.

14. **No Amazon RDS com Multi-AZ, como distribuir solicitações de leitura para reduzir a carga na instância primária? (Escolha 2 alternativas)**
    - A. Apontar a *connection string* dos clientes para o nó secundário nas leituras e deixar escritas na primária.
    - B. O RDS envia automaticamente escritas para a primária e leituras para a secundária.
    - C. Adicionar uma *Read Replica* e configurar a aplicação para usá-la nas leituras.
    - D. Usar Amazon ElastiCache para dados acessados com frequência e atualizar a aplicação para consultá-lo.

15. **Quais ações executar para proteger os dados de um grande sistema de pedidos? (Escolha 3 alternativas)**
    - A. Ajustar permissões do IAM para administradores.
    - B. Configurar *Security Groups* e *Network Access Control Lists* (NACLs) para restringir o acesso de rede.
    - C. Criar usuários no banco e conceder permissões específicas a objetos do banco.
    - D. Instalar antivírus diretamente na instância Amazon RDS.

16. **Um site com RDS MySQL terá um pico de tráfego após uma campanha na TV. Como preparar o banco? (Escolha 3 alternativas)**
    - A. Escalar verticalmente selecionando uma classe de instância maior.
    - B. Criar *Read Replicas* para leituras e atualizar a aplicação para utilizá-las.
    - C. Migrar de volumes magnéticos para *General Purpose SSD*.
    - D. Migrar para o Amazon Redshift pelo armazenamento colunar.

17. **Em uma tabela do DynamoDB com metadados de milhões de fotos, qual operação recupera os atributos correspondentes aos registros?**
    - A. *Scan*.
    - B. *Search*.
    - C. *Query*.
    - D. *Find*.

18. **Em uma tabela do DynamoDB para mensagens de chat com `Username` (String), `Timestamp` (Number) e `Message` (String), quais atributos usar como *Partition Key* e *Sort Key*, respectivamente?**
    - A. `Username` e `Timestamp`.
    - B. `Username` e `Message`.
    - C. `Timestamp` e `Message`.
    - D. `Message` e `Timestamp`.

19. **Quais afirmações sobre tabelas do Amazon DynamoDB são verdadeiras? (Escolha 2 alternativas)**
    - A. *Global Secondary Indexes* (GSI) só podem ser criados na criação da tabela.
    - B. *Local Secondary Indexes* (LSI) só podem ser criados na criação da tabela.
    - C. Só é possível criar um índice secundário global por tabela.
    - D. Só é possível criar um índice secundário local por tabela.

20. **Quais cenários são adequados para o Amazon Redshift? (Escolha 2 alternativas)**
    - A. Banco transacional de e-commerce com alto volume de pedidos.
    - B. Banco de relatórios para análises gerenciais e operacionais de *back-office*.
    - C. *Data Warehouse* para consolidar dados de várias fontes distintas.
    - D. Gerenciar estado de sessões e perfis de milhares de usuários simultâneos.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **B** — O **Amazon RDS** atende cargas relacionais transacionais (OLTP).
> 2. **D** — O **Amazon DynamoDB** é o serviço de banco de dados NoSQL da AWS.
> 3. **C** — **Read Replicas** escalam leituras e aliviam a carga em cenários majoritariamente de leitura.
> 4. **A** — O **Amazon Redshift** é o *Data Warehouse* voltado a análises complexas (OLAP).
> 5. **B** — Restaurar a partir de um *snapshot* é a forma padrão de recuperar dados removidos em nível de banco/instância no RDS.
> 6. **A** — No material de referência, todos os mecanismos suportados pelo RDS oferecem suporte a Multi-AZ.
> 7. **B** — No material de referência, MySQL, MariaDB, PostgreSQL e Aurora suportam *Read Replicas*.
> 8. **A** — Reinicializar a instância primária de um RDS Multi-AZ com a opção de *failover* força a alternância entre AZs para testes.
> 9. **D** — O *endpoint* DNS permanece o mesmo e é atualizado automaticamente pela AWS após o *failover* Multi-AZ.
> 10. **B** — Com *License Included*, a AWS fornece o licenciamento sem exigir que a empresa gerencie ou traga licença própria.
> 11. **B** — *General Purpose SSD* é a escolha padrão equilibrada para cargas de uso geral e acessos ocasionais.
> 12. **B** — O **DynamoDB** oferece baixa latência e alta escalabilidade para sessões de muitos usuários simultâneos.
> 13. **A, C e D** — *DB Snapshots*, *Read Replicas* e *Multi-AZ* apoiam estratégias de RPO e RTO.
> 14. **C e D** — Usar *Read Replicas* (para leituras) e *ElastiCache* (para cache) reduz a carga sobre a instância principal.
> 15. **A, B e C** — Controle via IAM, restrição de rede com *Security Groups*/NACLs e permissões granulares no banco são boas práticas de segurança.
> 16. **A, B e C** — Escalar verticalmente, adicionar *Read Replicas* e usar *General Purpose SSD* ajudam a absorver o aumento de carga.
> 17. **C** — *Query* consulta itens de forma direcionada por chave primária (e *Scan* varre a tabela inteira, sendo mais custoso/lento para buscas pontuais).
> 18. **A** — `Username` agrupa/distribui por usuário (*Partition Key*) e `Timestamp` ordena cronologicamente as mensagens (*Sort Key*).
> 19. **B e D** — *Local Secondary Indexes* (LSI) só podem ser criados na criação da tabela e têm limite específico por tabela (ao contrário de GSIs, que podem ser criados/adicionados após a criação da tabela).
> 20. **B e C** — Relatórios gerenciais/operacionais e consolidação de dados em *Data Warehouse* são casos de uso típicos do Redshift.

---

## 7. Referências oficiais

- [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
- [Amazon Redshift Documentation](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html)
- [Amazon DynamoDB Documentation](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)
