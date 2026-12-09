---
tags:
- aws
- saa-c03
- vpc
- subnets
- route-tables
- security-groups
- network-acls
- nat-gateway
- vpn
- vpc-peering
- vpc-endpoints
- obsidian
aliases:
- Redes Virtuais na AWS com Amazon VPC
- Amazon VPC, Subnets, Route Tables, Security Groups e NACLs
---

# Redes Virtuais na AWS — Amazon VPC

> [!abstract] Objetivo do capítulo
> Consolidar os fundamentos de rede na nuvem com **Amazon VPC** — componentes principais e opcionais, tipos de *subnets*, *route tables*, *IGW*, *EIP*, *endpoints*, *peering*, *security groups*, *network ACLs*, *NAT* e *VPN* — para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. Visão geral e componentes da *Amazon VPC*

A **Amazon Virtual Private Cloud (VPC)** fornece uma seção logicamente isolada da nuvem AWS onde você define sua própria rede virtual, escolhendo o bloco *CIDR* (intervalo máximo de `/16` e menor tamanho de sub-rede de `/28` no *IPv4* da *VPC*) e a região da AWS.

- **Componentes principais:** *subnets* (públicas, privadas ou *VPN-only*), *route tables*, *DHCP option sets*, *security groups* e *network ACLs*. Ao criar uma *VPC*, uma *main route table* e uma *network ACL* padrão (permitindo entrada e saída) são criadas automaticamente; *subnets* em múltiplas *AZs* permitem alta disponibilidade.
- **Componentes opcionais:** *Internet Gateway* (*IGW*), *Elastic IP addresses* (*EIP*), *VPC endpoints*, *VPC peering connections*, *NAT instances* / *NAT gateways*, *Virtual Private Gateway* (*VPG*), *Customer Gateway* (*CGW*) e conexões *VPN*.
- **Comunicação entre *subnets*:** dentro de uma mesma *VPC*, *subnets* conseguem se comunicar por meio das rotas da *route table* e do roteador da *VPC* (sem exigir rotas manuais adicionais apenas para roteamento local básico entre *subnets* da mesma *VPC*, respeitando *NACLs* e *security groups*).

### Tipos de *subnets* e conectividade

| Tipo de *Subnet* | Rota de saída / Destino | Observação |
| :--- | :--- | :--- |
| **Public Subnet** | Rota direciona tráfego de saída para um **IGW** | Instâncias com *IP* público podem se comunicar com a Internet via *IGW* |
| **Private Subnet** | **Sem** rota para o **IGW** | Sem acesso direto de entrada/saída pela Internet; pode usar *NAT* para saída controlada |
| **VPN-Only Subnet** | **Sem** rota para o **IGW**; direciona tráfego para um **VPG** | Voltada à comunicação via *VPN* com rede externa/*on-premises* |

---

## 2. Roteamento, *IGW*, *EIP*, *Endpoints*, *Peering* e *VPN*

- ***Route Tables*:** contêm regras (*routes*) aplicadas às *subnets* para determinar o destino do tráfego de rede.
- ***IGW* (*Internet Gateway*):** componente horizontalmente escalável, redundante e altamente disponível (apenas **1 IGW** anexado por *VPC* por vez) que conecta a *VPC* à Internet e realiza *NAT* para instâncias com *IP* público.
- ***DHCP Option Sets*:** permite configurar nome de domínio, servidores *DNS* (inclusive externos à AWS), *NTP* e *NetBIOS* para instâncias na *VPC*.
- ***EIP* (*Elastic IP address*):** *IP* público estático alocado à conta na região e associado a instâncias ou *ENIs* sob demanda; ao parar e iniciar uma instância *EBS-backed* com *EIP* associado, a associação do *EIP* permanece (enquanto dados em *instance store* são perdidos e o *host* físico pode mudar).
- ***VPC Endpoints*:** criam conexão privada entre a *VPC* e serviços AWS suportados na mesma região (ex.: *Amazon S3*) sem passar pela Internet, *NAT*, *VPN* ou *Direct Connect*.
- ***VPC Peering*:** conecta duas *VPCs* na mesma região (na mesma conta ou em outra conta *AWS*) via fluxo *request/accept*. **Não** suporta *transitive peering* (para *N* *VPCs* se comunicarem diretamente sem trânsito intermediário, são necessárias $N(N-1)/2$ conexões — por exemplo, **6 conexões** para **4 VPCs**).
- ***VPN* (*VPG*, *CGW* e *IPsec*):** o **VPG** é o concentrador *VPN* no lado AWS; o **CGW** é o dispositivo/aplicação no lado do cliente. A conexão usa túneis *IPsec* e é iniciada a partir do lado do cliente (*CGW*).

---

## 3. Segurança em camadas e *NAT* (*NAT Instance* vs. *NAT Gateway*)

| Recurso | Escopo e natureza | Comportamento principal |
| :--- | :--- | :--- |
| **Security Group** | Nível de **instância** (*EC2*/*ENI*); **stateful** | Nega por padrão; regras de saída permitem automaticamente o tráfego de retorno; o *default security group* permite comunicação entre instâncias nele e todo tráfego de saída (pode ser editado, mas não excluído) |
| **Network ACL (*NACL*)** | Nível de **sub-rede**; **stateless** | Exige regras explícitas de entrada e saída; *NACL* padrão permite tudo; *NACL* customizada inicia negando tudo; útil para bloquear *IPs* ou varreduras de porta na borda da sub-rede |
| ***NAT Instance* / *NAT Gateway*** | Sub-rede **pública** (encaminhando tráfego de *subnet* **privada**) | Permite que instâncias em *subnet* privada iniciem saída para a Internet (ex.: baixar atualizações) bloqueando conexões iniciadas da Internet; em *NAT instance*, é preciso desabilitar *source/destination check* |

> [!important] Atenção para a prova
> **Security Groups** são **stateful**, enquanto **Network ACLs** são **stateless** (exigem regras de entrada e saída separadas). Além disso, **VPC peering** não é transitivo (4 *VPCs* em malha completa exigem **6** conexões de *peering*) e **NAT instances** exigem desativação de *source/destination checks*.

> [!tip] Regra rápida para questões de cenário
> - Bloquear *IP* malicioso ou varredura de portas no nível da sub-rede (*stateless*) $\rightarrow$ **Network ACL**
> - Instância em *subnet* privada acessar a Internet sem receber conexões externas $\rightarrow$ **NAT Gateway** ou **NAT Instance** (com *source/destination check* desabilitado)
> - Acessar *Amazon S3* privadamente a partir da *VPC* sem *IGW* ou *NAT* $\rightarrow$ **VPC Endpoint**
> - Criar instância com múltiplas interfaces de rede (*dual-homed*) $\rightarrow$ **ENI** (*Elastic Network Interface*)
> - Lado da AWS em conexão *VPN* *IPsec* $\rightarrow$ **VPG** (*Virtual Private Gateway*)

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Qual é o menor tamanho de *subnet* que você pode ter em uma *Amazon VPC*?**
- A. `/24`
- B. `/26`
- C. `/28`
- D. `/30`

2. **Você é um arquiteto de soluções trabalhando para uma grande empresa de viagens que está migrando seu parque de servidores existente para a AWS. Você recomendou que eles usem uma *Amazon VPC* customizada, e eles concordaram em prosseguir. Eles precisarão de uma *subnet* pública para seus servidores *web* e de uma *subnet* privada na qual colocar seus bancos de dados. Eles também exigem que os servidores *web* e os servidores de banco de dados sejam altamente disponíveis e que haja no mínimo dois servidores *web* e dois servidores de banco de dados em cada camada. Quantas *subnets* você deve ter para manter a alta disponibilidade?**
- A. 2
- B. 3
- C. 4
- D. 1

3. **Qual das alternativas a seguir é um controle de segurança opcional que pode ser aplicado na camada de *subnet* de uma *VPC*?**
- A. *Network ACL*
- B. *Security Group*
- C. *Firewall*
- D. *Web application firewall*

4. **Qual é o maior tamanho de intervalo de endereços *IP* que você pode ter em uma *Amazon VPC*?**
- A. `/16`
- B. `/24`
- C. `/28`
- D. `/30`

5. **Você cria uma nova *subnet* e, em seguida, adiciona uma rota à sua *route table* que direciona o tráfego de saída dessa *subnet* para a Internet usando um *IGW*. Que tipo de *subnet* você criou?**
- A. Uma *subnet* interna (*internal subnet*)
- B. Uma *subnet* privada (*private subnet*)
- C. Uma *subnet* externa (*external subnet*)
- D. Uma *subnet* pública (*public subnet*)

6. **O que acontece quando você cria uma nova *Amazon VPC*?**
- A. Uma *main route table* é criada por padrão.
- B. Três *subnets* são criadas por padrão — uma para cada *Availability Zone*.
- C. Três *subnets* são criadas por padrão em uma *Availability Zone*.
- D. Um *IGW* é criado por padrão.

7. **Você cria uma nova *VPC* em `us-east-1` e provisiona três *subnets* dentro dessa *Amazon VPC*. Qual das afirmações a seguir é verdadeira?**
- A. Por padrão, essas *subnets* não conseguirão se comunicar entre si; você precisará criar rotas.
- B. Todas as *subnets* são públicas por padrão.
- C. Todas as *subnets* conseguirão se comunicar entre si por padrão.
- D. Cada *subnet* terá blocos *CIDR* idênticos.

8. **Quantos *IGWs* você pode anexar a uma *Amazon VPC* em um determinado momento?**
- A. 1
- B. 2
- C. 3
- D. 4

9. **Qual aspecto de uma *Amazon VPC* é *stateful*?**
- A. *Network ACLs*
- B. *Security groups*
- C. *Amazon DynamoDB*
- D. *Amazon S3*

10. **Você criou uma *Amazon VPC* customizada com *subnets* privadas e públicas. Você criou uma *NAT instance* e implantou essa instância em uma *subnet* pública. Você anexou um endereço *EIP* e adicionou seu *NAT* à *route table*. Infelizmente, instâncias na sua *subnet* privada ainda não conseguem acessar a Internet. Qual pode ser a causa disso?**
- A. Seu *NAT* está em uma *subnet* pública, mas precisa estar em uma *subnet* privada.
- B. Seu *NAT* deve ficar atrás de um *Elastic Load Balancer*.
- C. Você deve desabilitar *source/destination checks* no *NAT*.
- D. Seu *NAT* foi implantado em uma instância *Windows*, mas suas outras instâncias são *Linux*. Você deve reimplantar o *NAT* em uma instância *Linux*.

11. **Quais das alternativas a seguir ocorrerão quando uma instância *Amazon EC2* baseada em *Amazon Elastic Block Store* (*Amazon EBS*) dentro de uma *Amazon VPC* com um *EIP* associado for parada (*stopped*) e iniciada (*started*)? (Escolha 2 respostas.)**
- A. O *EIP* será desassociado da instância.
- B. Todos os dados em dispositivos *instance-store* serão perdidos.
- C. Todos os dados em dispositivos *Amazon EBS* serão perdidos.
- D. A *ENI* é desanexada.
- E. O *host* subjacente para a instância é alterado.

12. **Quantas conexões de *VPC Peering* são necessárias para que quatro *VPCs* localizadas dentro da mesma região da AWS possam enviar tráfego umas às outras?**
- A. 3
- B. 4
- C. 5
- D. 6

13. **Qual dos recursos da AWS a seguir você usaria para que uma instância *EC2-VPC* resolvesse nomes *DNS* fora da AWS?**
- A. Uma conexão de *VPC peering*
- B. Um *DHCP option set*
- C. Uma regra de roteamento (*routing rule*)
- D. Um *IGW*

14. **Qual das alternativas a seguir é o lado *Amazon* de uma conexão *Amazon VPN*?**
- A. Um *EIP*
- B. Um *CGW*
- C. Um *IGW*
- D. Um *VPG*

15. **Qual é o limite padrão para o número de *Amazon VPCs* que um cliente pode ter em uma região?**
- A. 5
- B. 6
- C. 7
- D. Não há número máximo padrão de *VPCs* dentro de uma região.

16. **Você é responsável pelos recursos da AWS da sua empresa e nota uma quantidade significativa de tráfego proveniente de um endereço *IP* em um país estrangeiro no qual sua empresa não tem clientes. Uma investigação mais aprofundada do tráfego indica que a origem está fazendo varredura de portas abertas nas suas instâncias *EC2-VPC*. Qual dos recursos a seguir pode negar que o tráfego alcance as instâncias?**
- A. *Security group*
- B. *Network ACL*
- C. *NAT instance*
- D. Um *Amazon VPC endpoint*

17. **Qual das alternativas a seguir é o protocolo de segurança suportado pela *Amazon VPC*?**
- A. *SSH*
- B. *Advanced Encryption Standard* (*AES*)
- C. *Point-to-Point Tunneling Protocol* (*PPTP*)
- D. *IPsec*

18. **Qual dos recursos da *Amazon VPC* a seguir você usaria para que instâncias *EC2-VPC* enviassem tráfego diretamente para o *Amazon S3*?**
- A. *Amazon S3 gateway*
- B. *IGW*
- C. *CGW*
- D. *VPC endpoint*

19. **Quais propriedades de uma *Amazon VPC* devem ser especificadas no momento da criação? (Escolha 2 respostas.)**
- A. O bloco *CIDR* representando o intervalo de endereços *IP*
- B. Uma ou mais *subnets* para a *Amazon VPC*
- C. A região para a *Amazon VPC*
- D. Relacionamentos de *Amazon VPC Peering*

20. **Qual recurso da *Amazon VPC* permite criar uma instância *dual-homed*?**
- A. Endereço *EIP*
- B. *ENI*
- C. *Security groups*
- D. *CGW*

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **C** — O menor tamanho de bloco *CIDR* de *subnet* *IPv4* suportado em uma *VPC* é `/28` (16 endereços *IP*, sendo 5 reservados pela AWS).
> 2. **C** — Para alta disponibilidade em pelo menos duas *AZs* com camada *web* (pública) e camada de banco de dados (privada), utilizam-se **4 subnets** (2 públicas em *AZs* distintas e 2 privadas em *AZs* distintas).
> 3. **A** — **Network ACL** atua no nível da *subnet*.
> 4. **A** — O tamanho máximo de bloco *CIDR* *IPv4* em uma *Amazon VPC* é `/16`.
> 5. **D** — Uma *subnet* cuja *route table* direciona o tráfego de saída para um **IGW** é uma *public subnet*.
> 6. **A** — Ao criar uma *VPC*, uma **main route table** é criada por padrão (assim como *security group* e *network ACL* padrão, sem criar *subnets* ou *IGW* automaticamente).
> 7. **C** — Por padrão, *subnets* na mesma *VPC* podem se comunicar entre si por meio do roteamento da *VPC* (salvo restrições em *NACLs* ou *security groups*).
> 8. **A** — Apenas **1 IGW** pode ser anexado a uma *Amazon VPC* por vez.
> 9. **B** — **Security groups** são *stateful* (enquanto *Network ACLs* são *stateless*).
> 10. **C** — Em uma *NAT instance*, é necessário desabilitar **source/destination checks** para que ela encaminhe tráfego cuja origem/destino não seja a própria instância.
> 11. **B e E** — Ao parar e iniciar uma instância *EBS-backed*, os dados em *instance-store* são perdidos e o *host* subjacente pode mudar (enquanto a associação do *EIP* se mantém).
> 12. **D** — Sem roteamento transitivo via *peering*, 4 *VPCs* em malha completa exigem $\frac{4 \times 3}{2} = 6$ conexões de *peering*.
> 13. **B** — Um **DHCP option set** permite configurar servidores *DNS* personalizados para resolução de nomes fora da AWS.
> 14. **D** — O **VPG** (*Virtual Private Gateway*) é o concentrador *VPN* do lado da AWS (enquanto o *CGW* fica do lado do cliente).
> 15. **A** — O limite padrão de *VPCs* por região no escopo deste material é **5** (sujeito a ajustes/cotas na conta).
> 16. **B** — Uma **Network ACL** atua na camada de *subnet* (*stateless*) e pode bloquear tráfego de *IPs* ou portas indesejadas antes de chegar às instâncias.
> 17. **D** — Conexões *VPN* da *VPC* utilizam túneis **IPsec**.
> 18. **D** — Um **VPC endpoint** permite acesso privado a serviços suportados na mesma região (como o *Amazon S3*) sem passar pela Internet ou *NAT*.
> 19. **A e C** — Na criação da *VPC*, definem-se a **região** e o **bloco CIDR**.
> 20. **B** — Uma **ENI** (*Elastic Network Interface*) permite anexar múltiplas interfaces de rede a uma instância (*dual-homed*).

---

## 6. Referências oficiais

- [Amazon VPC Documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [VPC Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [VPC Route Tables](https://docs.aws.amazon.com/vpc/latest/userguide/WorkWithRouteTables.html)
- [Security Groups vs. Network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Amazon VPC Peering](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-peering.html)