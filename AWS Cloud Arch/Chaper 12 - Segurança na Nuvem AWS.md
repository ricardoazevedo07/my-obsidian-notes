---
tags:
- aws
- seguranca-na-nuvem
- shared-responsibility
- iam
- vpc
- kms
- obsidian
aliases:
- Segurança na Nuvem AWS
- Modelo de Responsabilidade Compartilhada e Segurança AWS
---

# Segurança na Nuvem AWS

> [!abstract] Objetivo do capítulo
> Consolidar os fundamentos de **segurança na nuvem AWS** (modelo de *defense in depth*, *Shared Responsibility Model*, credenciais, *MFA*, *CloudTrail*, criptografia em trânsito e em repouso, segurança por serviço e *exam essentials*) para revisão e memorização.

---

## 1. Modelo de Segurança e Nível de Conta

Na AWS, a segurança segue uma abordagem de ***defense in depth*** (defesa em profundidade), combinando controles em várias camadas.

- **Modelo de Responsabilidade Compartilhada (*Shared Responsibility Model*):** a AWS protege a infraestrutura subjacente da nuvem (*data centers*, *hardware*, rede física e hipervisores), e o cliente protege o que envia ou conecta a ela (dados, sistemas operacionais convidados, configurações de rede, permissões e aplicações).
- **Credenciais de conta:** incluem senhas, chaves criptográficas, assinaturas digitais e certificados.
  - **Senhas:** exigidas para conta *root*, usuários *IAM*, fóruns e *Support Center* (gerenciáveis em *Security Credentials*).
  - **MFA (*Multi-Factor Authentication*):** adiciona um fator físico/de posse (código de 6 dígitos de uso único compatível com **TOTP**, *RFC 6238*) ao fator de conhecimento (senha).
  - **Access Keys:** par composto por *Access Key ID* (*AKI*) e *Secret Access Key* (*SAK*). Requisições de API devem ser assinadas (versão mais recente citada no texto: **Signature Version 4**, usando **HMAC-SHA-256**). Evite embutir chaves no código; prefira *IAM roles*/*instance profiles* em frotas *EC2*.
- **AWS CloudTrail:** registra chamadas de API na conta e entrega arquivos de *log* para um *bucket* do *Amazon S3*, garantindo visibilidade e auditoria.

---

## 2. Segurança por Serviço e Domínio

### Computação (*Compute*)

- **Amazon EC2:** suporta pares de chaves *RSA 2048 SSH-2*. Em *Linux*, a chave privada autentica via *SSH*; em *Windows*, descriptografa a senha de *Administrator* para acesso via *RDP*. Não permite *spoofing* de *IP*/*MAC* nem *sniffing* entre instâncias em modo promíscuo; varreduras de porta não autorizadas violam a *Acceptable Use Policy*.
- **Amazon EBS:** replica dados automaticamente dentro da mesma *Availability Zone* (sem custo adicional) e suporta criptografia de volumes e *snapshots* com **AES-256** nos servidores que hospedam as instâncias *EC2*.

### Rede (*Networking*)

- **Elastic Load Balancing:** usa conjuntos de cifras pré-definidos para negociação *TLS* e permite identificar o *IP* de origem do cliente em *HTTPS* ou *TCP*.
- **Amazon VPC:** isola redes virtuais com endereços privados (*RFC 1918*), *security groups* (*stateful*), *network ACLs* (*stateless*), tabelas de rotas e *gateways*. Suporta *tenancy* dedicada (*Dedicated tenancy*) para *hardware* de um único cliente.
- **Amazon CloudFront:** distribui conteúdo com baixa latência via *edge locations*, usando *Origin Access Identities* para proteger objetos no *S3* e *signed URLs* para controlar *downloads*.

### Armazenamento (*Storage*)

| Serviço | Transporte e criptografia | Observações de segurança |
| :--- | :--- | :--- |
| **Amazon S3** | *Endpoints* com *SSL*/*HTTPS*; múltiplos métodos de criptografia em repouso (*SSE* com **AES-256**) | Acesso restrito por padrão aos donos de *buckets* e objetos |
| **Amazon Glacier** | *Endpoints* com *SSL*; criptografia automática **AES-256** | Armazenamento durável e imutável de baixo custo |
| **AWS Storage Gateway** | Transferência assíncrona via *SSL*; armazenado criptografado no *S3* (**AES-256**) | Integra *appliance* local ao armazenamento em nuvem |

### Bancos de Dados (*Database*)

- **Amazon DynamoDB:** *NoSQL* gerenciado com permissões em nível de itens e atributos; pode combinar com *AWS KMS* ou criptografia no lado do cliente antes de gravar.
- **Amazon RDS:** *security groups* de *DB* negam acesso por padrão; suporta *Multi-AZ*, *SSL* em trânsito e criptografia em repouso para todos os motores.
- **Amazon Redshift:** *data warehouse* com *security groups*, permissões por *cluster* e criptografia de blocos **AES-256** em arquitetura de **quatro níveis** de chaves (*data encryption keys*, *database key*, *cluster key* e *master key*).
- **Amazon ElastiCache:** *cache* em memória controlado por *Cache Security Groups* (estilo *firewall*).

### Serviços de Aplicação, Análise, Identidade e Aplicações

- **SQS e SNS:** *SQS* controla acesso via conta AWS ou *IAM* (dados não são criptografados pela AWS por padrão, exigindo criptografia do cliente); *SNS* restringe publicação e assinatura por políticas de tópico.
- **EMR:** cria *security groups* separados para nós *master* e *slave*, pode rodar em *VPC* e permite criptografar dados antes do *S3* (com etapa de descriptografia no *job flow*).
- **Kinesis:** controle de acesso via *IAM* e *API* exclusivamente via *SSL*.
- **IAM:** nega acesso por padrão; *roles* concedem permissões temporárias sem vincular a um usuário fixo.
- **Amazon Cognito:** integra provedores públicos (*Amazon*, *Google*, *Facebook*) via *OAuth*/*OpenID Connect* para emitir credenciais temporárias de privilégio limitado.
- **Amazon WorkSpaces:** transmite área de trabalho via **PCoIP** (pixels comprimidos e criptografados), com suporte a *Active Directory* e *MFA* via *RADIUS* (*PAP*, *CHAP*, *MS-CHAP1*, *MS-CHAP2*).

---

## 3. Pontos Essenciais para Prova (*Exam Essentials*)

- **Criptografia em trânsito:** *endpoints* de serviço suportam *HTTPS*/*SSL*.
- **Criptografia em repouso (citadas no capítulo):** *Amazon S3*, *Amazon EBS*, *Amazon Glacier*, *AWS Storage Gateway*, *Amazon RDS*, *Amazon Redshift* e *Amazon WorkSpaces*.
- **Arquitetura resiliente:** projetar para múltiplas regiões e *Availability Zones* (conectadas por enlaces de baixa latência), não apenas para menor custo.
- **Permissões de chave *SSH*:** falhas como `WARNING: UNPROTECTED PRIVATE KEY FILE` indicam permissões inseguras no arquivo da chave privada.

> [!important] Atenção para a prova
> Em *IAM*, um usuário pode ter no máximo **2** *access keys* ativas simultaneamente; *Network ACLs* atuam como *firewall* ***stateless***; e *Amazon EBS* replica dados **dentro da mesma *Availability Zone*** para tolerar falhas de *hardware* local.

---

## 5. Questões de revisão — Parte 1 (Segurança na Nuvem AWS)

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Qual é um processo operacional realizado pela AWS para segurança de dados?**
  - A. Criptografia AES-256 de dados armazenados em qualquer dispositivo de armazenamento compartilhado.
  - B. Descarte/descomissionamento de dispositivos de armazenamento usando práticas padrão do setor.
  - C. Varreduras antivírus em segundo plano de volumes e *snapshots* do *Amazon EBS*.
  - D. Replicação de dados entre várias regiões da AWS.
  - E. Limpeza segura de dados do *Amazon EBS* quando um volume é desmontado.

2. **Você iniciou uma instância *Windows* do *Amazon EC2* e especificou um par de chaves na inicialização. Qual alternativa descreve corretamente como fazer login na instância?**
  - A. Usar o par de chaves do *Amazon EC2* para conectar via *SSH*.
  - B. Usar o certificado *X.509* do usuário *IAM* para fazer login.
  - C. Usar o par de chaves do *Amazon EC2* para descriptografar a senha de administrador e conectar via *RDP* como administrador.
  - D. Um par de chaves não é necessário; basta conectar via *RDP*.

3. **Um *Database security group* controla o acesso de rede a uma instância de banco de dados dentro de uma *VPC* e, por padrão, permite acesso a partir de:**
  - A. Qualquer endereço *IP* nas portas padrão do banco de dados.
  - B. Qualquer endereço *IP* em qualquer porta.
  - C. Nenhum acesso por padrão; qualquer acesso deve ser adicionado explicitamente por regra.
  - D. Acesso para a *connection string* do banco de dados por padrão.

4. **Qual algoritmo de criptografia é usado pelo *Amazon S3* para criptografar dados em repouso com *Server-Side Encryption* (*SSE*)?**
  - A. *AES-256*.
  - B. *RSA 1024*.
  - C. *RSA 2048*.
  - D. *AES-128*.

5. **Quantas *access keys* um usuário do *AWS IAM* pode ter ativas ao mesmo tempo?**
  - A. 0.
  - B. 1.
  - C. 2.
  - D. 3.

6. **Qual é o nome do modelo de segurança adotado pela AWS com seus clientes?**
  - A. Modelo de segredo compartilhado.
  - B. Modelo de responsabilidade compartilhada (*Shared Responsibility Model*).
  - C. Modelo de chave secreta compartilhada.
  - D. Modelo de responsabilidade de chave secreta.

7. **Qual alternativa descreve o esquema usado por um *cluster* do *Amazon Redshift* com *AWS KMS* para criptografar dados em repouso?**
  - A. Arquitetura baseada em chaves de um nível.
  - B. Arquitetura baseada em chaves de dois níveis.
  - C. Arquitetura baseada em chaves de três níveis.
  - D. Arquitetura baseada em chaves de quatro níveis.

8. **Qual opção do *Elastic Load Balancing* garante que o *load balancer* determine qual cifra será usada em uma conexão *SSL*?**
  - A. *Client Server Cipher Suite*.
  - B. *Server Cipher Only*.
  - C. *First Server Cipher*.
  - D. *Server Order Preference*.

9. **Qual tecnologia o *Amazon WorkSpaces* usa para fornecer segurança de dados?**
  - A. *SSL*/*TLS*.
  - B. *AES-256*.
  - C. *PC-over-IP* (*PCoIP*).
  - D. *AES-128*.

10. **Como *Solutions Architect*, como você deve arquitetar sistemas na AWS?**
  - A. Para menor custo.
  - B. Para aproveitar a durabilidade do *Amazon S3*.
  - C. Para aproveitar múltiplas regiões e *Availability Zones*.
  - D. Com *EC2 Auto Scaling* para garantir capacidade sob demanda.

11. **Qual esquema de segurança é usado pelo *token* do *AWS MFA*?**
  - A. *Time-Based One-Time Password* (*TOTP*).
  - B. *Perfect Forward Secrecy* (*PFC*).
  - C. *Ephemeral Diffie Hellman* (*EDH*).
  - D. *Split-Key Encryption* (*SKE*).

12. **Tabelas do *DynamoDB* podem conter dados sensíveis. Quais alternativas protegem o conteúdo de uma tabela *DynamoDB*? (Escolha 2 respostas.)**
  - A. O *DynamoDB* criptografa todos os dados no servidor por padrão sem exigir nada.
  - B. O *DynamoDB* pode armazenar dados criptografados com biblioteca de criptografia no lado do cliente antes de gravar.
  - C. O *DynamoDB* ofusca todos os dados, dispensando criptografia.
  - D. O *DynamoDB* pode ser usado com o *AWS KMS* para criptografar dados antes de armazenar.
  - E. O *DynamoDB* não deve ser usado para dados sensíveis.

13. **Ao conectar via *SSH* a uma instância *Amazon Linux* em *EC2-Classic*, você recebe `WARNING: UNPROTECTED PRIVATE KEY FILE` e o login falha. Qual é a causa?**
  - A. Chave privada incorreta.
  - B. Permissões do arquivo da chave privada inseguras demais para serem confiáveis.
  - C. Regra de *security group* bloqueando a conexão.
  - D. Falta de associação de *security group* à chave privada.

14. **Quais provedores públicos de identidade são suportados pelo *Amazon Cognito Identity*?**
  - A. *Amazon*.
  - B. *Google*.
  - C. *Facebook*.
  - D. Todas as alternativas anteriores.

15. **Qual recurso da AWS permite chamadas à plataforma a partir de uma instância *EC2* sem colocar *access keys* na instância?**
  - A. *IAM instance profile*.
  - B. *IAM groups*.
  - C. *IAM roles*.
  - D. *EC2 key pairs*.

16. **Qual elemento da *Amazon VPC* atua como *firewall stateless*?**
  - A. *Security group*.
  - B. *Network Access Control List* (*ACL*).
  - C. Instância *NAT*.
  - D. *VPC endpoint*.

17. **Qual é a versão mais recente do processo de cálculo de assinatura digital da AWS citada no capítulo?**
  - A. *Signature Version 1*.
  - B. *Signature Version 2*.
  - C. *Signature Version 3*.
  - D. *Signature Version 4*.

18. **Qual é o nome do recurso da *Amazon VPC* que permite iniciar instâncias *EC2* em *hardware* dedicado a um único cliente?**
  - A. *Amazon VPC-based tenancy*.
  - B. *Dedicated tenancy*.
  - C. *Default tenancy*.
  - D. *Host-based tenancy*.

19. **Como o *Amazon EMR* protege o acesso ao *cluster*?**
  - A. Nó *master* e *slaves* iniciados em *VPC*.
  - B. Nó *master* com conexão *VPN* pela chave especificada.
  - C. Nó *master* em *security group* com *SSH*/serviços e nós *slave* em *security group* separado permitindo apenas comunicação com o *master*.
  - D. Nós *master* e *slave* no mesmo *security group* liberando *SSH* e serviços.

20. **Para evitar perda de dados por falha de um único componente de *hardware*, o *Amazon EBS* replica automaticamente os dados do volume para:**
  - A. Mesma *Availability Zone* dentro de uma região.
  - B. Outras *Availability Zones* na mesma região.
  - C. *Availability Zones* na mesma região e em outra região.
  - D. *Availability Zones* na mesma região e em todas as outras regiões.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **B** — Descarte/descomissionamento de mídia com práticas padrão do setor integra os controles operacionais da AWS.
> 2. **C** — Em *Windows*, a chave privada descriptografa a senha de administrador para acesso via *RDP*.
> 3. **C** — *Security groups* de banco de dados negam por padrão e exigem regras explícitas.
> 4. **A** — *SSE* no *Amazon S3* utiliza **AES-256**.
> 5. **C** — Cada usuário *IAM* pode ter até **2** *access keys* ativas simultaneamente.
> 6. **B** — *Shared Responsibility Model* (Modelo de Responsabilidade Compartilhada).
> 7. **D** — O *Amazon Redshift* adota arquitetura de criptografia em **quatro níveis** de chaves.
> 8. **D** — *Server Order Preference* prioriza a ordem de cifras definida no servidor/*load balancer*.
> 9. **C** — *PC-over-IP* (*PCoIP*) transmite o *desktop* codificado e criptografado.
> 10. **C** — Arquitetura resiliente usa múltiplas regiões e *Availability Zones*.
> 11. **A** — *Tokens* *MFA* seguem o padrão **TOTP** (*RFC 6238*).
> 12. **B e D** — Criptografia no cliente antes do envio e uso com *AWS KMS*.
> 13. **B** — Permissões amplas demais no arquivo *PEM*/*chave* fazem o *SSH* rejeitá-lo.
> 14. **D** — *Amazon*, *Google* e *Facebook* são suportados.
> 15. **C** — *IAM roles* (entregues à instância por meio de *instance profile* no contexto *EC2*).
> 16. **B** — *Network ACLs* são *stateless*; *security groups* são *stateful*.
> 17. **D** — **Signature Version 4** (*HMAC-SHA-256*).
> 18. **B** — *Dedicated tenancy*.
> 19. **C** — Segregação de *security groups* entre *master* e *slaves*.
> 20. **A** — Replicação automática ocorre **dentro da mesma *Availability Zone***.

---

