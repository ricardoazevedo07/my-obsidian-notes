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


---

## Conceitos importantes para o exame

* **Elastic Load Balancing (ELB):** Serviço altamente disponível que distribui o tráfego de entrada entre instâncias EC2 registradas, oferecendo flexibilidade e controle sobre as requisições recebidas.
* **Tipos de Load Balancers:**
  * **Internet-facing:** Recebe requisições de clientes pela internet e distribui para instâncias EC2 registradas.
  * **Internal:** Encaminha tráfego para instâncias EC2 em VPCs com sub-redes privadas.
  * **HTTPS:** Criptografa dados entre o load balancer e os clientes que iniciam sessões HTTPS, bem como nas conexões entre o load balancer e as instâncias de backend.
* **Listeners:** Processo que verifica solicitações de conexão. É configurado com um protocolo e uma porta para conexões de *front-end* (cliente $\rightarrow$ load balancer) e um protocolo e uma porta para conexões de *back-end* (load balancer $\rightarrow$ instância de backend).
* **Opções de configuração do ELB:** Permite ajustar *idle connection timeout*, *cross-zone load balancing*, *connection draining*, *proxy protocol*, *sticky sessions* e *health checks*.
* **Health checks:** Testam o status das instâncias EC2 atrás do load balancer para identificar a saúde dos destinos.
* **Amazon CloudWatch:** Monitora recursos AWS e aplicações em tempo real. Coleta e acompanha métricas, cria alarmes com notificações e dispara alterações nos recursos monitorados com base em regras. Métricas customizadas podem ser enviadas via requisição `PUT` para apoiar decisões de escalabilidade.
* **Monitoramento básico x detalhado (CloudWatch):**
  * **Básico (*basic*):** Padrão e gratuito; envia pontos de dados a cada **5 minutos** para um número limitado de métricas pré-selecionadas.
  * **Detalhado (*detailed*):** Requer habilitação explícita e gera custo adicional; envia pontos de dados a cada **1 minuto** e permite agregação de dados.
* **Vantagem do Auto Scaling:** Permite iniciar e encerrar servidores conforme cargas de trabalho variáveis, reduzindo custos em cargas que não são constantes (*steady state*).
* **Quando usar o Auto Scaling:** Escala horizontalmente (*scale out* e *scale in*) a capacidade EC2 conforme critérios definidos — aumentando instâncias em picos de demanda para manter a performance e reduzindo em períodos de baixa demanda para economizar.
* **Planos / esquemas do Auto Scaling:** *Maintain Current Instance Levels*, *Manual Scaling*, *Scheduled Scaling* e *Dynamic Scaling*.
* **Launch Configuration e Auto Scaling Group:** A *launch configuration* é o modelo usado para criar novas instâncias, composto por nome da configuração, AMI, tipo de instância EC2, *security group* e *key pair* da instância.
* **Políticas de escalabilidade (*scaling policies*):** Trabalham com alarmes do CloudWatch para definir quando o grupo deve fazer *scale out* ou *scale in*. Cada alarme monitora uma única métrica e envia mensagens ao Auto Scaling quando o limite (*threshold*) da política é violado.
* **Integração ELB + CloudWatch + Auto Scaling:** Atuam juntos para construir aplicações altamente disponíveis e arquiteturas resilientes com escalabilidade dinâmica na AWS.

---

## Perguntas importantes

1. **Quais dos itens a seguir são elementos obrigatórios de um Auto Scaling group? (Escolha 2 respostas)**
   - A. Minimum size
   - B. Health checks
   - C. Desired capacity
   - D. Launch configuration

2. **Você criou um load balancer do Elastic Load Balancing ouvindo na porta 80 e o registrou com uma única instância Amazon EC2 também ouvindo na porta 80. Um cliente faz uma requisição ao load balancer com o protocolo e a porta corretos. Nesse cenário, quantas conexões o balanceador mantém?**
   - A. 1
   - B. 2
   - C. 3
   - D. 4

3. **Por quanto tempo o Amazon CloudWatch mantém dados de métricas?**
   - A. 1 dia
   - B. 2 days
   - C. 1 week
   - D. 2 weeks

4. **Quais são os elementos mínimos obrigatórios para criar uma launch configuration do Auto Scaling?**
   - A. Nome da launch configuration, Amazon Machine Image (AMI) e tipo de instância
   - B. Nome da launch configuration, AMI, tipo de instância e *key pair*
   - C. Nome da launch configuration, AMI, tipo de instância, *key pair* e *security group*
   - D. Nome da launch configuration, AMI, tipo de instância, *key pair*, *security group* e *block device mapping*

5. **Você é responsável pela solução de logs das aplicações existentes da sua empresa rodando em várias instâncias Amazon EC2. Qual é a melhor abordagem para agregar os logs das aplicações na AWS?**
   - A. Métricas customizadas do Amazon CloudWatch
   - B. Amazon CloudWatch Logs Agent
   - C. Um *listener* do Elastic Load Balancing
   - D. Um load balancer interno do Elastic Load Balancing

6. **O que precisa ser configurado em um load balancer do Elastic Load Balancing para aceitar tráfego de entrada?**
   - A. Uma porta
   - B. Uma interface de rede
   - C. Um *listener*
   - D. Uma instância

7. **Você cria um Auto Scaling group em uma nova região configurado com *minimum size* 10, *maximum size* 100 e *desired capacity* 50. No entanto, percebe que 30 instâncias Amazon EC2 do grupo falham ao iniciar. Qual é a causa desse comportamento?**
   - A. Não é possível definir um Auto Scaling group maior que 20.
   - B. O valor máximo do Auto Scaling group não pode ser maior que 20.
   - C. Você não anexou um load balancer do Elastic Load Balancing ao Auto Scaling group.
   - D. Você não aumentou o limite padrão de capacidade do Amazon EC2 (20) para a nova região.

8. **Você quer hospedar vários sites HTTPS em um conjunto de instâncias Amazon EC2 atrás de um load balancer do Elastic Load Balancing com um único certificado X.509. Como configurar o certificado SSL para que os clientes não recebam aviso ao conectar?**
   - A. Criar um certificado SSL com um valor *Subject Alternative Name* (SAN) para cada nome de site.
   - B. Criar um certificado SSL com a opção *Server Name Indication* (SNI) marcada.
   - C. Criar vários certificados SSL com um valor SAN para cada nome de site.
   - D. Criar certificados SSL para cada Availability Zone com um valor SAN para cada nome de site.

9. **O *front end* da sua aplicação web consiste em várias instâncias Amazon EC2 atrás de um load balancer do Elastic Load Balancing, configurado para executar *health checks*. Se uma instância falhar nos *health checks*, qual afirmação será verdadeira?**
   - A. A instância é substituída automaticamente pelo load balancer.
   - B. A instância é encerrada (*terminated*) automaticamente pelo load balancer.
   - C. O load balancer para de enviar tráfego para a instância que falhou no *health check*.
   - D. A instância é colocada em quarentena pelo load balancer para análise de causa raiz.

10. **No pacote de monitoramento básico do Amazon EC2, quais métricas do Amazon CloudWatch estão disponíveis?**
    - A. Métricas visíveis pelo servidor web, como número de requisições de transação com falha
    - B. Métricas visíveis pelo sistema operacional, como utilização de memória
    - C. Métricas visíveis pelo banco de dados, como número de conexões
    - D. Métricas visíveis pelo *hypervisor*, como utilização de CPU

11. **Uma empresa de telefonia celular veicula comerciais de TV com conteúdo dinâmico para um concurso e espera picos de tráfego após cada comercial. O site é interativo e oferece conteúdo personalizado conforme localização, histórico de compras e comercial no ar. Qual arquitetura configura o Auto Scaling para *scale out* nos picos e minimiza custos nos períodos calmos?**
    - A. Definir o tamanho mínimo do Auto Scaling group para suportar alto tráfego sem precisar de *scale out*.
    - B. Criar um Auto Scaling group grande o suficiente para o pico e parar algumas instâncias, configurando o Auto Scaling para usar as instâncias paradas quando o tráfego subir.
    - C. Configurar o Auto Scaling para *scale out* conforme o tráfego aumenta, com a *launch configuration* iniciando novas instâncias a partir de uma AMI pré-configurada.
    - D. Usar Amazon CloudFront e Amazon S3 para cachear conteúdo variável com o Auto Scaling group como origem, mantendo instâncias suficientes para popular CloudFront e ElastiCache e fazendo *scale in* em seguida.

12. **Para uma aplicação na região `ap-northeast-1` com três Availability Zones (`ap-northeast-1a`, `ap-northeast-1b` e `ap-northeast-1c`), qual implantação oferece alta disponibilidade para uma aplicação que normalmente exige nove instâncias EC2, mas pode operar com no mínimo 65% da capacidade enquanto o Auto Scaling inicia instâncias substitutas nas zonas restantes?**
    - A. Implantar em quatro servidores em `ap-northeast-1a` e cinco em `ap-northeast-1b`, mantendo cinco instâncias paradas em `ap-northeast-1a` como reserva.
    - B. Implantar em três servidores em `ap-northeast-1a`, três em `ap-northeast-1b` e três em `ap-northeast-1c`.
    - C. Implantar em seis servidores em `ap-northeast-1b` e três em `ap-northeast-1c`.
    - D. Implantar em nove servidores em `ap-northeast-1b`, mantendo nove instâncias paradas em `ap-northeast-1a` como reserva.

13. **Quais das opções a seguir são características do serviço Auto Scaling na AWS? (Escolha 3 respostas)**
    - A. Envia tráfego para instâncias saudáveis
    - B. Responde a condições variáveis adicionando ou encerrando instâncias Amazon EC2
    - C. Coleta e acompanha métricas e define alarmes
    - D. Entrega notificações *push*
    - E. Inicia instâncias a partir de uma Amazon Machine Image (AMI) especificada
    - F. Garante um número mínimo de instâncias Amazon EC2 em execução

14. **Por que a *launch configuration* é referenciada pelo Auto Scaling group em vez de fazer parte dele?**
    - A. Permite alterar o tipo de instância EC2 e a AMI sem interromper o Auto Scaling group.
    - B. Facilita aplicar uma atualização (*patch*) a um conjunto existente de instâncias gerenciadas por um Auto Scaling group.
    - C. Permite alterar *security groups* associados às instâncias iniciadas sem alterar o Auto Scaling group.
    - D. Todas as anteriores
    - E. Nenhuma das anteriores

15. **Um Auto Scaling group pode usar: (Escolha 2 respostas)**
    - A. *On-Demand Instances*
    - B. Instâncias paradas (*stopped instances*)
    - C. *Spot Instances*
    - D. Instâncias *on-premises*
    - E. Instâncias já em execução caso usem a mesma AMI da *launch configuration* do grupo e não façam parte de outro Auto Scaling group

16. **O Amazon CloudWatch oferece quais tipos de planos de monitoramento? (Escolha 2 respostas)**
    - A. *Basic monitoring*, que é gratuito
    - B. *Basic monitoring*, que tem custo adicional
    - C. *Ad hoc monitoring*, que é gratuito
    - D. *Ad hoc monitoring*, que tem custo adicional
    - E. *Detailed monitoring*, que é gratuito
    - F. *Detailed monitoring*, que tem custo adicional

17. **Os *health checks* do Elastic Load Balancing podem ser: (Escolha 3 respostas)**
    - A. Um *ping*
    - B. Uma verificação de *key pair*
    - C. Uma tentativa de conexão
    - D. Uma requisição de página
    - E. Uma verificação de status de instância Amazon EC2

18. **Quando uma instância Amazon EC2 registrada em um load balancer do Elastic Load Balancing com *connection draining* é desregistrada ou fica não saudável, o que acontece? (Escolha 2 respostas)**
    - A. Fecha imediatamente todas as conexões existentes com essa instância.
    - B. Mantém as conexões abertas com essa instância e tenta concluir as requisições em andamento.
    - C. Redireciona as requisições para uma página de erro definida pelo usuário, como *"Oops this is embarrassing"* ou *"Under Construction"*.
    - D. Fecha à força todas as conexões com essa instância após um período de *timeout*.
    - E. Mantém as conexões abertas enquanto o load balancer estiver em execução.

19. **O Elastic Load Balancing oferece suporte a quais tipos de load balancers? (Escolha 3 respostas)**
    - A. *Cross-region*
    - B. *Internet-facing*
    - C. *Interim*
    - D. *Itinerant*
    - E. *Internal*
    - F. HTTPS usando SSL

20. **O Auto Scaling oferece suporte a quais planos para Auto Scaling groups? (Escolha 3 respostas)**
    - A. *Predictive*
    - B. *Manual*
    - C. *Preemptive*
    - D. *Scheduled*
    - E. *Dynamic*
    - F. *End-user request driven*
    - G. *Optimistic*

> [!question]- Gabarito e explicações (clique para expandir)
> 1. **A e C** — *Minimum size* e *desired capacity* são elementos obrigatórios de um Auto Scaling group.
> 2. **B** — O balanceador mantém **2** conexões: uma entre o cliente e o load balancer e outra entre o load balancer e a instância EC2.
> 3. **D** — Conforme o material base fornecido, o CloudWatch mantém dados de métricas por **2 weeks** (2 semanas).
> 4. **C** — Os elementos mínimos descritos no texto para criar uma *launch configuration* são nome da configuração, AMI, tipo de instância, *key pair* e *security group*.
> 5. **B** — O **Amazon CloudWatch Logs Agent** é usado para agregar/enviar logs de aplicações de instâncias EC2.
> 6. **C** — Um **listener** precisa ser configurado no load balancer para aceitar tráfego de entrada.
> 7. **D** — O limite padrão inicial de capacidade EC2 em uma nova região (20) impede que 50 instâncias subam de uma vez sem solicitar aumento de cota.
> 8. **A** — Um único certificado SSL com **Subject Alternative Name (SAN)** cobre múltiplos nomes de domínio/sites sem aviso no cliente.
> 9. **C** — Quando uma instância falha no *health check*, o load balancer para de enviar tráfego para ela.
> 10. **D** — O monitoramento básico do EC2 expõe métricas visíveis pelo *hypervisor*, como utilização de CPU.
> 11. **C** — Usar *scale out* conforme o tráfego cresce, partindo de uma AMI pré-configurada, atende aos picos e economiza nos períodos calmos.
> 12. **B** — Com 3 instâncias por AZ (3 + 3 + 3 = 9), a perda de uma AZ inteira deixa 6 instâncias ativas (~66,7%), acima do mínimo de 65%, enquanto o Auto Scaling recompõe a capacidade.
> 13. **B, E e F** — O Auto Scaling adiciona/encerra instâncias conforme condições, inicia instâncias a partir de uma AMI e impõe um número mínimo de instâncias em execução.
> 14. **A** — Referenciar a *launch configuration* permite atualizar tipo de instância e AMI sem interromper o Auto Scaling group.
> 15. **A e C** — Um Auto Scaling group pode utilizar *On-Demand Instances* e *Spot Instances*.
> 16. **A e F** — *Basic monitoring* é gratuito e *detailed monitoring* tem custo adicional.
> 17. **A, C e D** — Os *health checks* do ELB podem envolver *ping*, tentativa de conexão e requisição de página.
> 18. **B e D** — Com *connection draining*, o ELB mantém conexões abertas para concluir requisições em andamento e encerra à força as restantes após o *timeout*.
> 19. **B, E e F** — Os tipos listados no texto são *internet-facing*, *internal* e HTTPS (com SSL).
> 20. **B, D e E** — Os planos listados no texto são *Manual*, *Scheduled* e *Dynamic*.