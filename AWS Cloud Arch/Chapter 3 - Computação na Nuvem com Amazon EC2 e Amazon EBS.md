---
tags:
- aws
- saa-c03
- ec2
- ebs
- ams
- security-groups
- spot-instances
- reserved-instances
- obsidian
aliases:
- Computação na Nuvem com Amazon EC2 e Amazon EBS
- Amazon EC2, AMIs, Security Groups e EBS
---

# Computação na Nuvem com Amazon EC2 e Amazon EBS

> [!abstract] Objetivo do capítulo
> Consolidar os fundamentos de computação com **Amazon EC2** (*AMIs*, *instance types*, *bootstrapping*, *security groups*, *metadata*, *pricing options* e *enhanced networking*) e armazenamento em bloco com **Amazon EBS** e ***instance stores*** para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Fundamentos de instâncias *EC2*, *AMIs* e acesso

O **Amazon Elastic Compute Cloud (EC2)** é o serviço principal de computação da AWS. Para iniciar uma instância, você define um ***instance type*** (hardware virtual: *vCPUs*, memória, armazenamento e desempenho de rede) e uma ***AMI* (*Amazon Machine Image*)** (estado inicial do *software*: sistema operacional e aplicações).

- **Quatro fontes de *AMIs*:** *AMIs* genéricas de sistemas operacionais publicadas pela AWS; *AMIs* de parceiros no *AWS Marketplace* com *software* pré-instalado; *AMIs* geradas pelo cliente a partir de instâncias *EC2* existentes; e *AMIs* enviadas a partir de servidores virtuais (via *VM Import/Export*, que também permite exportar instâncias importadas de volta para um ambiente virtual).
- **Acesso pela Internet e rede:** instâncias podem ser acessadas pela *web* via *public DNS name*, *public IP address* ou *Elastic IP address* (além de *private IP addresses* e *ENIs* dentro de uma *Amazon VPC*). *Elastic IP addresses* são cobrados por hora quando **não** estão associados a uma instância em execução (ou conforme regras de alocação/uso).
- **Acesso a instâncias Linux e Windows:** em instâncias *Linux* recém-criadas, usa-se a metade privada do par de chaves (*key pair*) via *SSH*; em instâncias *Windows*, usa-se a metade privada da chave para descriptografar a senha local de *Administrator* e acessar via *RDP*.
- ***Bootstrapping* e *Instance Metadata*:** *bootstrapping* executa um *script* na inicialização para instalar atualizações, aplicações e configurar serviços do *OS*. *Instance metadata* fornece informações sobre a instância (como *instance ID*, *instance type* e *security groups*) por meio de chamada *HTTP* a um endereço *IP* especial a partir da própria instância.

---

## 2. *Security Groups*, *Placement Groups* e opções de cobrança

### *Security Groups* e isolamento físico

- ***Security Groups*:** *firewalls* virtuais aplicados no nível da instância, **negando por padrão** e permitindo regras por direção, porta, protocolo e origem/destino (*CIDR* ou outro *security group*). São **stateful** (respostas a conexões permitidas de saída passam automaticamente sem regra de entrada correspondente) e, quando há múltiplos *security groups* na instância, o efeito é a **união** de todas as regras.
- ***Dedicated Instances* e *Placement Groups*:** *Dedicated Instances* garantem que a instância não compartilhe *host* físico com outros clientes AWS; *Placement Groups* e *Enhanced Networking* ajudam em cenários de *HPC* (*High-Performance Computing*) com maior *PPS* (*Packets Per Second*), menor *jitter* e menor latência.

### Modelos de cobrança (*Pricing Options*)

| Modelo | Características principais | Cenário de uso ideal |
| :--- | :--- | :--- |
| **On-Demand** | Sem compromisso inicial, cobrança por hora/segundo, controle total do ciclo de vida | Cargas flexíveis ou picos temporários (ex.: escalar acima de *Reserved Instances* no fim do mês) |
| **Reserved Instances** | Exigem compromisso (parcial, total ou sem pagamento antecipado) e reduzem custo total | Demanda estável e previsível de longo prazo |
| **Spot Instances** | Capacidade ociosa com desconto expressivo; encerradas com aviso de **2 minutos** quando o preço de *Spot* supera o lance | Cargas tolerantes a interrupção e assíncronas (ex.: drenar fila de pedidos com retentativa) |

---

## 3. *Instance Stores* vs. *Amazon EBS* e *Snapshots*

| Recurso | Persistência e comportamento | Tipos / Desempenho |
| :--- | :--- | :--- |
| ***Instance Store*** | Bloco incluído no custo da instância; dados **são perdidos ao parar ou encerrar** a instância (sobrevivem apenas a *reboot* do *OS*) | Varia por *instance type*; usado para dados temporários ou arquiteturas redundantes como *HDFS* |
| ***Amazon EBS*** | Volume de bloco durável e persistente fora do ciclo de vida de parada da instância; replicado na *AZ*; suporta criptografia transparente via *AWS KMS* | **Magnetic** (até 1 TB, ~100 *IOPS* médios, dados frios/raros), **General-purpose SSD** (até 16 TB, 3 *IOPS/GB* até 10.000 *IOPS*, *burst* de 3.000 *IOPS* em volumes menores) e **Provisioned IOPS SSD** (até 16 TB, até 20.000 *IOPS* consistentes para cargas *I/O-intensive*) |

- ***Snapshots* e *EBS-Optimized*:** *snapshots* são *backups* incrementais de ponto no tempo armazenados no *Amazon S3* (copiáveis entre regiões). Ao solicitar um *snapshot* ou restaurar um volume a partir dele, o volume/dados fica disponível imediatamente para uso enquanto os blocos são transferidos/carregados em segundo plano. Instâncias *EBS-optimized* garantem largura de banda dedicada para *E/S* do *EBS*.

> [!important] Atenção para a prova
> Dados em ***instance store*** são perdidos quando a instância é **parada** (*stopped*) ou encerrada (*terminated*), enquanto volumes ***Amazon EBS*** persistem ao parar a instância. Além disso, *Security Groups* são **stateful** e aplicam a **união** das regras quando a instância pertence a mais de um grupo.

> [!tip] Regra rápida para questões de cenário
> - Carga constante + pico pontual $\rightarrow$ **Reserved Instances** (base) + **On-Demand** (pico)
> - Processar fila sem penalidade em falha com baixo custo $\rightarrow$ **Spot Instances**
> - Até 20.000 *IOPS* consistentes para banco transacional pesado $\rightarrow$ **Provisioned IOPS SSD** (+ instância *EBS-optimized*)
> - ~1.500 *IOPS* normais com picos curtos de 3.000 *IOPS* em volume de 1 TB $\rightarrow$ **General-purpose SSD**
> - *Firewall* de instância *stateful* com bloqueio por padrão $\rightarrow$ **Security Group**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Sua aplicação *web* precisa de quatro instâncias para suportar o tráfego estável quase o tempo todo. No último dia de cada mês, o tráfego triplica. Qual é uma forma econômica de lidar com esse padrão de tráfego?**
- A. Executar 12 *Reserved Instances* o tempo todo.
- B. Executar quatro *On-Demand Instances* constantemente e, em seguida, adicionar mais oito *On-Demand Instances* no último dia de cada mês.
- C. Executar quatro *Reserved Instances* constantemente e, em seguida, adicionar mais oito *On-Demand Instances* no último dia de cada mês.
- D. Executar quatro *On-Demand Instances* constantemente e, em seguida, adicionar mais oito *Reserved Instances* no último dia de cada mês.

2. **Sua aplicação de processamento de pedidos processa pedidos extraídos de uma fila com duas *Reserved Instances* processando 10 pedidos/minuto. Se um pedido falhar durante o processamento, ele retorna à fila sem penalidade. Devido a uma promoção de fim de semana, as filas acumularam várias centenas de pedidos. Embora o acúmulo não seja catastrófico, você gostaria de esvaziá-lo para que os clientes recebam os e-mails de confirmação mais rápido. Qual é uma forma econômica de esvaziar a fila de pedidos?**
- A. Criar mais filas.
- B. Implantar *Spot Instances* adicionais para ajudar no processamento dos pedidos.
- C. Implantar *Reserved Instances* adicionais para ajudar no processamento dos pedidos.
- D. Implantar *On-Demand Instances* adicionais para ajudar no processamento dos pedidos.

3. **Quais das alternativas a seguir devem ser especificadas ao iniciar uma nova instância *Windows* do *Amazon Elastic Compute Cloud* (*Amazon EC2*)? (Escolha 2 respostas.)**
- A. O *ID* da instância do *Amazon EC2*
- B. Senha para a conta de administrador
- C. Tipo de instância do *Amazon EC2* (*Amazon EC2 instance type*)
- D. *Amazon Machine Image* (*AMI*)

4. **Você adquiriu uma *Reserved Instance* *Linux* `m3.xlarge` em `us-east-1a`. De quais maneiras você pode modificar essa reserva? (Escolha 2 respostas.)**
- A. Alterá-la para duas instâncias `m3.large`.
- B. Alterá-la para uma instância *Windows*.
- C. Movê-la para `us-east-1b`.
- D. Alterá-la para uma `m4.xlarge`.

5. **Sua instância está associada a dois *security groups*. O primeiro permite acesso *Remote Desktop Protocol* (*RDP*) na porta 3389 a partir do bloco *Classless Inter-Domain Routing* (*CIDR*) `72.14.0.0/16`. O segundo permite acesso *HTTP* na porta 80 a partir do bloco *CIDR* `0.0.0.0/0`. Qual tráfego pode alcançar a sua instância?**
- A. Acesso *RDP* e *HTTP* a partir do bloco *CIDR* `0.0.0.0/0`
- B. Nenhum tráfego é permitido.
- C. Tráfego *RDP* e *HTTP* a partir de `72.14.0.0/16`
- D. Tráfego *RDP* na porta 3389 a partir de `72.14.0.0/16` e tráfego *HTTP* na porta 80 a partir de `0.0.0.0/0`

6. **Quais das alternativas a seguir são recursos do *enhanced networking*? (Escolha 3 respostas.)**
- A. Mais *Packets Per Second* (*PPS*)
- B. Menor latência
- C. Múltiplas interfaces de rede
- D. Roteamento *Border Gateway Protocol* (*BGP*)
- E. Menos *jitter*

7. **Você está criando um *cluster* de *High-Performance Computing* (*HPC*) e precisa de latência muito baixa e alta largura de banda entre instâncias. Qual combinação das alternativas a seguir permitirá isso? (Escolha 3 respostas.)**
- A. Usar um tipo de instância com desempenho de rede de 10 *Gbps*.
- B. Colocar as instâncias em um *placement group*.
- C. Usar *Dedicated Instances*.
- D. Habilitar *enhanced networking* nas instâncias.
- E. Usar *Reserved Instances*.

8. **Qual recurso do *Amazon Elastic Compute Cloud* (*Amazon EC2*) garante que suas instâncias não compartilharão um *host* físico com instâncias de nenhum outro cliente da AWS?**
- A. *Amazon Virtual Private Cloud* (*VPC*)
- B. *Placement groups*
- C. *Dedicated Instances*
- D. *Reserved Instances*

9. **Quais das alternativas a seguir são verdadeiras sobre *instance stores*? (Escolha 2 respostas.)**
- A. *Backups* automáticos
- B. Os dados são perdidos quando a instância para (*stops*).
- C. *IOPS* muito alto
- D. A cobrança baseia-se na quantidade total de armazenamento provisionado.

10. **Quais das alternativas a seguir são recursos do *Amazon Elastic Block Store* (*Amazon EBS*)? (Escolha 2 respostas.)**
- A. Os dados armazenados no *Amazon EBS* são replicados automaticamente dentro de uma *Availability Zone*.
- B. Os dados do *Amazon EBS* têm *backup* automático em fita.
- C. Volumes do *Amazon EBS* podem ser criptografados de forma transparente para as cargas de trabalho na instância anexada.
- D. Os dados em um volume do *Amazon EBS* são perdidos quando a instância anexada é parada.

11. **Você precisa tirar um *snapshot* de um volume do *Amazon Elastic Block Store* (*Amazon EBS*). Por quanto tempo o volume ficará indisponível?**
- A. Depende do tamanho provisionado do volume.
- B. O volume ficará disponível imediatamente.
- C. Depende da quantidade de dados armazenados no volume.
- D. Depende de a instância anexada ser uma instância *Amazon EBS-optimized*.

12. **Você está restaurando um volume do *Amazon Elastic Block Store* (*Amazon EBS*) a partir de um *snapshot*. Quanto tempo levará até que os dados estejam disponíveis?**
- A. Depende do tamanho provisionado do volume.
- B. Os dados estarão disponíveis imediatamente.
- C. Depende da quantidade de dados armazenados no volume.
- D. Depende de a instância anexada ser uma instância *Amazon EBS-optimized*.

13. **Você tem uma carga de trabalho que exige 15.000 *IOPS* consistentes para dados que precisam ser duráveis. Qual combinação das etapas a seguir você precisa? (Escolha 2 respostas.)**
- A. Usar uma instância *Amazon Elastic Block Store* (*Amazon EBS*)-*optimized*.
- B. Usar um *instance store*.
- C. Usar um volume *Provisioned IOPS SSD*.
- D. Usar um volume magnético (*magnetic volume*).

14. **Quais das alternativas a seguir podem ser realizadas por meio de *bootstrapping*?**
- A. Instalar as atualizações de segurança mais recentes.
- B. Instalar a versão atual da aplicação.
- C. Configurar serviços do *Operating System* (*OS*).
- D. Todas as alternativas anteriores.

15. **Como você pode se conectar a uma nova instância *Linux* usando *SSH*?**
- A. Descriptografando a senha *root*.
- B. Usando um certificado
- C. Usando a metade privada do par de chaves (*key pair*) da instância
- D. Usando *Multi-Factor Authentication* (*MFA*)

16. ***VM Import/Export* pode importar máquinas virtuais existentes como: (Escolha 2 respostas.)**
- A. Volumes do *Amazon Elastic Block Store* (*Amazon EBS*)
- B. Instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*)
- C. *Amazon Machine Images* (*AMIs*)
- D. *Security groups*

17. **Quais das alternativas a seguir podem ser usadas para endereçar uma instância do *Amazon Elastic Compute Cloud* (*Amazon EC2*) pela *web*? (Escolha 2 respostas.)**
- A. Nome de máquina *Windows*
- B. *Public DNS name*
- C. *ID* da instância do *Amazon EC2*
- D. *Elastic IP address*

18. **Usando a senha de *Administrator* descriptografada corretamente e *RDP*, você não consegue fazer *login* em uma instância *Windows* que acabou de iniciar. Qual das alternativas a seguir é um motivo possível?**
- A. Não há regra de *security group* que permita acesso *RDP* na porta 3389 a partir do seu endereço *IP*.
- B. A instância é uma *Reserved Instance*.
- C. A instância não está usando *enhanced networking*.
- D. A instância não é uma instância *Amazon EBS-optimized*.

19. **Você tem uma carga de trabalho que exige 1 TB de armazenamento em bloco durável a 1.500 *IOPS* durante o uso normal. Toda noite há uma tarefa de *Extract, Transform, Load* (*ETL*) que exige 3.000 *IOPS* por 15 minutos. Qual é o tipo de volume mais apropriado para essa carga de trabalho?**
- A. Usar um volume *Provisioned IOPS SSD* a 3.000 *IOPS*.
- B. Usar um *instance store*.
- C. Usar um volume *general-purpose SSD*.
- D. Usar um volume magnético (*magnetic volume*).

20. **Como você é cobrado por *Elastic IP addresses*?**
- A. Por hora quando estão associados a uma instância
- B. Por hora quando **não** estão associados a uma instância
- C. Com base nos dados que fluem por eles
- D. Com base no tipo de instância ao qual estão anexados

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **C** — Manter 4 *Reserved Instances* para a base contínua e adicionar 8 *On-Demand Instances* no pico mensal otimiza custos e atende à triplicação de capacidade (12 instâncias no total).
> 2. **B** — *Spot Instances* reduzem o custo para processar um pico de fila onde falhas retornam à fila sem perda crítica.
> 3. **C e D** — Ao lançar uma instância *EC2*, é obrigatório informar a **AMI** e o **instance type**.
> 4. **A e C** — Dentro do escopo de modificações de reservas compatíveis (mesma família/regras de modificação aplicáveis), é possível alterar tamanho/dividir em instâncias menores compatíveis e mover entre *AZs* (`us-east-1a` para `us-east-1b`).
> 5. **D** — O efeito é a união das regras: *RDP* (porta 3389) de `72.14.0.0/16` e *HTTP* (porta 80) de `0.0.0.0/0`.
> 6. **A, B e E** — *Enhanced networking* entrega maior *PPS*, menor latência e menor *jitter*.
> 7. **A, B e D** — Para *HPC* com baixa latência e alta taxa de rede, combine *placement group*, *enhanced networking* e tipos de instância com alto desempenho de rede (como 10 *Gbps*).
> 8. **C** — *Dedicated Instances* rodam em *hardware* dedicado sem compartilhar o *host* físico com outros clientes.
> 9. **B e C** — *Instance store* perde os dados quando a instância para e oferece alto *IOPS* local/efêmero.
> 10. **A e C** — Dados em *Amazon EBS* são replicados dentro da *AZ* e podem ser criptografados de forma transparente.
> 11. **B** — O volume continua disponível imediatamente após a solicitação de *snapshot*.
> 12. **B** — Um volume restaurado a partir de *snapshot* fica disponível imediatamente para uso.
> 13. **A e C** — Para 15.000 *IOPS* consistentes e duráveis, utilize *Provisioned IOPS SSD* com instância *EBS-optimized*.
> 14. **D** — *Bootstrapping* permite instalar atualizações de segurança, instalar aplicações e configurar serviços do *OS* na inicialização.
> 15. **C** — A conexão *SSH* a uma nova instância *Linux* usa a metade privada do *key pair*.
> 16. **B e C** — *VM Import/Export* importa máquinas virtuais como instâncias *EC2* ou *AMIs*.
> 17. **B e D** — Instâncias podem ser endereçadas pela *web* por *public DNS name* ou *Elastic IP address*.
> 18. **A** — A ausência de regra de entrada liberando a porta 3389 (*RDP*) no *security group* impede a conexão *RDP*.
> 19. **C** — Um volume *general-purpose SSD* atende à base de 1.500 *IOPS* e permite *burst* de até 3.000 *IOPS* em volumes menores/configurados para *burst*.
> 20. **B** — Cobrança horária aplica-se quando o *Elastic IP address* não está associado a uma instância em execução.

---

## 6. Referências oficiais

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [Amazon EC2 Instance Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html)
- [Amazon EC2 Security Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
- [Amazon EBS Volume Types](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volume-types.html)
- [Amazon EBS Snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)