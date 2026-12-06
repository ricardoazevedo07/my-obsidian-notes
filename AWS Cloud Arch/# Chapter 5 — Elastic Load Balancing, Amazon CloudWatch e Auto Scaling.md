---
tags:
  - aws
  - saa-c03
  - elb
  - cloudwatch
  - auto-scaling
  - arquitetura
aliases:
  - Chapter 5 - ELB, CloudWatch e Auto Scaling
---



> [!abstract] Objetivo do capítulo
> Compreender como a AWS distribui tráfego entre destinos, monitora aplicações e infraestrutura e ajusta automaticamente a capacidade computacional para acompanhar a demanda.

## 1. Visão geral

Esses três serviços trabalham muito bem em conjunto:

| Serviço | Responsabilidade principal | Pergunta que responde |
| :--- | :--- | :--- |
| **Elastic Load Balancing (ELB)** | Distribuir requisições/conexões entre destinos | Para onde o tráfego deve ser enviado? |
| **Amazon CloudWatch** | Coletar e consultar métricas, logs e alarmes | O que está acontecendo com a aplicação? |
| **Amazon EC2 Auto Scaling** | Ajustar automaticamente a quantidade de instâncias EC2 | De quanta capacidade precisamos agora? |

### Como eles trabalham juntos

1. O **CloudWatch** acompanha métricas, como utilização de CPU e quantidade de requisições.
2. Uma **política de escalabilidade** usa essas métricas para decidir se a capacidade deve aumentar ou diminuir.
3. O **EC2 Auto Scaling** adiciona ou remove instâncias do grupo.
4. O **Elastic Load Balancing** distribui o tráfego entre os destinos saudáveis disponíveis.

> [!tip] Atenção para a prova
> ELB, CloudWatch e Auto Scaling são serviços distintos, mas frequentemente aparecem em conjunto em arquiteturas altamente disponíveis e elásticas.

---

## 2. Elastic Load Balancing (ELB)

O **Elastic Load Balancing** distribui automaticamente o tráfego de entrada entre múltiplos destinos, como instâncias EC2, contêineres e endereços IP, conforme o tipo de load balancer e sua configuração.

Principais benefícios:

- Distribuição de tráfego entre múltiplos destinos.
- Verificação da saúde dos destinos (*health checks*).
- Maior disponibilidade, especialmente quando os destinos estão distribuídos em diferentes **Availability Zones (AZs)**.
- Integração com Auto Scaling: instâncias adicionadas ao grupo podem ser registradas no load balancer; instâncias removidas deixam de receber tráfego.
- Possibilidade de expor aplicações à internet ou manter o balanceamento restrito à rede interna.

### 2.1 Tipos de Load Balancer

A AWS oferece quatro tipos principais:

| Tipo | Camada | Características e usos comuns |
| :--- | :--- | :--- |
| **Application Load Balancer (ALB)** | Camada 7 — aplicação | Ideal para HTTP/HTTPS. Permite roteamento baseado em conteúdo, como host, caminho da URL, cabeçalhos e parâmetros. Muito usado em aplicações web e microsserviços. |
| **Network Load Balancer (NLB)** | Camada 4 — transporte | Ideal para TCP, TLS, UDP e outros protocolos compatíveis. Projetado para alto desempenho, baixa latência e tratamento de grandes volumes de conexões. |
| **Gateway Load Balancer (GWLB)** | Camadas 3/4, com encapsulamento GENEVE | Usado para distribuir tráfego a appliances virtuais de rede, como firewalls e sistemas de inspeção. |
| **Classic Load Balancer (CLB)** | Camadas 4/7 | Modelo antigo, mantido para compatibilidade com arquiteturas legadas. Para novos projetos, normalmente são preferidos ALB ou NLB. |

**Regra rápida para memorizar:**

- HTTP/HTTPS com roteamento inteligente $\rightarrow$ **ALB**.
- TCP/UDP/TLS com foco em desempenho e conexões $\rightarrow$ **NLB**.
- Encaminhar tráfego para appliances de rede $\rightarrow$ **GWLB**.
- Arquiteturas antigas $\rightarrow$ **CLB**.

### 2.2 Internet-facing e internal

Um load balancer pode ser:

- **Internet-facing:** possui acessibilidade pela internet e recebe tráfego externo. É comum em aplicações web públicas.
- **Internal:** possui endereçamento privado e é acessível a partir de redes que tenham conectividade com a VPC, como aplicações internas ou serviços de backend.

Um load balancer internal não é simplesmente um balanceador "sem segurança": sua acessibilidade depende da arquitetura de rede, das rotas e dos controles de segurança.

### 2.3 Availability Zones e alta disponibilidade

Um load balancer pode distribuir tráfego entre destinos registrados em diferentes AZs, desde que esteja configurado para utilizar essas zonas.

Isso ajuda a reduzir a dependência de uma única zona. Em uma arquitetura resiliente, é comum manter destinos em pelo menos duas AZs.

**Cross-zone load balancing:** permite que o balanceador distribua tráfego entre destinos registrados em diferentes AZs. O comportamento padrão e as opções de configuração variam conforme o tipo de load balancer.

### 2.4 Target Groups e destinos

Nos load balancers modernos, especialmente ALB e NLB, os destinos são organizados em **Target Groups**.

Um Target Group define, entre outros aspectos:

- Quais destinos receberão tráfego.
- A porta e o protocolo usados na comunicação com os destinos.
- A configuração dos health checks.
- O comportamento de encaminhamento associado ao grupo.

Os destinos podem incluir instâncias EC2, endereços IP ou outros tipos suportados pelo balanceador.

### 2.5 Health Checks

O ELB verifica periodicamente se os destinos estão saudáveis (*healthy*).

A configuração pode incluir:

- Protocolo e porta usados na verificação.
- Caminho de verificação, em cenários HTTP/HTTPS.
- Intervalo entre verificações.
- Tempo limite de resposta.
- Limite de verificações bem-sucedidas e malsucedidas para alterar o estado do destino.

Se um destino for considerado não saudável, o balanceador deixa de encaminhar tráfego para ele enquanto permanecer nessa condição. Quando ele volta a passar nos health checks, pode voltar a receber tráfego.

> [!example] Exemplo
> Uma aplicação responde normalmente em `/health`. O Target Group consulta esse endpoint periodicamente. Se a instância deixar de responder conforme os critérios configurados, ela é marcada como não saudável.

### 2.6 Sticky Sessions (afinidade de sessão)

As **Sticky Sessions** permitem que requisições de um mesmo usuário sejam direcionadas ao mesmo destino durante determinado período, conforme a configuração de afinidade.

Isso pode ser útil quando a aplicação mantém estado de sessão localmente na instância.

Entretanto, sticky sessions não substituem uma arquitetura *stateless*. Em aplicações distribuídas, costuma ser mais resiliente manter o estado em um armazenamento compartilhado, como ElastiCache ou DynamoDB, evitando dependência de uma instância específica.

> [!important] Ponto de prova
> Sticky sessions são um recurso de afinidade; não significam que o load balancer garante persistência dos dados da sessão.

---

## 3. Amazon CloudWatch

O **Amazon CloudWatch** é o serviço de observabilidade e monitoramento da AWS. Ele coleta e disponibiliza dados operacionais de recursos e aplicações, permitindo acompanhar o funcionamento do ambiente, identificar problemas e configurar alarmes.

Entre seus principais recursos estão:

- **Metrics (métricas):** valores numéricos medidos ao longo do tempo, como `CPUUtilization`, quantidade de requisições e latência.
- **Logs:** registros de eventos gerados por aplicações, sistemas operacionais e serviços.
- **Alarms (alarmes):** monitoram métricas e executam ações ou notificações quando condições configuradas são atendidas.
- **Dashboards:** painéis para visualizar métricas e alarmes.
- **CloudWatch Logs Insights:** permite consultar e analisar dados armazenados no CloudWatch Logs.
- **CloudWatch Agent:** coleta métricas e logs adicionais de instâncias EC2 e servidores locais.

> [!info] Importante
> Traces distribuídos são normalmente tratados pelo **AWS X-Ray** e por recursos de observabilidade relacionados. O CloudWatch pode integrar e apresentar dados de rastreamento, mas não se deve resumir o serviço como se todo trace fosse simplesmente um log ou uma métrica.

### 3.1 Métricas (Metrics)

Uma métrica representa uma série temporal de dados. Cada métrica pertence a um namespace e pode possuir dimensões que identificam o recurso ou contexto monitorado.

Exemplos:

- **EC2:** `CPUUtilization`, `NetworkIn` e `NetworkOut`.
- **EBS:** operações e latência de volumes, conforme as métricas disponíveis.
- **Application Load Balancer:** quantidade de requisições, latência e códigos de resposta.
- **DynamoDB:** consumo de capacidade e throttling, conforme a configuração e as métricas do serviço.
- **Lambda:** invocações, duração e erros.

#### Métricas padrão e métricas customizadas

- **Métricas padrão:** publicadas automaticamente por serviços AWS.
- **Métricas customizadas:** publicadas pelo usuário ou pela aplicação para monitorar indicadores específicos.

No caso do EC2, a monitoração básica não disponibiliza automaticamente todas as métricas internas do sistema operacional. Por exemplo, a utilização de memória RAM e o espaço em disco normalmente exigem a instalação e configuração do **CloudWatch Agent**.

### 3.2 Logs

O **CloudWatch Logs** centraliza logs de aplicações, sistemas e serviços compatíveis.

Conceitos importantes:

- **Log group:** conjunto lógico de streams de logs, geralmente organizado por aplicação ou serviço.
- **Log stream:** sequência de eventos de log provenientes de uma mesma origem.
- **Retention policy:** define por quanto tempo os eventos serão mantidos.
- **Metric filters:** permitem transformar padrões encontrados nos logs em métricas do CloudWatch.

Os logs podem ser exportados ou encaminhados para outros serviços, como o Amazon S3, conforme a necessidade de retenção, análise e arquivamento.

> [!warning] Cuidado com custos
> Armazenar logs, ingerir grandes volumes de eventos e executar consultas pode gerar cobranças. Configurar retenção adequada ajuda a controlar custos.

### 3.3 CloudWatch Alarms

Um alarme monitora uma métrica e compara seus valores com uma condição definida.

É possível configurar:

- Métrica monitorada.
- Estatística utilizada, como média, soma, mínimo ou máximo.
- Período de avaliação.
- Limite (*threshold*).
- Número de períodos que devem violar a condição.
- Ação a executar quando o estado do alarme mudar.

Estados comuns:

- `OK`: a métrica está dentro da condição esperada.
- `ALARM`: a condição de alarme foi atingida.
- `INSUFFICIENT_DATA`: ainda não existem dados suficientes para determinar o estado.

As ações podem incluir notificações via **Amazon SNS** e integração com mecanismos de Auto Scaling, entre outras possibilidades.

> [!example] Exemplo
> Criar um alarme quando a utilização média de CPU de uma instância ultrapassar 80% durante três períodos consecutivos de cinco minutos. O alarme pode notificar uma equipe por meio de um tópico SNS. *(O exemplo é ilustrativo: o limite e os períodos adequados dependem da aplicação e do comportamento esperado).*

### 3.4 CloudWatch e custos

O CloudWatch possui uma camada de uso gratuito, mas isso não significa que todos os recursos ou volumes de utilização sejam gratuitos.

Os custos podem variar conforme:

- Quantidade de métricas customizadas.
- Volume de logs ingeridos e armazenados.
- Retenção dos logs.
- Consultas realizadas.
- Alarmes configurados.
- Dashboards e outros recursos utilizados.

Consulte a tabela de preços da AWS para os valores e limites vigentes na região escolhida.

---

## 4. Amazon EC2 Auto Scaling

O **Amazon EC2 Auto Scaling** ajusta automaticamente a quantidade de instâncias EC2 de um **Auto Scaling Group (ASG)** para atender à demanda da aplicação.

O objetivo é manter capacidade suficiente sem precisar provisionar manualmente todas as instâncias.

Benefícios:

- Ajustar a capacidade de acordo com a demanda.
- Substituir instâncias consideradas não saudáveis.
- Melhorar a disponibilidade.
- Reduzir desperdício de recursos em períodos de baixa demanda.
- Integrar-se ao Elastic Load Balancing e ao CloudWatch.

### 4.1 Auto Scaling Group (ASG)

O ASG é o conjunto lógico de instâncias EC2 gerenciado pelo Auto Scaling.

Entre suas configurações estão:

- **Minimum capacity:** quantidade mínima de instâncias que o grupo deve manter.
- **Desired capacity:** quantidade desejada de instâncias.
- **Maximum capacity:** limite máximo de instâncias permitido.
- **Launch Template:** modelo que define como novas instâncias serão criadas, incluindo AMI, tipo de instância, configuração de rede, armazenamento e outros parâmetros.

**Exemplo:**

| Configuração | Valor |
| :--- | ---: |
| Minimum capacity | 2 |
| Desired capacity | 2 |
| Maximum capacity | 8 |

Nesse cenário, o grupo começa com duas instâncias, pode escalar até oito e não deve reduzir sua capacidade abaixo de duas, respeitando as demais condições e configurações do grupo.

### 4.2 Escalabilidade horizontal e vertical

É importante diferenciar os dois conceitos:

- **Horizontal scaling (*scale out / scale in*):** adiciona ou remove instâncias. É o mecanismo central do EC2 Auto Scaling.
- **Vertical scaling (*scale up / scale down*):** aumenta ou reduz os recursos de uma instância, por exemplo, alterando seu tipo para outro com mais CPU ou memória.

> [!important] Ponto importante para a prova
> O EC2 Auto Scaling gerencia a capacidade horizontal do grupo. Ele não deve ser descrito como um serviço que, por si só, aumenta a memória ou a CPU de uma instância existente. Alterar o tamanho de uma instância é uma operação diferente e pode exigir procedimentos específicos.

### 4.3 Políticas de escalabilidade

O Auto Scaling oferece diferentes formas