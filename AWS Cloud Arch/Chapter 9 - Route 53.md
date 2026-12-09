---
tags:
- aws
- saa-c03
- dns
- route-53
- redes
- obsidian
aliases:
- DNS e Amazon Route 53
- Amazon Route 53 e DNS
---
 

# Fundamentos de DNS e Amazon Route 53

> [!abstract] Objetivo do capítulo Consolidar os fundamentos do **DNS (**_**Domain Name System**_**)**, o processo de resolução de nomes, os tipos de registros DNS e os recursos do **Amazon Route 53** (zonas hospedadas, políticas de roteamento e práticas de alta disponibilidade) para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

## 1. Visão geral do DNS e registro de domínios

O **DNS (**_**Domain Name System**_**)** é o sistema utilizado pelos computadores para converter nomes de domínio amigáveis aos seres humanos (por exemplo, `amazon.com`) em endereços IP (como `192.0.2.1`).

- **TLDs (**_**Top-Level Domains**_**) e IANA:** o DNS começa com os TLDs, como `.com` e `.edu`. A **IANA (**_**Internet Assigned Numbers Authority**_**)** controla os TLDs por meio de um banco de dados chamado _Root Zone Database_, que contém praticamente todos os TLDs disponíveis.
    
- **Registradores de domínio (**_**Domain Registrars**_**):** entidades autorizadas a atribuir nomes de domínio diretamente sob um ou mais TLDs.
    
- **ICANN, InterNIC e WhoIS:** os domínios são registrados no **InterNIC**, um serviço da **ICANN**, responsável por garantir a exclusividade dos nomes de domínio na Internet. Cada nome de domínio é registrado em um banco de dados central conhecido como _WhoIS Database_.
    

## 2. Resolução DNS (_DNS Resolution_)

A **resolução DNS** é o processo pelo qual um nome de domínio é convertido em um endereço IP.

### Etapas da resolução (exemplo: `amazon.com`)

1. O navegador solicita ao servidor DNS recursivo (_Resolving DNS Server_) o endereço IP correspondente a `amazon.com`.
    
2. Como o servidor recursivo não conhece o endereço, ele consulta um servidor raiz (_Root Server_).
    
3. Existem 13 conjuntos de servidores raiz distribuídos pelo mundo, gerenciados pela _ICANN_.
    
4. O servidor raiz informa que não conhece diretamente o endereço solicitado, mas retorna o endereço de um servidor TLD responsável pelos domínios `.com`.
    
5. O servidor DNS recursivo consulta o servidor TLD.
    
6. O servidor TLD também não conhece o endereço IP específico, mas retorna o endereço do servidor DNS autoritativo responsável pelo domínio.
    
7. O servidor DNS recursivo consulta o servidor DNS autoritativo.
    
8. O servidor autoritativo possui os registros DNS correspondentes e os envia ao servidor recursivo.
    
9. O servidor recursivo armazena esses registros localmente em _cache_, evitando repetir todas essas etapas em consultas futuras.
    
10. O servidor recursivo retorna as informações ao navegador do usuário, que também pode armazená-las em _cache_.
    

### Fluxo simplificado da resolução DNS

```
Navegador do usuário
  └─ Solicita o IP de amazon.com
       └─ Servidor DNS recursivo
            ├─ Consulta → Servidor raiz (Root Server) ──► Indica o servidor TLD
            ├─ Consulta → Servidor TLD (.com)       ──► Indica o servidor autoritativo
            └─ Consulta → Servidor DNS autoritativo ──► Retorna o registro DNS do domínio
  └─ Endereço IP retornado (armazenado em cache e enviado ao navegador)
```

## 3. Tipos de registros DNS (_DNS Records_)

O DNS possui diferentes tipos de registros, cada um com uma finalidade específica na zona DNS:

|Registro|Finalidade|
|---|---|
|**A**|Associa um nome de domínio a um endereço **IPv4**.|
|**AAAA**|Associa um nome de domínio a um endereço **IPv6**.|
|**CNAME**|Associa um nome de domínio a outro nome de domínio (_alias_).|
|**MX**|Define os servidores responsáveis pelo recebimento de e-mails de um domínio.|
|**NS**|Identifica os servidores DNS autoritativos responsáveis por uma zona ou domínio.|
|**PTR**|Realiza a resolução reversa, associando um endereço IP a um nome de domínio.|
|**SOA**|Armazena informações administrativas e de autoridade de uma zona DNS (presente obrigatoriamente por padrão em toda zona).|
|**SPF**|Associa informações sobre servidores autorizados a enviar e-mails em nome de um domínio, ajudando a combater _spoofing_ e _spam_.|
|**SRV**|Identifica servidores que oferecem serviços específicos, incluindo informações como porta e prioridade.|
|**TXT**|Armazena informações textuais associadas a um domínio (incluindo dados administrativos ou verificações e configurações de serviços).|

## 4. Amazon Route 53 e arquitetura resiliente

O **Amazon Route 53** é um serviço DNS da AWS altamente disponível e escalável. Ele conecta solicitações de usuários à infraestrutura executada na AWS (como instâncias _Amazon EC2_ e _Elastic Load Balancing_) ou a recursos fora da AWS.

### Zonas hospedadas (_Hosted Zones_) e protocolos

- **Hosted Zones (**_**Zonas Hospedadas**_**):** organizam os registros DNS associados a um domínio por meio da API/console do serviço. Podem ser **Public Hosted Zones** (públicas na Internet) ou **Private Hosted Zones** (privadas, associadas a VPCs). Ao configurar o Route 53 para um domínio existente, o primeiro passo é criar a _Hosted Zone_.
    
- **Porta e protocolos de transporte:** o DNS opera principalmente na **porta 53** usando **UDP** para consultas padrão e **TCP** quando o tamanho da resposta ultrapassa **512 bytes** (além de transferências de zona e cenários específicos).
    

### Políticas de roteamento (_Routing Policies_)

|Política|Quando utilizar|
|---|---|
|**Simple Routing** (_Simples_)|Quando existe um único recurso responsável por determinada função do domínio.|
|**Weighted Routing** (_Ponderada_)|Quando é necessário distribuir percentuais de tráfego entre diferentes recursos (ex.: testes A/B ou _canary_).|
|**Latency-Based Routing** (_Baseada em latência_)|Quando o objetivo é direcionar o usuário à região/recurso com menor latência de rede.|
|**Failover Routing** (_Alternância_)|Em estratégias de recuperação de desastres (_DR_), direcionando de um recurso primário para um secundário/contingência em caso de falha.|
|**Geolocation Routing** (_Geolocalização_)|Quando o direcionamento depende da localização geográfica do usuário final (ex.: requisitos legais ou regionais).|

### Práticas recomendadas para alta disponibilidade e resiliência

- Utilizar balanceadores de carga do _Elastic Load Balancing_ distribuídos entre diferentes _Availability Zones_, com _Connection Draining_ habilitado.
    
- Configurar verificações de integridade (_Health Checks_) para direcionar solicitações apenas a instâncias _EC2_ saudáveis.
    
- Combinar roteamento baseado em latência com verificações de integridade do _ELB_ para reduzir a latência e evitar destinos indisponíveis.
    
- Utilizar _Edge Locations_ do _Amazon CloudFront_ para distribuir conteúdo globalmente com menor latência.
    
- Implantar a aplicação em múltiplas regiões AWS para proteção contra indisponibilidades regionais.
    

> [!important] Atenção para a prova O **Amazon Route 53** atua como serviço DNS, permite registro/gerenciamento de domínios, executa _Health Checks_ e roteia tráfego para destinos como _EC2_, _ELB_ e _CloudFront_ — ele **não** substitui um _load balancer_ de camada de aplicação/rede nem atua como serviço de configuração de _stacks_ como o _AWS OpsWorks_. Além disso, uma _Hosted Zone_ para `example.com` comporta registros dentro desse domínio/subdomínios (como `www.example.com`, `www.aws.example.com` e `www.beta.example.com`), não um TLD diferente como `www.example.ca`.

> [!tip] Regra rápida para questões de cenário
> 
> - Requisitos legais/regionais por país ou continente $\rightarrow$ **Geolocation Routing**
>     
> - Menor latência entre múltiplas regiões AWS $\rightarrow$ **Latency-Based Routing**
>     
> - Dividir tráfego em porcentagens (ex.: 10% / 10% / 80%) $\rightarrow$ **Weighted Routing**
>     
> - Primário + contingência em _DR_ $\rightarrow$ **Failover Routing**
>     
> - Converter IP em nome de domínio $\rightarrow$ registro **PTR**; nome para IPv6 $\rightarrow$ registro **AAAA**; nome para outro nome $\rightarrow$ **CNAME**
>     

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções Responda antes de abrir o gabarito.

1. **Qual tipo de registro DNS é normalmente utilizado para direcionar o tráfego a um endereço IPv6?**
    

- A. Registro A.
    
- B. Registro CNAME.
    
- C. Registro AAAA.
    
- D. Registro MX.
    

2. **Onde você deve registrar um nome de domínio?**
    

- A. Na autoridade governamental local.
    
- B. Em um registrador de domínios (_Domain Registrar_).
    
- C. Diretamente no InterNIC.
    
- D. Na _Internet Assigned Numbers Authority_ (IANA).
    

3. **Você possui uma aplicação que, por exigências legais, deve ser hospedada nos Estados Unidos quando acessada por cidadãos norte-americanos. Quando acessada por cidadãos da União Europeia, a aplicação deve ser hospedada na União Europeia. Para usuários de qualquer outra região do mundo, a aplicação deve ser hospedada em Sydney. Qual política de roteamento você deve escolher para atender a esse requisito?**
    

- A. Roteamento baseado em latência (_Latency-Based Routing_).
    
- B. Roteamento simples (_Simple Routing_).
    
- C. Roteamento por geolocalização (_Geolocation Routing_).
    
- D. Roteamento de _failover_ (_Failover Routing_).
    

4. **Qual tipo de registro DNS deve ser utilizado para resolver um endereço IP em um nome de domínio?**
    

- A. Registro A.
    
- B. Registro CNAME.
    
- C. Registro SPF.
    
- D. Registro PTR.
    

5. **Você hospeda uma aplicação web em várias regiões AWS ao redor do mundo e precisa configurar o DNS para que seus usuários obtenham o melhor desempenho de rede possível. Qual política de roteamento deve ser aplicada?**
    

- A. Roteamento por geolocalização (_Geolocation Routing_).
    
- B. Roteamento baseado em latência (_Latency-Based Routing_).
    
- C. Roteamento simples (_Simple Routing_).
    
- D. Roteamento ponderado (_Weighted Routing_).
    

6. **Qual registro DNS deve ser utilizado para configurar o encaminhamento de e-mails ao servidor de e-mail desejado?**
    

- A. Registros SPF.
    
- B. Registros A.
    
- C. Registros MX.
    
- D. Registro SOA.
    

7. **Quais registros DNS são comumente utilizados para ajudar a impedir falsificação de e-mails (**_**Email Spoofing**_**) e** _**spam**_**?**
    

- A. Registros MX.
    
- B. Registros SPF.
    
- C. Registros A.
    
- D. Registros CNAME.
    

8. **Você está disponibilizando versões A e B de uma aplicação web para realizar um teste A/B e descobrir qual versão gera mais vendas. Você precisa direcionar 10% do tráfego para a versão A, 10% para a versão B e o restante para a versão atual de produção. Qual política de roteamento deve escolher?**
    

- A. Roteamento simples (_Simple Routing_).
    
- B. Roteamento ponderado (_Weighted Routing_).
    
- C. Roteamento por geolocalização (_Geolocation Routing_).
    
- D. Roteamento de _failover_ (_Failover Routing_).
    

9. **Qual registro DNS deve existir obrigatoriamente, por padrão, em todas as zonas?**
    

- A. SPF.
    
- B. TXT.
    
- C. MX.
    
- D. SOA.
    

10. **Sua empresa possui o ambiente principal de produção na Europa Ocidental e um ambiente de recuperação de desastres (**_**DR**_**) na região Ásia-Pacífico. Você precisa configurar o DNS para que, caso o ambiente principal fique indisponível, o tráfego seja direcionado ao ambiente secundário. Qual política de roteamento do DNS é mais adequada?**
    

- A. Roteamento ponderado (_Weighted Routing_).
    
- B. Roteamento por geolocalização (_Geolocation Routing_).
    
- C. Roteamento simples (_Simple Routing_).
    
- D. Roteamento de _failover_ (_Failover Routing_).
    

11. **Qual tipo de registro DNS deve ser utilizado para resolver um nome de domínio em outro nome de domínio?**
    

- A. Registro A.
    
- B. Registro CNAME.
    
- C. Registro SPF.
    
- D. Registro PTR.
    

12. **Qual das funcionalidades a seguir NÃO é executada pelo Amazon Route 53?**
    

- A. Registro de domínios.
    
- B. Serviço DNS.
    
- C. Balanceamento de carga.
    
- D. Verificações de integridade (_Health Checks_).
    

13. **Qual registro DNS pode ser utilizado para armazenar informações textuais legíveis por seres humanos sobre um servidor, uma rede e outros dados administrativos associados a um** _**host**_**?**
    

- A. Registro TXT.
    
- B. Registro MX.
    
- C. Registro SPF.
    
- D. Registro PTR.
    

14. **Qual dos seguintes conjuntos de registros de recursos (**_**Resource Record Sets**_**) NÃO seria permitido para a zona hospedada `example.com`?**
    

- A. `www.example.com`
    
- B. `www.aws.example.com`
    
- C. `www.example.ca`
    
- D. `www.beta.example.com`
    

15. **Qual número de porta é utilizado para atender às solicitações DNS?**
    

- A. 22.
    
- B. 53.
    
- C. 161.
    
- D. 389.
    

16. **Qual protocolo é utilizado principalmente pelo DNS para atender às solicitações?**
    

- A. _Transmission Control Protocol_ (TCP).
    
- B. _Hypertext Transfer Protocol_ (HTTP).
    
- C. _File Transfer Protocol_ (FTP).
    
- D. _User Datagram Protocol_ (UDP).
    

17. **Qual protocolo é utilizado pelo DNS quando o tamanho dos dados da resposta ultrapassa 512 bytes?**
    

- A. _Transmission Control Protocol_ (TCP).
    
- B. _Hypertext Transfer Protocol_ (HTTP).
    
- C. _File Transfer Protocol_ (FTP).
    
- D. _User Datagram Protocol_ (UDP).
    

18. **Quais são os diferentes tipos de** _**Hosted Zones**_ **que podem ser criados no Amazon Route 53?**
    
19. Zona hospedada pública (_Public Hosted Zone_).
    
20. Zona hospedada global (_Global Hosted Zone_).
    
21. Zona hospedada privada (_Private Hosted Zone_).
    

- A. 1 e 2.
    
- B. 1 e 3.
    
- C. 2 e 3.
    
- D. 1, 2 e 3.
    

19. **Para qual dos seguintes recursos da AWS o Amazon Route 53 NÃO pode direcionar consultas?**
    

- A. Distribuição do _Amazon CloudFront_.
    
- B. Balanceador de carga do _Elastic Load Balancing_.
    
- C. _Amazon EC2_.
    
- D. _AWS OpsWorks_.
    

20. **Ao configurar o Amazon Route 53 como serviço DNS de um domínio existente, qual é a primeira etapa que precisa ser realizada?**
    

- A. Criar zonas hospedadas (_Hosted Zones_).
    
- B. Criar conjuntos de registros de recursos (_Resource Record Sets_).
    
- C. Registrar um domínio no Amazon Route 53.
    
- D. Transferir o registro do domínio do registrador atual para o Amazon Route 53.
    

> [!question]- Gabarito e comentários (clique para expandir)
> 
> 1. **C** — O registro **AAAA** mapeia um nome de domínio para um endereço **IPv6** (enquanto `A` mapeia para IPv4).
>     
> 2. **B** — Domínios são registrados por meio de um _Domain Registrar_ autorizado (que atua em conjunto com a estrutura da ICANN/InterNIC).
>     
> 3. **C** — **Geolocation Routing** direciona o tráfego com base na localização geográfica do usuário, atendendo a requisitos legais/regionais.
>     
> 4. **D** — O registro **PTR** faz a resolução reversa (IP para nome de domínio).
>     
> 5. **B** — **Latency-Based Routing** direciona os usuários para a região/endpoint com menor latência de rede.
>     
> 6. **C** — Registros **MX** (_Mail Exchange_) definem os servidores de recebimento de e-mail do domínio.
>     
> 7. **B** — Registros **SPF** (_Sender Policy Framework_) ajudam a validar remetentes autorizados e reduzir _email spoofing_ e _spam_.
>     
> 8. **B** — **Weighted Routing** permite distribuir o tráfego em porcentagens definidas entre múltiplos destinos.
>     
> 9. **D** — O registro **SOA** (_Start of Authority_) existe obrigatoriamente por padrão em toda zona DNS.
>     
> 10. **D** — **Failover Routing** direciona o tráfego de um recurso primário para um secundário quando há falha.
>     
> 11. **B** — O registro **CNAME** (_Canonical Name_) aponta um nome de domínio para outro nome de domínio.
>     
> 12. **C** — O _Amazon Route 53_ é um serviço DNS com _Health Checks_ e registro de domínios, não um serviço de balanceamento de carga (_ELB_).
>     
> 13. **A** — O registro **TXT** armazena informações textuais associadas ao domínio/host.
>     
> 14. **C** — `www.example.ca` pertence a outro TLD (`.ca`), não à zona `example.com`.
>     
> 15. **B** — A porta padrão do DNS é **53**.
>     
> 16. **D** — Consultas DNS utilizam principalmente **UDP** pela simplicidade e baixa sobrecarga.
>     
> 17. **A** — Respostas DNS maiores que **512 bytes** utilizam **TCP**.
>     
> 18. **B** — O Route 53 suporta _Public Hosted Zones_ e _Private Hosted Zones_ (não existe _Global Hosted Zone_ como tipo de zona).
>     
> 19. **D** — _AWS OpsWorks_ é um serviço de gerenciamento de configuração, não um destino de roteamento DNS como _EC2_, _ELB_ ou _CloudFront_.
>     
> 20. **A** — O primeiro passo é criar a **Hosted Zone** para o domínio no Route 53 e então configurar os registros e _name servers_.
>     

## 6. Referências oficiais

- [Amazon Route 53 Documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html "null")
    
- [Amazon Route 53 Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html "null")
    
- [Amazon Route 53 Hosted Zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html "null")
    
- [Amazon Route 53 Supported DNS Record Types](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html "null")