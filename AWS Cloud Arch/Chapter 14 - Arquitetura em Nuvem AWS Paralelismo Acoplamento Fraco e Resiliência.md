---
tags:
- aws
- saa-c03
- arquitetura-em-nuvem
- paralelismo
- acoplamento-fraco
- elasticidade
- alta-disponibilidade
- obsidian
aliases:
- Arquitetura em Nuvem AWS: Paralelismo, Acoplamento Fraco e Resiliência
- Resumo, Exam Essentials e Questões — Arquitetura AWS
---
---
tags:
- aws
- saa-c03
- arquitetura-em-nuvem
- principios-de-design
- alta-disponibilidade
- elasticidade
- seguranca
- paralelismo
- acoplamento-fraco
- obsidian
aliases:
- Princípios de Arquitetura na Nuvem AWS (Completo)
- Design for Failure, Elasticidade, Segurança e Acoplamento Fraco
---

# Princípios de Arquitetura na Nuvem AWS (Tradução Completa)

> [!abstract] Cobertura verificada no texto enviado
> - **Design for failure and nothing will fail:** **Abrangido** no *Summary* e nos *Exam Essentials*.
> - **Implement elasticity:** **Abrangido** no *Summary* e nos *Exam Essentials*.
> - **Leverage different storage options:** **Abrangido** nos *Exam Essentials* e nas seções de serviços.
> - **Build security in every layer:** **Abrangido** no *Summary* (camadas de segurança, criptografia e governança).
> - **Think parallel:** **Abrangido** na seção dedicada e no *Summary*.
> - **Loose coupling sets you free:** **Abrangido** na seção dedicada, no *Summary* e nos *Exam Essentials*.
> - **Don’t fear constraints:** **Abrangido** na seção dedicada e no *Summary*.

---

## 1. Mapa dos Princípios no Texto Enviado

| Princípio original | Tradução | Onde aparece no texto enviado |
| :--- | :--- | :--- |
| **Design for failure and nothing will fail** | Projete para falhas e nada falhará | *Summary* e *Exam Essentials* (*Understand highly available architectures*) |
| **Implement elasticity** | Implemente elasticidade | *Summary* e *Exam Essentials* (*Understand elasticity*, *vertical/horizontal scaling*, *stateless*) |
| **Leverage different storage options** | Aproveite diferentes opções de armazenamento | *Exam Essentials* (*Understand the different storage options in AWS*) e exemplos com *S3*, *EBS*, *EFS* e *Glacier* |
| **Build security in every layer** | Construa segurança em cada camada | *Summary* (governança, políticas programáveis, testes de segurança, criptografia e conformidade) |
| **Think parallel** | Pense em paralelo | Seção *Think Parallel* e *Summary* |
| **Loose coupling sets you free** | O acoplamento fraco liberta você | Seção *Loose Coupling Sets You Free*, *Summary* e *Exam Essentials* |
| **Don’t fear constraints** | Não tema as restrições | Seção *Don’t Fear Constraints* e *Summary* |

---

## 2. Tradução Integral — Seções de Arquitetura

### 2.1. Pense em Paralelo (*Think Parallel*)

A nuvem torna a paralelização simples. Seja solicitando dados da nuvem, armazenando dados na nuvem ou processando dados na nuvem, como *Solutions Architect* você precisa internalizar o conceito de paralelização ao projetar arquiteturas na nuvem. É recomendável não apenas implementar a paralelização sempre que possível, mas também automatizá-la, porque a nuvem permite criar um processo repetível com muita facilidade.

Quando se trata de acessar (recuperar e armazenar) dados, a nuvem é projetada para lidar com operações massivamente paralelas. Para alcançar desempenho e *throughput* máximos, você deve aproveitar a paralelização de requisições. Executar suas requisições em *multi-threading* usando múltiplas *threads* concorrentes armazenará ou buscará os dados mais rápido do que solicitá-los de forma sequencial. Portanto, uma boa prática geral para desenvolver aplicações em nuvem é projetar os processos para aproveitar *multi-threading*.

Quando se trata de processar ou executar requisições na nuvem, torna-se ainda mais importante aproveitar a paralelização. Uma boa prática geral, no caso de uma aplicação *web*, é distribuir as requisições recebidas entre múltiplos servidores *web* assíncronos usando um *load balancer*. No caso de uma aplicação de processamento em lote (*batch*), você pode usar um nó mestre (*master node*) com múltiplos nós *worker* escravos (*slave worker nodes*) que processam tarefas em paralelo (como em *frameworks* de processamento distribuído como o *Hadoop*).

A beleza da nuvem brilha quando você combina elasticidade e paralelização. Sua aplicação em nuvem pode subir um *cluster* de instâncias de computação provisionadas em minutos com apenas algumas chamadas de API, executar um trabalho realizando tarefas em paralelo, armazenar os resultados e então encerrar todas as instâncias.

### 2.2. O Acoplamento Fraco Liberta Você (*Loose Coupling Sets You Free*)

À medida que a complexidade da aplicação aumenta, uma característica desejável de um sistema de TI é que ele possa ser dividido em componentes menores e fracamente acoplados (*loosely coupled*). Isso significa que sistemas de TI devem ser projetados de forma a reduzir interdependências, de modo que uma mudança ou falha em um componente não se propague em cascata para outros componentes.

- **Boa prática:** Projete arquiteturas de sistema com componentes independentes que sejam “caixas-pretas” (*black boxes*). Quanto mais fracamente acoplados estiverem os componentes do sistema, maior será a escala que eles atingem.

Uma forma de reduzir interdependências em um sistema é permitir que os vários componentes interajam entre si apenas por meio de interfaces específicas e agnósticas em relação à tecnologia (como APIs *RESTful*). Dessa maneira, os detalhes técnicos de implementação ficam ocultos, permitindo que as equipes modifiquem a implementação subjacente sem afetar outros componentes. Contanto que essas interfaces mantenham compatibilidade retroativa (*backward compatibility*), os diferentes componentes que formam o sistema global permanecem desacoplados.

O **Amazon API Gateway** oferece uma forma de expor interfaces bem definidas. O Amazon API Gateway é um serviço totalmente gerenciado que facilita para desenvolvedores criar, publicar, manter, monitorar e proteger APIs em qualquer escala. Ele cuida de todas as tarefas envolvidas em aceitar e processar até centenas de milhares de chamadas de API concorrentes, incluindo gerenciamento de tráfego, autorização e controle de acesso, monitoramento e gerenciamento de versões de API.

A integração assíncrona é um padrão comum para implementar acoplamento fraco entre serviços. Esse modelo é adequado para qualquer interação que não precise de resposta imediata e onde uma confirmação de que a requisição foi registrada seja suficiente. Ele envolve um componente que gera eventos e outro que os consome. Os dois componentes não se integram por interação direta ponto a ponto, mas geralmente por meio de uma camada intermediária de armazenamento durável, como uma fila do **Amazon Simple Queue Service (Amazon SQS)** ou uma plataforma de dados em *streaming* como o **Amazon Kinesis**. A Figura 14.6 mostra o fluxo lógico para arquiteturas fortemente e fracamente acopladas (*FIGURE 14.6 Tight and loose coupling*).

Utilizar integração assíncrona desacopla os dois componentes e introduz resiliência adicional. Por exemplo, se um processo que lê mensagens da fila falhar, as mensagens ainda podem ser adicionadas à fila para serem processadas quando o sistema se recuperar. Isso também permite proteger um serviço de *back-end* menos escalável contra picos no *front-end* e encontrar o equilíbrio certo entre custo e atraso de processamento. Por exemplo, você pode decidir que não precisa escalar seu banco de dados para acomodar um pico ocasional de consultas de escrita se eventualmente processar essas consultas de forma assíncrona com algum atraso. Por fim, ao tirar operações lentas dos caminhos interativos de requisição, você também pode melhorar a experiência do usuário final.

#### Exemplo de Arquitetura Fracamente Acoplada (*Sample Loosely Coupled Architecture*)

Uma empresa oferece serviços de transcodificação para produtores amadores formatarem seus curtas-metragens em diversos formatos de vídeo. O serviço oferece aos usuários finais um *site* fácil de usar para enviar vídeos para transcodificação. Os vídeos são armazenados no **Amazon S3**, e uma mensagem (“a mensagem de requisição”) é colocada em uma fila do **Amazon SQS** (“a fila de entrada”) com um ponteiro para o vídeo e para o formato de vídeo de destino na mensagem.

O motor de transcodificação, rodando em um conjunto de instâncias do **Amazon EC2**, lê a mensagem de requisição da fila de entrada, recupera o vídeo do Amazon S3 usando o ponteiro e transcodifica o vídeo para o formato de destino. O vídeo convertido é devolvido ao Amazon S3 e outra mensagem (“a mensagem de resposta”) é colocada em outra fila do Amazon SQS (“a fila de saída”) com um ponteiro para o vídeo convertido. Ao mesmo tempo, metadados sobre o vídeo (como formato, data de criação e duração) podem ser indexados no **Amazon DynamoDB** para facilitar consultas. Durante todo esse fluxo de trabalho, uma instância dedicada do Amazon EC2 pode monitorar constantemente a fila de entrada e, com base no número de mensagens nela, ajustar dinamicamente a quantidade de instâncias Amazon EC2 de transcodificação para atender aos requisitos de tempo de resposta dos clientes.

Aplicações implantadas como um conjunto de serviços menores dependerão da capacidade desses serviços de interagirem entre si. Como cada um desses serviços pode estar rodando em múltiplos recursos de computação, é preciso haver uma forma de endereçar cada serviço. Por exemplo, em uma infraestrutura tradicional, se seu serviço *web* de *front-end* precisasse conectar-se ao serviço *web* de *back-end*, você poderia fixar (*hardcode*) o endereço IP do recurso de computação onde esse serviço rodava. Embora essa abordagem ainda possa funcionar na computação em nuvem, se esses serviços devem ser fracamente acoplados, eles devem poder ser consumidos sem conhecimento prévio dos detalhes da topologia de rede. Além de ocultar a complexidade, isso também permite que detalhes da infraestrutura mudem a qualquer momento.

Para alcançar essa agilidade, você precisará de alguma forma de implementar **descoberta de serviços (*service discovery*)**. A descoberta de serviços gerencia como processos e serviços em um ambiente podem se encontrar e conversar entre si. Ela envolve um diretório de serviços, o registro de serviços nesse diretório e, em seguida, a capacidade de buscar e conectar-se a serviços nesse diretório. O acoplamento fraco é um elemento crucial se você quiser aproveitar a elasticidade da computação em nuvem, onde novos recursos podem ser iniciados ou encerrados a qualquer momento. Ao arquitetar componentes de sistema sem dependências rígidas entre si, as aplicações ficam posicionadas para aproveitar plenamente a escala da nuvem.

### 2.3. Não Tema as Restrições (*Don’t Fear Constraints*)

Quando organizações decidem mover aplicações para a nuvem e tentam mapear suas especificações de sistema existentes para as disponíveis na nuvem, elas percebem que a nuvem pode não ter a especificação exata do recurso que têm *on-premises*. Por exemplo, observações podem incluir: “A nuvem não fornece X quantidade de RAM em um servidor” ou “Meu banco de dados precisa ter mais IOPS do que consigo em uma única instância.”

Você deve entender que a nuvem fornece recursos abstratos que se tornam poderosos quando combinados ao modelo de provisionamento sob demanda. Você não deve temer nem se sentir limitado ao usar recursos de nuvem, porque mesmo que não obtenha uma réplica exata do seu *hardware* *on-premises* no ambiente de nuvem, você tem a capacidade de obter mais desses recursos na nuvem para compensar.

Quando você esbarra em uma restrição, pense no que ela está dizendo sobre um possível problema arquitetônico subjacente. Por exemplo, se a AWS não tiver um tipo de instância do **Amazon RDS** com RAM suficiente, avalie se você não se prendeu inadvertidamente a um paradigma de escalonamento vertical (*scale-up*). Considere mudar a tecnologia subjacente e usar um *cache* distribuído escalável como o **Amazon ElastiCache** ou fazer *sharding* dos seus dados em vários servidores. Se for uma aplicação com leitura intensa, você pode distribuir a carga de leitura entre uma frota de réplicas/escravos sincronizados.

Organizações enfrentam o desafio de desenvolver, gerenciar e operar aplicações em escala com uma grande variedade de componentes tecnológicos subjacentes. Com infraestrutura de TI tradicional, as empresas teriam de construir e operar todos esses componentes. Embora esses componentes não se mapeiem diretamente para um ambiente de nuvem, a AWS oferece um amplo conjunto de serviços complementares que ajudam as organizações a superar essas restrições e a apoiar agilidade e menores custos de TI.

Na AWS, há um conjunto de serviços gerenciados que fornece blocos de construção para desenvolvedores utilizarem em suas aplicações. Esses serviços gerenciados incluem bancos de dados, *machine learning*, *analytics*, filas, busca, e-mail, notificações e mais. Por exemplo, com o **Amazon SQS**, você pode transferir o ônus administrativo de operar e escalar um *cluster* de mensageria altamente disponível pagando um preço baixo apenas pelo que usar. O mesmo se aplica ao **Amazon S3**, onde você pode armazenar quantos dados forem necessários e acessá-los quando precisar sem ter de pensar em capacidade, configurações de disco rígido, replicação e outras considerações baseadas em *hardware*.

Há muitos outros exemplos de serviços gerenciados na AWS, como **Amazon CloudFront** para entrega de conteúdo, **Elastic Load Balancing** para balanceamento de carga, **Amazon DynamoDB** para bancos de dados NoSQL, **Amazon CloudSearch** para cargas de busca, **Amazon Elastic Transcoder** para codificação de vídeo, **Amazon Simple Email Service (Amazon SES)** para envio e recebimento de e-mails e mais. Arquiteturas que não aproveitam a amplitude dos serviços da AWS Cloud (por exemplo, usam apenas o **Amazon EC2**) podem estar autolimitando a capacidade de extrair o máximo da computação em nuvem. Essa omissão frequentemente leva a perder oportunidades-chave de aumentar a produtividade dos desenvolvedores e a eficiência operacional. Quando organizações combinam provisionamento sob demanda, serviços gerenciados e a flexibilidade inerente da nuvem, percebem que restrições aparentes podem de fato ser quebradas de maneiras que melhoram a escalabilidade e o desempenho geral de seus sistemas.

---

## 3. Resumo (*Summary*)

Normalmente, sistemas em produção vêm com requisitos definidos ou implícitos em termos de *uptime*. Um sistema é altamente disponível quando consegue suportar a falha de um componente individual ou de múltiplos componentes. Se você projetar arquiteturas partindo da premissa de que qualquer componente eventualmente falhará, os sistemas não falharão quando um componente individual falhar.

A infraestrutura tradicional geralmente exige prever a quantidade de recursos de computação que sua aplicação usará ao longo de vários anos. Se você subestimar, suas aplicações não terão potência para lidar com tráfego inesperado, podendo resultar em insatisfação do cliente. Se você superestimar, estará desperdiçando dinheiro com recursos supérfluos. A natureza sob demanda e elástica da nuvem permite que a infraestrutura fique alinhada de perto à demanda real, aumentando assim a utilização geral e reduzindo custos. Embora a computação em nuvem forneça capacidade sob demanda virtualmente ilimitada, as arquiteturas de sistema precisam ser capazes de aproveitar esses recursos sem atritos. Existem geralmente duas formas de escalar uma arquitetura de TI: verticalmente e horizontalmente.

A AWS Cloud fornece capacidades de governança que permitem o monitoramento contínuo de mudanças de configuração nos seus recursos de TI. Como os ativos da AWS são recursos programáveis, sua política de segurança pode ser formalizada e incorporada ao desenho da sua infraestrutura. Com a capacidade de subir ambientes temporários, testes de segurança agora podem fazer parte do seu *pipeline* de entrega contínua. *Solutions Architects* podem aproveitar uma infinidade de recursos nativos de segurança e criptografia da AWS que ajudam a alcançar níveis mais altos de proteção de dados e conformidade em todas as camadas das arquiteturas em nuvem.

Como a AWS torna a paralelização simples, *Solutions Architects* precisam internalizar o conceito de paralelização ao projetar arquiteturas na nuvem. É recomendável não apenas implementar a paralelização sempre que possível, mas também automatizá-la, porque a nuvem permite criar um processo repetível com muita facilidade.

À medida que a complexidade da aplicação aumenta, uma característica desejável de um sistema de TI é que ele possa ser dividido em componentes menores e fracamente acoplados. *Solutions Architects* devem projetar sistemas de forma a reduzir interdependências, de modo que uma mudança ou falha em um componente não se propague em cascata para outros componentes.

Quando organizações tentam mapear suas especificações de sistema existentes para as disponíveis na nuvem, percebem que a nuvem pode não ter a especificação exata do recurso que têm *on-premises*. Organizações não devem temer nem se sentir limitadas ao usar recursos de nuvem. Mesmo que não obtenham uma réplica exata do *hardware* no ambiente de nuvem, têm a capacidade de obter mais desses recursos na nuvem para compensar.

Ao focar em conceitos e boas práticas — como projetar para falhas, desacoplar os componentes da aplicação, entender e implementar elasticidade, combiná-la com paralelização e integrar segurança em todos os aspectos da arquitetura da aplicação —, *Solutions Architects* conseguem compreender as considerações de projeto necessárias para construir aplicações altamente escaláveis na nuvem. Como cada caso de uso é único, *Solutions Architects* precisam permanecer diligentes ao avaliar como boas práticas e padrões podem ser aplicados a cada implementação. O tema de arquiteturas de computação em nuvem é amplo e está em contínua evolução.

---

## 4. Pontos Essenciais para Prova (*Exam Essentials*)

- **Entenda arquiteturas altamente disponíveis:** Um sistema é altamente disponível quando consegue suportar a falha de um componente individual ou de múltiplos componentes. Se você projetar arquiteturas partindo da premissa de que qualquer componente eventualmente falhará, os sistemas não falharão quando um componente individual falhar.
- **Entenda redundância:** A redundância pode ser implementada em modo *standby* ou ativo (*active*). Quando um recurso falha em redundância *standby*, a funcionalidade é recuperada em um recurso secundário usando um processo chamado *failover*. O *failover* normalmente exigirá algum tempo antes de ser concluído, e durante esse período o recurso permanece indisponível. Na redundância ativa, as requisições são distribuídas para múltiplos recursos de computação redundantes e, quando um deles falha, os demais podem simplesmente absorver uma parcela maior da carga de trabalho. Em comparação à redundância *standby*, a redundância ativa pode alcançar melhor utilização e afetar uma população menor quando ocorre uma falha.
- **Entenda elasticidade:** Arquiteturas elásticas conseguem suportar crescimento de usuários, tráfego ou tamanho de dados sem queda de desempenho. É importante construir sistemas elásticos sobre uma arquitetura escalável. Essas arquiteturas devem escalar de forma linear, onde adicionar recursos extras resulta em um aumento pelo menos proporcional na capacidade de atender carga adicional do sistema. O crescimento de recursos deve introduzir economias de escala, e o custo deve seguir a mesma dimensão que gera valor de negócio para o sistema. Existem geralmente duas formas de escalar uma arquitetura de TI: verticalmente e horizontalmente.
- **Entenda escalonamento vertical:** O escalonamento vertical ocorre por meio do aumento das especificações de um recurso individual (por exemplo, atualizar um servidor com um disco rígido maior ou uma CPU mais rápida). Essa forma de escalar pode eventualmente atingir um limite e nem sempre é uma abordagem econômica ou altamente disponível.
- **Entenda escalonamento horizontal:** O escalonamento horizontal ocorre por meio do aumento no número de recursos. Essa é uma ótima forma de construir aplicações em escala de Internet que aproveitam a elasticidade da computação em nuvem. É importante entender o impacto de arquiteturas *stateless* e *stateful* antes de implementar o escalonamento horizontal.
- **Entenda aplicações *stateless*:** Uma aplicação *stateless* não precisa de conhecimento de interações anteriores e não armazena informações de sessão. Uma aplicação *stateless* pode escalar horizontalmente porque qualquer requisição pode ser atendida por qualquer um dos recursos de computação disponíveis do sistema.
- **Entenda acoplamento fraco:** À medida que a complexidade da aplicação aumenta, uma característica desejável de um sistema de TI é que ele possa ser dividido em componentes menores e fracamente acoplados. Isso significa que sistemas de TI devem ser projetados como “caixas-pretas” para reduzir interdependências, de modo que uma mudança ou falha em um componente não se propague em cascata para outros componentes. Quanto mais fracamente acoplados estiverem os componentes do sistema, maior será a escala que eles atingem.
- **Entenda as diferentes opções de armazenamento na AWS:** A AWS oferece uma ampla gama de opções de armazenamento para *backup*, arquivamento e recuperação de desastres, bem como armazenamento em bloco, arquivo e objeto para atender a uma infinidade de casos de uso. É importante, sob os aspectos de custo, desempenho e funcionalidade, aproveitar diferentes opções de armazenamento disponíveis na AWS para diferentes tipos de conjuntos de dados.

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Ao projetar um sistema fracamente acoplado, quais serviços da AWS fornecem uma camada intermediária de armazenamento durável entre componentes? (Escolha 2 respostas.)**
  - A. Amazon CloudFront
  - B. Amazon Kinesis
  - C. Amazon Route 53
  - D. AWS CloudFormation
  - E. Amazon Simple Queue Service (Amazon SQS)

2. **Quais das alternativas a seguir ajudarão a aumentar a disponibilidade de um conjunto de servidores *web* (*web server farm*)? (Escolha 2 respostas.)**
  - A. Usar o Amazon CloudFront para entregar conteúdo aos usuários finais com baixa latência e altas taxas de transferência de dados.
  - B. Iniciar as instâncias de servidor *web* em múltiplas *Availability Zones*.
  - C. Utilizar *Auto Scaling* para recuperar-se de instâncias com falha.
  - D. Implantar as instâncias em uma *Amazon Virtual Private Cloud* (*Amazon VPC*).
  - E. Adicionar mais CPU e RAM a cada instância.

3. **Quais dos serviços da AWS Cloud a seguir são projetados de acordo com o princípio *Multi-AZ*? (Escolha 2 respostas.)**
  - A. Amazon DynamoDB
  - B. Amazon ElastiCache
  - C. Elastic Load Balancing
  - D. Amazon Virtual Private Cloud (Amazon VPC)
  - E. Amazon Simple Storage Service (Amazon S3)

4. **Seu *site* de *e-commerce* foi projetado para ser *stateless* e atualmente roda em uma frota de instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*). Buscando controlar custos e aumentar a disponibilidade, você tem o requisito de escalar a frota com base na utilização de CPU e rede para acompanhar a curva de demanda do seu *site*. Quais serviços você precisa para atender a esse requisito? (Escolha 2 respostas.)**
  - A. Amazon CloudWatch
  - B. Amazon DynamoDB
  - C. Elastic Load Balancing
  - D. Auto Scaling
  - E. Amazon Simple Storage Service (Amazon S3)

5. **Seu departamento de conformidade determinou um novo requisito de que todos os dados em volumes do *Amazon Elastic Block Store* (*Amazon EBS*) devem ser criptografados. Quais das etapas a seguir você executaria para seus volumes *Amazon EBS* existentes atenderem ao novo requisito? (Escolha 3 respostas.)**
  - A. Mover o volume *Amazon EBS* existente para uma *Amazon Virtual Private Cloud* (*Amazon VPC*).
  - B. Criar um novo volume *Amazon EBS* com criptografia habilitada.
  - C. Modificar as propriedades do volume *Amazon EBS* existente para habilitar a criptografia.
  - D. Anexar um volume *Amazon EBS* com criptografia habilitada à instância que hospeda os dados e, em seguida, migrar os dados para o volume *Amazon EBS* com criptografia habilitada.
  - E. Copiar os dados do volume *Amazon EBS* não criptografado para o volume *Amazon EBS* com criptografia habilitada.

6. **Ao construir uma arquitetura resiliente a *Distributed Denial of Service* (*DDoS*), como a *Amazon Virtual Private Cloud* (*Amazon VPC*) ajuda a minimizar a superfície de ataque? (Escolha 3 respostas.)**
  - A. Reduz o número de pontos de entrada necessários na Internet.
  - B. Combina o tráfego de usuários finais com o tráfego de gerenciamento.
  - C. Ofusca pontos de entrada necessários na Internet a ponto de usuários finais não confiáveis não poderem acessá-los.
  - D. Adiciona pontos de entrada não críticos na Internet à arquitetura.
  - E. Escala a rede para absorver ataques *DDoS*.

7. **Sua aplicação de *e-commerce* fornece relatórios diários e *ad hoc* para várias unidades de negócios sobre compras de clientes. Isso está gerando um nível extremamente alto de tráfego de leitura para sua instância MySQL do *Amazon Relational Database Service* (*Amazon RDS*). O que você pode fazer para escalar o tráfego de leitura sem impactar o desempenho do seu banco de dados?**
  - A. Aumentar o armazenamento alocado para a instância do *Amazon RDS*.
  - B. Modificar a instância do *Amazon RDS* para uma implantação *Multi-AZ*.
  - C. Criar uma réplica de leitura (*read replica*) para uma instância do *Amazon RDS*.
  - D. Alterar a versão do motor de banco de dados da instância do *Amazon RDS*.

8. **Seu *site* está hospedado em uma frota de servidores *web* balanceados entre múltiplas *Availability Zones* usando um *Elastic Load Balancer* (*ELB*). Qual tipo de conjunto de registros no *Amazon Route 53* pode ser usado para apontar `myawesomeapp.com` para o seu *site*?**
  - A. Conjunto de registros de recurso *Type A Alias*.
  - B. Conjunto de registros *MX*.
  - C. Conjunto de registros *TXT*.
  - D. Conjunto de registros *CNAME*.

9. **Você precisa de uma forma segura de distribuir suas credenciais AWS para uma aplicação rodando em instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*) a fim de acessar serviços complementares da AWS Cloud. Qual abordagem dá à sua aplicação acesso a credenciais de curto prazo para assinar requisições enquanto protege essas credenciais de outros usuários?**
  - A. Adicionar suas credenciais ao parâmetro *UserData* de cada instância *Amazon EC2*.
  - B. Usar um arquivo de configuração para armazenar suas *access keys* e *secret keys* nas instâncias *Amazon EC2*.
  - C. Especificar suas *access keys* e *secret keys* diretamente na sua aplicação.
  - D. Provisionar as instâncias *Amazon EC2* com um *instance profile* que tenha os privilégios apropriados.

10. **Você está executando um conjunto de microsserviços no *AWS Lambda* que fornecem a lógica de negócios e o acesso a dados armazenados no *Amazon DynamoDB* para seu sistema de gerenciamento de tarefas. Você precisa criar *Application Program Interfaces* (*APIs*) *RESTful* bem definidas para esses microsserviços que escalem com o tráfego para suportar um novo aplicativo móvel. Qual serviço da AWS Cloud você pode usar para criar as APIs *RESTful* necessárias?**
  - A. Amazon Kinesis
  - B. Amazon API Gateway
  - C. Amazon Cognito
  - D. Amazon Elastic Compute Cloud (Amazon EC2) Container Registry

11. **Seu *site* WordPress está hospedado em uma frota de instâncias do *Amazon Elastic Compute Cloud* (*Amazon EC2*) que utilizam *Auto Scaling* para fornecer alta disponibilidade. Para garantir que o conteúdo do *site* WordPress seja mantido durante eventos de *scale up* e *scale down*, você precisa de um sistema de arquivos comum compartilhado entre mais de uma instância *Amazon EC2*. Qual serviço da AWS Cloud pode atender a esse requisito?**
  - A. Amazon CloudFront
  - B. Amazon ElastiCache
  - C. Amazon Elastic File System (Amazon EFS)
  - D. Amazon Elastic Beanstalk

12. **Você está alterando sua aplicação para mover informações de estado de sessão para fora das instâncias individuais do *Amazon Elastic Compute Cloud* (*Amazon EC2*) a fim de aproveitar a elasticidade e os benefícios de custo fornecidos pelo *Auto Scaling*. Qual dos serviços da AWS Cloud a seguir é mais adequado como alternativa para armazenar informações de estado de sessão?**
  - A. Amazon DynamoDB
  - B. Amazon Redshift
  - C. Amazon Storage Gateway
  - D. Amazon Kinesis

13. **Uma aplicação de compartilhamento de mídia está produzindo um volume muito alto de dados em um período muito curto. Seus serviços de *back-end* não conseguem gerenciar o grande volume de transações. Qual opção oferece uma forma de gerenciar o fluxo de transações para seus serviços de *back-end*?**
  - A. Armazenar as transações de entrada em uma instância do *Amazon Relational Database Service* (*Amazon RDS*) para que seus serviços de *back-end* as recuperem quando houver tempo.
  - B. Usar uma fila do *Amazon Simple Queue Service* (*Amazon SQS*) para armazenar em *buffer* as transações de entrada.
  - C. Usar um tópico do *Amazon Simple Notification Service* (*Amazon SNS*) para armazenar em *buffer* as transações de entrada.
  - D. Armazenar as transações de entrada em um *cluster* do *Amazon Elastic MapReduce* (*Amazon EMR*) para que seus serviços de *back-end* as recuperem quando houver tempo.

14. **Quais das alternativas a seguir são boas práticas para gerenciar *access keys* de usuários do *AWS Identity and Access Management* (*IAM*)? (Escolha 3 respostas.)**
  - A. Embutir *access keys* diretamente no código da aplicação.
  - B. Usar diferentes *access keys* para diferentes aplicações.
  - C. Rotacionar *access keys* periodicamente.
  - D. Manter *access keys* não utilizadas por tempo indeterminado.
  - E. Configurar *Multi-Factor Authentication* (*MFA*) para suas operações mais sensíveis.

15. **Você precisa implementar um serviço para escanear chamadas de *Application Program Interface* (*API*) e o histórico de eventos relacionados na sua conta AWS. Esse serviço detectará coisas como permissões não utilizadas, uso excessivo de contas privilegiadas e *logins* anômalos. Quais dos serviços da AWS Cloud a seguir podem ser aproveitados para implementar esse serviço? (Escolha 3 respostas.)**
  - A. AWS CloudTrail
  - B. Amazon Simple Storage Service (Amazon S3)
  - C. Amazon Route 53
  - D. Auto Scaling
  - E. AWS Lambda

16. **Regulamentações governamentais exigem que sua empresa mantenha toda a correspondência por um período de sete anos por motivos de conformidade. Qual é o melhor mecanismo de armazenamento para manter esses dados seguros de forma econômica?**
  - A. Amazon S3
  - B. Amazon Glacier
  - C. Amazon EBS
  - D. Amazon EFS

17. **Sua empresa fornece conteúdo de mídia pela Internet para clientes por meio de um modelo de assinatura paga. Você utiliza o *Amazon CloudFront* para distribuir conteúdo aos clientes com baixa latência. Qual abordagem você pode usar para entregar esse conteúdo privado com segurança aos assinantes pagos?**
  - A. Fornecer URLs assinadas (*signed URLs*) do *Amazon CloudFront* a usuários autenticados para acessar o conteúdo pago.
  - B. Usar requisições *HTTPS* para garantir que seus objetos sejam criptografados quando o *Amazon CloudFront* os entregar aos espectadores.
  - C. Configurar o *Amazon CloudFront* para compactar os arquivos de mídia automaticamente para assinantes pagos.
  - D. Usar o recurso de restrição geográfica (*geo restriction*) do *Amazon CloudFront* para restringir o acesso a toda a mídia de assinatura paga no nível de país.

18. **Sua empresa oferece serviços de transcodificação para produtores amadores formatarem seus curtas-metragens em diversos formatos de vídeo. Qual serviço oferece a melhor opção para armazenar os vídeos?**
  - A. Amazon Glacier
  - B. Amazon Simple Storage Service (Amazon S3)
  - C. Amazon Relational Database Service (Amazon RDS)
  - D. AWS Storage Gateway

19. **Uma semana antes da *Cyber Monday* do ano passado, o *data center* corporativo sofreu falha de uma unidade de ar-condicionado que causou inundação nos *racks* de servidores. A interrupção resultante custou receita significativa à empresa. Seu CIO determinou a migração para a nuvem, mas ainda está preocupado com falhas catastróficas em um *data center*. O que você pode fazer para aliviar as preocupações dele?**
  - A. Distribuir a arquitetura entre múltiplas *Availability Zones*.
  - B. Usar uma *Amazon Virtual Private Cloud* (*Amazon VPC*) com sub-redes.
  - C. Iniciar a computação dos serviços de processamento em um *placement group*.
  - D. Comprar *Reserved Instances* para as instâncias dos serviços de processamento.

20. **Sua *Amazon Virtual Private Cloud* (*Amazon VPC*) inclui múltiplas sub-redes privadas. As instâncias nessas sub-redes privadas devem acessar *Application Program Interfaces* (*APIs*) de pagamentos de terceiros pela Internet. Qual opção fornecerá acesso altamente disponível à Internet para as instâncias nas sub-redes privadas?**
  - A. Criar um *AWS Storage Gateway* em cada *Availability Zone* e configurar o roteamento para garantir que os recursos usem o *AWS Storage Gateway* na mesma *Availability Zone*.
  - B. Criar um *customer gateway* em cada *Availability Zone* e configurar o roteamento para garantir que os recursos usem o *customer gateway* na mesma *Availability Zone*.
  - C. Criar um *Network Address Translation* (*NAT*) *gateway* em cada *Availability Zone* e configurar o roteamento para garantir que os recursos usem o *NAT gateway* na mesma *Availability Zone*.
  - D. Criar um *NAT gateway* em uma *Availability Zone* e configurar o roteamento para garantir que os recursos usem esse *NAT gateway* em todas as *Availability Zones*.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **B e E** — *Amazon Kinesis* e *Amazon SQS* atuam como camadas intermediárias duráveis/de *buffer* entre componentes.
> 2. **B e C** — Múltiplas *AZs* e *Auto Scaling* aumentam a disponibilidade de uma frota *web*.
> 3. **C e E** — *Elastic Load Balancing* e *Amazon S3* são projetados de forma redundante em múltiplas *AZs*.
> 4. **A e D** — *Amazon CloudWatch* monitora métricas e *Auto Scaling* escala a frota.
> 5. **B, D e E** — Criptografia em volumes *EBS* existentes exige criar volume criptografado e copiar/migrar os dados.
> 6. **A, C e E** — Reduzir pontos de entrada, isolar/restringir exposição e escalar a rede reduzem a superfície de ataque.
> 7. **C** — *Read replicas* absorvem alto volume de leitura sem sobrecarregar a instância principal.
> 8. **A** — *Type A Alias* aponta o domínio raiz para o *ELB*.
> 9. **D** — *Instance profiles* fornecem credenciais temporárias às instâncias *EC2*.
> 10. **B** — *Amazon API Gateway* cria e escala APIs *RESTful* para microsserviços.
> 11. **C** — *Amazon EFS* fornece sistema de arquivos compartilhado entre instâncias *EC2*.
> 12. **A** — *Amazon DynamoDB* é adequado para armazenar estado de sessão fora das instâncias.
> 13. **B** — Filas *SQS* amortecem picos de transações para o *back-end*.
> 14. **B, C e E** — Separar chaves, rotacionar periodicamente e exigir *MFA* em operações sensíveis.
> 15. **A, B e E** — *CloudTrail* registra eventos, *S3* armazena *logs* e *Lambda* processa/analisa.
> 16. **B** — *Amazon Glacier* (*S3 Glacier*) é indicado para retenção de longo prazo de baixo custo.
> 17. **A** — *Signed URLs* protegem conteúdo privado no *CloudFront*.
> 18. **B** — *Amazon S3* é o armazenamento indicado para entrada e saída de vídeos na transcodificação.
> 19. **A** — Distribuir em múltiplas *Availability Zones* isola falhas de um *data center*.
> 20. **C** — Um *NAT gateway* por *Availability Zone* garante acesso de saída altamente disponível.