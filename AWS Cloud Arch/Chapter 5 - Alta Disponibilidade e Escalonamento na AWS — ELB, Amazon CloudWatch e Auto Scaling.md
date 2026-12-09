---
tags:
- aws
- saa-c03
- elb
- cloudwatch
- auto-scaling
- alta-disponibilidade
- escalonamento
- obsidian
aliases:
- Elastic Load Balancing, Amazon CloudWatch e Auto Scaling
- ELB, CloudWatch e Auto Scaling na AWS
---

# Alta Disponibilidade e Escalonamento na AWS — ELB, Amazon CloudWatch e Auto Scaling

> [!abstract] Objetivo do capítulo
> Consolidar o funcionamento conjunto de **Elastic Load Balancing (ELB)**, **Amazon CloudWatch** e **Auto Scaling** — tipos de *load balancers* e *listeners*, *health checks*, *connection draining*, monitoramento básico vs. detalhado, *launch configurations*, *scaling policies* e planos de escalonamento — para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

---

## 1. *Elastic Load Balancing* (*ELB*)

O **Elastic Load Balancing** distribui o tráfego de entrada entre instâncias *Amazon EC2* em uma ou mais *Availability Zones*, aumentando a tolerância a falhas e a disponibilidade das aplicações.

- **Tipos de *load balancers*:** *Internet-facing* (recebe solicitações da Internet e distribui para instâncias registradas), *Internal* (roteia tráfego para instâncias em *VPCs* com *subnets* privadas) e *HTTPS* (criptografa o tráfego entre cliente e *load balancer* e entre *load balancer* e instâncias *back-end*, podendo usar *SAN* em certificado *SSL/TLS* para múltiplos domínios).
- ***Listeners*:** processos que verificam solicitações de conexão, configurados com protocolo e porta para o *front-end* (cliente para *load balancer*) e para o *back-end* (*load balancer* para instância). Quando um cliente faz uma requisição ao *load balancer* e este encaminha para a instância *back-end*, há **2 conexões** mantidas pelo *load balancer* (cliente $\leftrightarrow$ *ELB* e *ELB* $\leftrightarrow$ instância).
- ***Health Checks* e *Connection Draining*:** *health checks* testam a saúde das instâncias registradas (ex.: *ping*/tentativa de conexão/requisição de página) e fazem o *load balancer* parar de enviar tráfego para instâncias que falham (sem encerrar ou substituir diretamente a instância por conta própria). Com *connection draining*, ao remover/desregistrar ou detectar falha em uma instância, o *ELB* mantém as conexões abertas para concluir requisições em andamento e fecha forçadamente após o *timeout* configurado.

---

## 2. *Amazon CloudWatch*

O **Amazon CloudWatch** monitora recursos da AWS e aplicações em tempo real, permitindo coletar métricas, criar alarmes que enviam notificações ou acionam ações/políticas, e agregar *logs* (como com o *CloudWatch Logs Agent*).

| Tipo de monitoramento | Intervalo de coleta | Custo e configuração | Métricas e recursos |
| :--- | :--- | :--- | :--- |
| **Basic Monitoring** (*Básico*) | A cada **5 minutos** | Gratuito; habilitado por padrão | Conjunto limitado de métricas pré-selecionadas (ex.: métricas visíveis no hipervisor, como utilização de *CPU* em *EC2*) |
| **Detailed Monitoring** (*Detalhado*) | A cada **1 minuto** | Custo adicional; precisa ser habilitado explicitamente | Coleta mais frequente e agregação de dados; suporta métricas customizadas enviadas via *PUT* |

---

## 3. *Auto Scaling* e integração com *ELB* e *CloudWatch*

O **Auto Scaling** ajusta automaticamente a capacidade de instâncias *EC2* (*scale out* para adicionar e *scale in* para remover) conforme critérios definidos, reduzindo custos em períodos de baixa demanda e mantendo desempenho em picos.

- ***Launch Configuration* e *Auto Scaling Group* (*ASG*):** a *launch configuration* é o *template* usado pelo *ASG* para lançar instâncias (inclui nome da configuração, *AMI*, *instance type*, *security group* e *key pair*; referenciá-la fora do *ASG* permite trocar configurações para novas instâncias sem alterar diretamente o *ASG* existente). O *ASG* define *minimum size*, *desired capacity* e *maximum size* (respeitando limites/cotas regionais de instâncias *EC2*, como o limite padrão inicial de 20 instâncias por região caso não tenha sido aumentado).
- **Planos e *Scaling Policies*:** o *Auto Scaling* opera com planos como **Maintain Current Instance Levels**, **Manual Scaling**, **Scheduled Scaling** e **Dynamic Scaling**. Em *dynamic scaling*, alarmes do *CloudWatch* monitoram métricas e disparam *scaling policies* para escalar para fora ou para dentro — inclusive combinando *On-Demand* e *Spot Instances* em um *ASG*.

> [!important] Atenção para a prova
> Quando uma instância *EC2* falha no *health check* do *ELB*, o *load balancer* **para de enviar tráfego** para ela (não a encerra automaticamente). Além disso, *basic monitoring* envia métricas a cada **5 minutos** (gratuito), enquanto *detailed monitoring* envia a cada **1 minuto** (cobrança adicional).

> [!tip] Regra rápida para questões de cenário
> - Coletar *logs* de aplicações em múltiplas instâncias *EC2* $\rightarrow$ **Amazon CloudWatch Logs Agent**
> - Manter conexões ativas concluírem requisições em voo ao remover/falhar instância no *ELB* $\rightarrow$ **Connection Draining**
> - Escalar automaticamente com base em métricas e alarmes $\rightarrow$ **Auto Scaling + Amazon CloudWatch**
> - Distribuir instâncias entre *AZs* para tolerância a falhas (ex.: 9 instâncias em 3 *AZs* = 3 por *AZ*, mantendo ~66,7% da capacidade se 1 *AZ* cair) $\rightarrow$ **Múltiplas Availability Zones**

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Quais das alternativas a seguir são elementos obrigatórios de um *Auto Scaling group*? (Escolha 2 respostas.)**
- A. *Minimum size*
- B. *Health checks*
- C. *Desired capacity*
- D. *Launch configuration*

2. **Você criou um *load balancer* do *Elastic Load Balancing* ouvindo na porta 80 e o registrou com uma única instância do *Amazon Elastic Compute Cloud* (*Amazon EC2*) também ouvindo na porta 80. Um cliente faz uma requisição ao *load balancer* com o protocolo e a porta corretos para o *load balancer*. Nesse cenário, quantas conexões o *load balancer* mantém?**
- A. 1
- B. 2
- C. 3
- D. 4

3. **Por quanto tempo o *Amazon CloudWatch* mantém os dados de métricas?**
- A. 1 dia
- B. 2 dias
- C. 1 semana
- D. 2 semanas

4. **Quais das alternativas a seguir são os elementos mínimos obrigatórios para criar uma *Auto Scaling launch configuration*?**
- A. Nome da *launch configuration*, *Amazon Machine Image* (*AMI*) e tipo de instância (*instance type*)
- B. Nome da *launch configuration*, *AMI*, tipo de instância e *key pair*
- C. Nome da *launch configuration*, *AMI*, tipo de instância, *key pair* e *security group*
- D. Nome da *launch configuration*, *AMI*, tipo de instância, *key pair*, *security group* e *block device mapping*

5. **Você é responsável pela solução de *logging* de aplicações para as aplicações existentes da sua empresa executando em múltiplas instâncias do *Amazon EC2*. Qual das abordagens a seguir é a melhor para agregar os *logs* de aplicação dentro da AWS?**
- A. Métricas customizadas do *Amazon CloudWatch* (*Amazon CloudWatch custom metrics*)
- B. *Amazon CloudWatch Logs Agent*
- C. Um *listener* do *Elastic Load Balancing*
- D. Um *load balancer* interno do *Elastic Load Balancing*

6. **Qual das alternativas a seguir deve ser configurada em um *load balancer* do *Elastic Load Balancing* para aceitar tráfego de entrada?**
- A. Uma porta (*port*)
- B. Uma interface de rede (*network interface*)
- C. Um *listener*
- D. Uma instância (*instance*)

7. **Você cria um *Auto Scaling group* em uma nova região configurado com valor de tamanho mínimo (*minimum size*) de 10, tamanho máximo (*maximum size*) de 100 e capacidade desejada (*desired capacity*) de 50. No entanto, você percebe que 30 das instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*) dentro do *Auto Scaling group* falham ao iniciar. Qual das alternativas a seguir é a causa desse comportamento?**
- A. Você não pode definir um *Auto Scaling group* maior que 20.
- B. O valor máximo do *Auto Scaling group* não pode ser maior que 20.
- C. Você não anexou um *load balancer* do *Elastic Load Balancing* ao *Auto Scaling group*.
- D. Você não aumentou sua capacidade padrão do *Amazon EC2* (20) para a nova região.

8. **Você quer hospedar múltiplos *websites* *Hypertext Transfer Protocol Secure* (*HTTPS*) em uma frota de instâncias do *Amazon EC2* atrás de um *load balancer* do *Elastic Load Balancing* com um único certificado *X.509*. Como você deve configurar o certificado *Secure Sockets Layer* (*SSL*) para que os clientes que se conectam ao *load balancer* não recebam um aviso ao conectar?**
- A. Criar um certificado *SSL* com um valor de *Subject Alternative Name* (*SAN*) para cada nome de *website*.
- B. Criar um certificado *SSL* com o valor de *Server Name Indication* (*SNI*) marcado.
- C. Criar múltiplos certificados *SSL* com um valor *SAN* para cada nome de *website*.
- D. Criar certificados *SSL* para cada *Availability Zone* com um valor *SAN* para cada nome de *website*.

9. **O *front end