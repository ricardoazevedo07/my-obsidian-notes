---
tags:
- aws
- saa-c03
- s3
- glacier
- armazenamento-de-objetos
- obsidian
aliases:
- Amazon S3 e Amazon Glacier
- Armazenamento de Objetos AWS - S3 e Glacier
---

# Armazenamento de Objetos na AWS — Amazon S3 e Amazon Glacier

> [!abstract] Objetivo do capítulo
> Consolidar os fundamentos, modelo de armazenamento, classes de armazenamento, segurança, consistência, replicação, eventos e *Amazon Glacier* do **Amazon S3** para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Fundamentos do Amazon S3 e armazenamento de objetos

O **Amazon Simple Storage Service (S3)** é o serviço central de armazenamento de objetos (*object storage*) da AWS, permitindo armazenar volumes praticamente ilimitados de dados com altíssima durabilidade (projetado para **11 noves — 99,999999999%** — de durabilidade anual de objetos e **4 noves — 99,99%** de disponibilidade no *Standard*).

### Diferença entre *Object Storage*, *Block Storage* e *File Storage*

| Tipo de armazenamento | Nível de gerenciamento | Organização / Acesso |
| :--- | :--- | :--- |
| **Object Storage** (*Amazon S3*) | Nível de aplicação via *API* *REST* sobre *HTTP* | Objetos contendo **dados** e **metadados**, identificados por chaves (*keys*) dentro de *buckets* |
| **Block Storage** (*ex.: Amazon EBS*) | Nível de sistema operacional / dispositivo (*SCSI*, *Fibre Channel*) | Blocos endereçáveis numerados; adequado para sistemas de arquivos montados em instâncias *EC2* |
| **File Storage** | Nível de sistema operacional (*NFS*, *CIFS*) | Arquivos e pastas compartilhados em hierarquia tradicional |

### *Buckets*, objetos, *keys* e acesso

- ***Buckets*:** contêineres de objetos criados em uma região específica da AWS (dados não saem da região a menos que sejam copiados explicitamente). Nomes de *bucket* precisam ser globalmente únicos e podem corresponder ao *hostname* ao hospedar um *website* estático.
- **Objetos e *keys*:** arquivos de até **5 TB** com dados e metadados, identificados por uma *key* (podendo usar prefixos e delimitadores como `/` para navegação hierárquica). Cada objeto possui um *URL* único formado pelo *endpoint*, nome do *bucket* e *key* (ex.: em `https://bucket1.abc.com.s3.amazonaws.com/folderx/myfile.doc`, o *bucket* é `bucket1.abc.com` e a *key* é `folderx/myfile.doc`).
- **Interfaces e casos de uso:** *API* *REST* (*GET*, *PUT*, *POST*, *DELETE*), *SDKs*, *AWS CLI* e *Console*. Casos de uso comuns incluem *backup* e arquivamento, conteúdo *web*, *big data analytics*, hospedagem de *websites* estáticos, aplicações móveis/*cloud-native* e *disaster recovery* (*DR*) — **não** é indicado para sistema de arquivos montado em *EC2* nem banco de dados primário.
- **Consistência e durabilidade:** alta durabilidade ocorre pela replicação automática dentro da região. O modelo é *eventually consistent* (*consistência eventual*), com *read-after-write consistency* para *PUTs* de novos objetos; leituras (*GET*/*LIST*) após *DELETE* ou sobrescrita (*overwrite PUT* em *key* existente) podem retornar dados antigos/desatualizados até a propagação completa.

---

## 2. Classes de armazenamento e *Lifecycle Management*

| Classe / Serviço | Caso de uso e características |
| :--- | :--- |
| **S3 Standard** | Uso geral com alta durabilidade, alto desempenho e baixa latência |
| **S3 Standard – Infrequent Access (*Standard-IA*)** | Dados acessados com menos frequência, mantendo desempenho e disponibilidade quando acessados (ex.: documentos ativos por ~30 dias e depois acessados raramente, mas exigindo disponibilidade em minutos) |
| **S3 Reduced Redundancy Storage (*RRS*)** | Menor redundância e menor custo para dados facilmente reproduzíveis |
| **Amazon Glacier** (*classe ou serviço*) | Arquivamento e *backups* de longo prazo raramente acessados com menor custo, aceitando tempo de restauração de **3 a 5 horas** (no serviço standalone, armazena *archives* de até **40 TB** em *vaults*, até 1.000 *vaults*, com suporte a *Vault Lock* para conformidade) |

- ***Object Lifecycle Management*:** regras configuradas no console ou *API* para transicionar objetos entre classes de armazenamento ao longo do tempo ou expirar/excluir objetos após determinado período (ex.: *Glacier* após 1 ano e exclusão após 7 anos).

---

## 3. Segurança, proteção contra exclusão, replicação e eventos

- **Criptografia:** em trânsito via *HTTPS* e em repouso via *Server-Side Encryption* (*SSE-S3*, *SSE-KMS*, *SSE-C*) ou *Client-Side Encryption* (cifra os dados antes do envio).
- **Controle de acesso e *Pre-signed URLs*:** objetos são privados por padrão; o acesso pode ser controlado via *Bucket Policies*, *IAM Policies*, *ACLs* (por IP, conta *AWS*, prefixo de objeto etc.) e *Pre-signed URLs* (acesso temporário para *download* ou proteção de mídia/*web scraping*).
- **Proteção contra exclusão e *Cross-Region Replication* (*CRR*):** **Versioning** mantém múltiplas versões de um objeto e é pré-requisito para *CRR* (que exige *Versioning* habilitado nos *buckets* de origem e destino e permissão *IAM* para o *S3* replicar objetos); **MFA Delete** adiciona proteção extra contra exclusão. *CRR* ajuda em latência regional e conformidade/replicação entre regiões, mas **não** substitui proteção contra exclusão acidental/maliciosa sozinha.
- ***Logs*, *Multipart Upload*, *Range GETs* e *Event Notifications*:** *Server Access Logs* registram solicitante, objeto, ação e resposta; *Multipart Upload* acelera envios de objetos grandes; *Range GETs* baixam partes de um objeto ou *archive*; *Event Notifications* no nível do *bucket* disparam *Amazon SNS*, *Amazon SQS* ou *AWS Lambda* em eventos como criação ou exclusão de objetos.

> [!important] Atenção para a prova
> O **Amazon S3** replica dados automaticamente **dentro de uma região** (não entre regiões por padrão, a menos que você configure *Cross-Region Replication*). Além disso, o **Amazon S3** não deve ser usado como sistema de arquivos montado em *EC2* nem como banco de dados primário.

> [!tip] Regra rápida para questões de cenário
> - Acesso pouco frequente após ~30 dias, mas disponível em minutos $\rightarrow$ **S3 Standard-IA**
> - Arquivamento de longo prazo com recuperação em **3 a 5 horas** $\rightarrow$ **Amazon Glacier**
> - Proteger contra exclusão acidental/indevida $\rightarrow$ **Versioning** e **MFA Delete** (pré-requisitos incluem *Versioning* para *CRR*)
> - Garantir que dados sejam criptografados antes de sair da origem $\rightarrow$ **Client-side encryption**
> - Notificar *SNS*, *SQS* ou *Lambda* ao criar/excluir objetos $\rightarrow$ **S3 Event Notifications**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **De que maneiras o armazenamento de objetos do *Amazon Simple Storage Service* (*Amazon S3*) difere do armazenamento em bloco (*block*) e em arquivo (*file*)? (Escolha 2 respostas.)**
- A. O *Amazon S3* armazena dados em blocos de tamanho fixo.
- B. Objetos são identificados por um endereço numerado.
- C. Objetos podem ter qualquer tamanho (até o limite suportado de 5 TB por objeto).
- D. Objetos contêm tanto dados quanto metadados.
- E. Objetos são armazenados em *buckets*.

2. **Quais das alternativas a seguir NÃO são casos de uso apropriados para o *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 2 respostas.)**
- A. Armazenar conteúdo *web*
- B. Armazenar um sistema de arquivos montado em uma instância do *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- C. Armazenar *backups* de um banco de dados relacional
- D. Armazenamento primário para um banco de dados
- E. Armazenar *logs* para *analytics*

3. **Quais são algumas das principais características do *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 3 respostas.)**
- A. Todos os objetos possuem uma *URL*.
- B. O *Amazon S3* pode armazenar quantidades ilimitadas de dados.
- C. Objetos são legíveis publicamente por padrão (*world-readable*).
- D. O *Amazon S3* usa uma *Application Program Interface* (*API*) *REST* (*Representational State Transfer*).
- E. Você deve pré-alocar o armazenamento em um *bucket*.

4. **Quais recursos podem ser usados para restringir o acesso a dados do *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 3 respostas.)**
- A. Habilitar a hospedagem de *website* estático no *bucket*.
- B. Criar uma *pre-signed URL* para um objeto.
- C. Usar uma *Access Control List* (*ACL*) do *Amazon S3* em um *bucket* ou objeto.
- D. Usar uma política de ciclo de vida (*lifecycle policy*).
- E. Usar uma política de *bucket* do *Amazon S3* (*bucket policy*).

5. **Sua aplicação armazena dados críticos no *Amazon Simple Storage Service* (*Amazon S3*), que precisam ser protegidos contra exclusão acidental ou intencional. Como esses dados podem ser protegidos? (Escolha 2 respostas.)**
- A. Usar *cross-region replication* para copiar os dados para outro *bucket* automaticamente.
- B. Configurar um *vault lock*.
- C. Habilitar o versionamento (*versioning*) no *bucket*.
- D. Usar uma política de ciclo de vida (*lifecycle policy*) para migrar os dados para o *Amazon Glacier*.
- E. Habilitar o *MFA Delete* no *bucket*.

6. **Sua empresa armazena documentos no *Amazon Simple Storage Service* (*Amazon S3*), mas quer minimizar custos. A maioria dos documentos é usada ativamente por apenas cerca de um mês e, depois, com muito menos frequência. No entanto, todos os dados precisam estar disponíveis em poucos minutos quando solicitados. Como você pode atender a esses requisitos?**
- A. Migrar os dados para o *Amazon S3 Reduced Redundancy Storage* (*RRS*) após 30 dias.
- B. Migrar os dados para o *Amazon Glacier* após 30 dias.
- C. Migrar os dados para o *Amazon S3 Standard – Infrequent Access* (*IA*) após 30 dias.
- D. Ativar o versionamento e, em seguida, migrar a versão mais antiga para o *Amazon Glacier*.

7. **Como os dados são armazenados no *Amazon Simple Storage Service* (*Amazon S3*) para obter alta durabilidade?**
- A. Os dados são replicados automaticamente para outras regiões.
- B. Os dados são replicados automaticamente dentro de uma região.
- C. Os dados são replicados apenas se o versionamento estiver ativado no *bucket*.
- D. Os dados recebem *backup* automático em fita e são restaurados se necessário.

8. **Com base na *URL* a seguir do *Amazon Simple Storage Service* (*Amazon S3*), qual das afirmações está correta?**
`https://bucket1.abc.com.s3.amazonaws.com/folderx/myfile.doc`
- A. O objeto `myfile.doc` está armazenado na pasta `folderx` no *bucket* `bucket1.abc.com`.
- B. O objeto `myfile.doc` está armazenado no *bucket* `bucket1.abc.com`.
- C. O objeto `folderx/myfile.doc` está armazenado no *bucket* `bucket1.abc.com`.
- D. O objeto `myfile.doc` está armazenado no *bucket* `bucket1`.

9. **Para ter um registro de quem acessou seus dados no *Amazon Simple Storage Service* (*Amazon S3*) e de onde, o que você deve fazer?**
- A. Habilitar o versionamento no *bucket*.
- B. Habilitar a hospedagem de *website* no *bucket*.
- C. Habilitar *server access logs* no *bucket*.
- D. Criar uma política de *bucket* do *AWS Identity and Access Management* (*IAM*).
- E. Habilitar *logs* do *Amazon CloudWatch*.

10. **Quais são alguns motivos para habilitar a *cross-region replication* em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 2 respostas.)**
- A. Você quer um *backup* dos seus dados em caso de exclusão acidental.
- B. Você tem um conjunto de usuários ou clientes que podem acessar o segundo *bucket* com menor latência.
- C. Por motivos de conformidade, você precisa armazenar os dados em um local a pelo menos 300 milhas da primeira região.
- D. Seus dados precisam de pelo menos cinco noves de durabilidade.

11. **Sua empresa exige que todos os dados enviados para armazenamento externo sejam criptografados antes de serem enviados. Qual solução de criptografia do *Amazon Simple Storage Service* (*Amazon S3*) atenderá a esse requisito?**
- A. *Server-Side Encryption* (*SSE*) com chaves gerenciadas pela *AWS* (*SSE-S3*)
- B. *SSE* com chaves fornecidas pelo cliente (*SSE-C*)
- C. *Client-side encryption* com chaves gerenciadas pelo cliente
- D. *Server-side encryption* com chaves do *AWS Key Management Service* (*AWS KMS*) (*SSE-KMS*)

12. **Você tem uma aplicação *web* popular que acessa dados armazenados em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*). Você espera que o acesso seja altamente intensivo em leitura, com taxas esperadas de até 500 *GETs* por segundo a partir de vários clientes. Como você pode aumentar o desempenho e a escalabilidade do *Amazon S3* nesse caso?**
- A. Ativar a *cross-region replication* para garantir que os dados sejam entregues de vários locais.
- B. Garantir aleatoriedade no *namespace* incluindo um prefixo de *hash* nos nomes das *keys*.
- C. Ativar o registro de *server access logs*.
- D. Garantir que os nomes das *keys* sejam sequenciais para habilitar *pre-fetch*.

13. **O que é necessário antes de habilitar a *cross-region replication* em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 2 respostas.)**
- A. Habilitar o versionamento (*versioning*) no *bucket*.
- B. Habilitar uma regra de ciclo de vida (*lifecycle rule*) para migrar os dados para a segunda região.
- C. Habilitar a hospedagem de *website* estático.
- D. Criar uma política do *AWS Identity and Access Management* (*IAM*) para permitir que o *Amazon S3* replique objetos em seu nome.

14. **Sua empresa tem 100 TB de registros financeiros que precisam ser armazenados por sete anos por lei. A experiência mostrou que é improvável que qualquer registro com mais de um ano seja acessado. Qual dos planos de armazenamento a seguir atende a essas necessidades da forma mais econômica?**
- A. Armazenar os dados em volumes do *Amazon Elastic Block Store* (*Amazon EBS*) anexados a instâncias `t2.micro`.
- B. Armazenar os dados no *Amazon Simple Storage Service* (*Amazon S3*) com políticas de ciclo de vida (*lifecycle policies*) que alteram a classe de armazenamento para *Amazon Glacier* após um ano e excluem o objeto após sete anos.
- C. Armazenar os dados no *Amazon DynamoDB* e executar um *script* diário para excluir dados com mais de sete anos.
- D. Armazenar os dados no *Amazon Elastic MapReduce* (*Amazon EMR*).

15. **Políticas de *bucket* do *Amazon Simple Storage Service* (*S3 bucket policies*) podem restringir o acesso a um *bucket* do *Amazon S3* e a objetos por quais critérios? (Escolha 3 respostas.)**
- A. Nome da empresa
- B. Intervalo de endereços *IP*
- C. Conta *AWS*
- D. País de origem
- E. Objetos com um prefixo específico

16. **O *Amazon Simple Storage Service* (*Amazon S3*) é um sistema de armazenamento com consistência eventual (*eventually consistent*). Para quais tipos de operações é possível obter dados desatualizados (*stale data*) como resultado da consistência eventual? (Escolha 2 respostas.)**
- A. *GET* após *PUT* de um novo objeto
- B. *GET* ou *LIST* após um *DELETE*
- C. *GET* após sobrescrita *PUT* (*PUT* em uma *key* existente)
- D. *DELETE* após *PUT* de novo objeto

17. **O que deve ser feito para hospedar um *website* estático em um *bucket* do *Amazon Simple Storage Service* (*Amazon S3*)? (Escolha 3 respostas.)**
- A. Configurar o *bucket* para hospedagem estática e especificar um documento de índice (*index*) e de erro (*error*).
- B. Criar um *bucket* com o mesmo nome do *website*.
- C. Habilitar o *File Transfer Protocol* (*FTP*) no *bucket*.
- D. Tornar os objetos no *bucket* legíveis publicamente (*world-readable*).
- E. Habilitar *HTTP* no *bucket*.

18. **Você tem arquivos de mídia valiosos hospedados na *AWS* e quer que sejam entregues apenas a usuários autenticados da sua aplicação *web*. Você está preocupado que seu conteúdo possa ser roubado e distribuído gratuitamente. Como você pode proteger seu conteúdo?**
- A. Usar hospedagem *web* estática.
- B. Gerar *pre-signed URLs* para o conteúdo na aplicação *web*.
- C. Usar políticas do *AWS Identity and Access Management* (*IAM*) para restringir o acesso.
- D. Usar *logging* para rastrear seu conteúdo.

19. **O *Amazon Glacier* é adequado para dados que atendem a quais características? (Escolha 2 respostas.)**
- A. São acessados com pouca frequência ou raramente
- B. Precisam estar disponíveis imediatamente quando necessários
- C. Ficam disponíveis após um período de restauração de três a cinco horas
- D. São apagados com frequência em até 30 dias

20. **Quais afirmações sobre o *Amazon Glacier* são verdadeiras? (Escolha 3 respostas.)**
- A. O *Amazon Glacier* armazena dados em objetos que ficam dentro de *archives*.
- B. *Archives* do *Amazon Glacier* são identificados por nomes de *key* especificados pelo usuário.
- C. *Archives* do *Amazon Glacier* levam de três a cinco horas para serem restaurados.
- D. *Vaults* do *Amazon Glacier* podem ser bloqueados (*locked*).
- E. O *Amazon Glacier* pode ser usado como um serviço independente (*standalone*) e como uma classe de armazenamento do *Amazon S3*.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **C e D** — Objetos no *S3* podem ter tamanhos variados (até 5 TB) e contêm tanto dados quanto metadados.
> 2. **B e D** — O *Amazon S3* não serve como sistema de arquivos montado em *EC2* nem como banco de dados primário.
> 3. **A, B e D** — Objetos têm *URL* própria, o *S3* comporta volumes escaláveis/praticamente ilimitados de dados e opera via *API* *REST*.
> 4. **B, C e E** — *Pre-signed URLs*, *ACLs* e *Bucket Policies* controlam/restringem o acesso aos dados.
> 5. **C e E** — **Versioning** e **MFA Delete** ajudam a proteger contra exclusão acidental ou indevida.
> 6. **C** — **S3 Standard – Infrequent Access (IA)** reduz custos para dados acessados com pouca frequência após ~30 dias mantendo disponibilidade rápida quando acessados.
> 7. **B** — O *S3* replica os dados automaticamente dentro da região para alta durabilidade.
> 8. **C** — No *URL* `https://bucket1.abc.com.s3.amazonaws.com/folderx/myfile.doc`, o *bucket* é `bucket1.abc.com` e a *key* do objeto é `folderx/myfile.doc`.
> 9. **C** — **Server access logs** registram requisições feitas ao *bucket* (quem acessou, de onde, operação e resposta).
> 10. **B e C** — *Cross-Region Replication* (*CRR*) ajuda a reduzir latência para usuários de outra região e a atender requisitos geográficos/de conformidade.
> 11. **C** — **Client-side encryption** criptografa os dados antes de enviá-los ao destino.
> 12. **B** — Incluir prefixos variados/aleatórios (como *hash*) nos nomes das *keys* ajuda a distribuir requisições de forma equilibrada sob alto volume de leitura.
> 13. **A e D** — É necessário habilitar **versioning** e configurar permissões *IAM* para o *S3* realizar a replicação.
> 14. **B** — Uma política de *lifecycle* movendo para *Glacier* após 1 ano e expirando após 7 anos atende ao requisito legal com baixo custo.
> 15. **B, C e E** — *Bucket policies* podem restringir acesso por faixa de *IP*, conta *AWS* e prefixo de objeto.
> 16. **B e C** — Sob consistência eventual no *S3*, leituras (*GET*/*LIST*) após *DELETE* ou após sobrescrita (*overwrite PUT*) podem retornar dados antigos temporariamente.
> 17. **A, B e D** — Hospedar *website* estático no *S3* envolve configurar *static website hosting* com documentos de índice/erro, usar nome correspondente ao *website* e tornar os objetos legíveis publicamente.
> 18. **B** — **Pre-signed URLs** concedem acesso temporário e controlado para usuários autenticados baixarem objetos.
> 19. **A e C** — O *Amazon Glacier* é indicado para dados raramente acessados com tempo de recuperação de 3 a 5 horas.
> 20. **C, D e E** — *Archives* levam de 3 a 5 horas para restaurar, *vaults* podem ser bloqueados (*Vault Lock*) e o *Glacier* pode ser usado como serviço independente ou classe de armazenamento do *S3*.

---

## 6. Referências oficiais

- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Amazon S3 Bucket Policy Examples](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html)
- [Amazon S3 Cross-Region Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [Amazon Glacier Documentation](https://docs.aws.amazon.com/amazonglacier/latest/dev/introduction.html)