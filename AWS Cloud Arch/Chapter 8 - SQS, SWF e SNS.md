
---
tags:
- aws
- saa-c03
- sqs
- swf
- sns
- mensageria
- obsidian
aliases:
- Serviços de Aplicação AWS - SQS, SWF e SNS
- SQS, SWF e SNS
---

# Serviços de Aplicação e Mensageria na AWS — Amazon SQS, Amazon SWF e Amazon SNS

> [!abstract] Objetivo do capítulo
> Consolidar os conceitos, recursos operacionais, protocolos e cenários de uso do **Amazon SQS**, **Amazon SWF** e **Amazon SNS** para o exame **AWS Certified Solutions Architect – Associate (SAA-C03)**.

## 1. Visão geral

Este capítulo aborda três serviços gerenciados da AWS voltados ao desacoplamento, coordenação de tarefas e envio de mensagens/notificações entre componentes distribuídos.

| Serviço | Categoria | Principal finalidade | Carga / foco |
| :--- | :--- | :--- | :--- |
| **Amazon SQS** | Fila de mensagens (*Message Queue*) | Desacoplar componentes e armazenar mensagens de forma confiável | Troca assíncrona baseada em *polling* |
| **Amazon SWF** | Coordenação de *workflow* | Orquestrar tarefas distribuídas, dependências, estado e execução | Fluxos de trabalho orientados a tarefas |
| **Amazon SNS** | Notificações *push* / *Pub-Sub* | Distribuir mensagens para múltiplos assinantes ou destinos | Entrega assíncrona via tópicos e *fanout* |

---

## 2. Amazon SQS — Fila de mensagens gerenciada

O **Amazon Simple Queue Service (SQS)** é um serviço de fila gerenciado e escalável que ajuda a desacoplar a infraestrutura, permitindo que componentes distribuídos enviem e recebam mensagens sem perda e sem exigir disponibilidade simultânea de todos os serviços.

### Identificadores, metadados e ciclo de vida

- **Identificadores principais:** *Queue URLs* (URLs das filas), *Message IDs* (IDs das mensagens) e *Receipt Handles* (identificadores de recebimento usados ao excluir ou gerenciar uma mensagem recebida).
- **Propriedades e atributos:** mensagens possuem metadados e atributos como `Message ID`, `Body` (corpo da mensagem) e *Message Attributes* (atributos de mensagens).
- **Ordem de entrega:** por padrão, o Amazon SQS não garante a entrega das mensagens em uma ordem específica.
- **Retenção de mensagens:** o período padrão de retenção é de **4 dias**, configurável no intervalo de 1 minuto até o máximo de **14 dias**.

### Tempos, *polling* e recursos de fila

- **Visibility Timeout (Tempo de visibilidade):** período durante o qual uma mensagem recebida por um consumidor fica oculta para outros componentes processarem. O padrão é **30 segundos** e o máximo permitido é de **12 horas**.
- **Long Polling:** faz a operação `ReceiveMessage` aguardar entre **1 e 20 segundos** quando não há mensagens disponíveis. Se uma mensagem chegar nesse intervalo, ela é retornada rapidamente; caso contrário, uma nova chamada `ReceiveMessage` é necessária. Reduz *tight loops* (consultas repetitivas vazias), economiza CPU e diminui custos configurando `WaitTimeSeconds` com valor maior que zero.
- **Delay Queues e Message Timers:** atrasam a entrega/visibilidade inicial de mensagens para os consumidores.
- **Dead Letter Queues (DLQ):** filas destinadas a mensagens que não puderam ser processadas com sucesso após o limite de tentativas, facilitando depuração e análise de falhas.
- **Controle de acesso:** políticas de fila e permissões do *IAM* permitem controlar o acesso à fila, inclusive concedendo permissões para outras contas AWS por meio de uma política na própria fila SQS.

---

## 3. Amazon SWF — Coordenação de *workflows*

O **Amazon Simple Workflow Service (SWF)** permite criar aplicações que coordenam o trabalho entre componentes distribuídos por meio de *tasks* (unidades lógicas de trabalho), gerenciando dependências, agendamento, execução simultânea e estado sem que você precise controlar manualmente a complexidade interna de rastreamento.

### Estrutura, domínios e componentes

- **Workflows e Domains:** um *workflow* coordena atividades para atingir um resultado específico (por exemplo, processar um pedido). Cada *workflow* pertence a um *Domain* (domínio), que define seu escopo; *workflows* no mesmo domínio podem interagir entre si, enquanto *workflows* em domínios diferentes não interagem diretamente.
- **Outros conceitos do ciclo de vida:** *Workflow History* (histórico do *workflow*), *Actors* (atores), *Tasks* (tarefas), *Object Identifiers* (identificadores de objetos), *Task Lists* (listas de tarefas), *Workflow Execution Closure* (encerramento da execução do *workflow*) e *Long Polling*.

### Atores do Amazon SWF

- **Activity Workers:** executam as atividades e tarefas do *workflow*.
- **Workflow Starters:** iniciam a execução dos *workflows*.
- **Deciders:** definem a lógica de coordenação do trabalho, especificando a sequência das atividades, os tempos de execução e as condições de falha.

---

## 4. Amazon SNS — Notificações *push* e *pub/sub*

O **Amazon Simple Notification Service (SNS)** é um serviço de notificações do tipo *push* que envia mensagens individuais ou múltiplas para um grande número de destinatários por meio de um modelo de publicação e assinatura (*publish/subscribe*).

### Modelo *pub/sub*, tópicos e cenários

- **Publishers e Subscribers:** *publishers* (publicadores/produtores) enviam mensagens para um *topic* (tópico), e *subscribers* (assinantes/consumidores) recebem as mensagens encaminhadas pelo tópico de acordo com o protocolo configurado.
- **Identificação e ciclo de vida de tópicos:** ao criar um tópico, um *Amazon Resource Name* (*ARN*) é gerado automaticamente. Mensagens publicadas em um tópico não podem ser recuperadas ou excluídas após a publicação bem-sucedida.
- **Cenários comuns:** *Fanout* (distribuição de uma única mensagem para múltiplos destinos, como várias filas SQS inscritas no mesmo tópico), alertas de aplicações/sistemas, notificações *push* para dispositivos móveis, e-mails e SMS.

### Protocolos suportados pelo Amazon SNS

| Protocolo | Descrição |
| :--- | :--- |
| **HTTP** | Comunicação por *HTTP*. |
| **HTTPS** | Comunicação segura por *HTTPS*. |
| **SMS** | Envio de mensagens de texto. |
| **Email** | Envio de e-mails. |
| **Email-JSON** | Envio de e-mails em formato *JSON*. |
| **Amazon SQS** | Entrega de mensagens em filas *SQS*. |
| **AWS Lambda** | Invocação de funções *Lambda*. |

> [!important] Atenção para a prova
> **Amazon SQS** usa modelo de leitura/consumo (*polling* da fila), enquanto o **Amazon SNS** funciona como entrega *push* baseada em tópicos. No **Amazon SWF**, o **Decider** coordena a sequência e as falhas das tarefas, enquanto os **Activity Workers** executam o trabalho e os **Workflow Starters** iniciam o fluxo.

> [!tip] Regra rápida para questões de cenário
> - Desacoplar componentes com fila e reduzir leituras vazias/custos $\rightarrow$ **Amazon SQS** com **Long Polling** (`WaitTimeSeconds` maior que zero)
> - Evitar que outros consumidores peguem a mesma mensagem durante o processamento $\rightarrow$ **Visibility Timeout** (padrão de 30s; máximo de 12h)
> - Enviar uma mesma mensagem para várias filas SQS simultaneamente $\rightarrow$ **Amazon SNS** (*Fanout* com filas SQS inscritas no tópico)
> - Coordenar tarefas, dependências, estado e lógica de decisão em *workflows* $\rightarrow$ **Amazon SWF** (*Decider*, *Activity Workers* e *Workflow Starters*)

---

## 5. Questões de revisão — AWS SAA-C03

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **Qual das alternativas a seguir NÃO é um protocolo suportado pelo Amazon Simple Notification Service (Amazon SNS)?**
  - A. HTTPS
  - B. AWS Lambda
  - C. Email-JSON
  - D. Amazon DynamoDB

2. **Quando você cria um novo tópico no Amazon Simple Notification Service (Amazon SNS), qual dos itens a seguir é criado automaticamente?**
  - A. Um *Amazon Resource Name* (*ARN*).
  - B. Um assinante (*subscriber*).
  - C. Uma fila do *Amazon Simple Queue Service* (*Amazon SQS*) para entregar as mensagens do tópico SNS.
  - D. Uma mensagem.

3. **Quais das alternativas a seguir são características do Amazon Simple Notification Service (Amazon SNS)? (Escolha 3 respostas.)**
  - A. Publicadores (*Publishers*).
  - B. Leitores (*Readers*).
  - C. Assinantes (*Subscribers*).
  - D. Tópico (*Topic*).

4. **Qual é o tempo padrão do *Visibility Timeout* de uma mensagem no Amazon Simple Queue Service (Amazon SQS)?**
  - A. 30 segundos.
  - B. 60 segundos.
  - C. 1 hora.
  - D. 12 horas.

5. **Qual é o maior tempo permitido para o *Visibility Timeout* de uma mensagem no Amazon Simple Queue Service (Amazon SQS)?**
  - A. 30 segundos.
  - B. 60 segundos.
  - C. 1 hora.
  - D. 12 horas.

6. **Quais das alternativas a seguir são propriedades válidas de uma mensagem do Amazon Simple Queue Service (Amazon SQS)? (Escolha 2 respostas.)**
  - A. Destino (*Destination*).
  - B. ID da mensagem (*Message ID*).
  - C. Tipo (*Type*).
  - D. Corpo da mensagem (*Body*).

7. **Você é um arquiteto de soluções que trabalha em uma empresa de aplicações móveis. A empresa deseja utilizar o Amazon Simple Workflow Service (Amazon SWF) em seu novo aplicativo de pedidos de comida para viagem. O sistema terá vários *workflows* que precisarão interagir entre si. Qual orientação você deve fornecer sobre a estruturação do ambiente Amazon SWF?**
  - A. Utilizar vários domínios, cada um contendo um único *workflow*, e projetar os *workflows* para interagir entre diferentes domínios.
  - B. Utilizar um único domínio contendo vários *workflows*. Dessa maneira, os *workflows* poderão interagir entre si.
  - C. Utilizar um único domínio com um único *workflow* e concentrar todas as atividades nesse único *workflow*.
  - D. Os *workflows* não podem interagir entre si. Seria melhor utilizar o *Amazon Simple Queue Service* (*Amazon SQS*) e o *Amazon Simple Notification Service* (*Amazon SNS*) na aplicação.

8. **No Amazon Simple Workflow Service (Amazon SWF), quais das alternativas a seguir representam atores (*actors*)? (Escolha 3 respostas.)**
  - A. *Workers* de atividades (*Activity Workers*).
  - B. Iniciadores de *workflows* (*Workflow Starters*).
  - C. *Deciders*.
  - D. Tarefas de atividades (*Activity Tasks*).

9. **Você está projetando uma nova aplicação e precisa garantir que seus componentes não estejam fortemente acoplados. Está avalizando diferentes serviços da AWS para alcançar esse objetivo. Seus requisitos são: as mensagens entre os componentes da aplicação não podem ser entregues mais de uma vez; as tarefas devem ser concluídas de forma síncrona ou assíncrona; e deve existir algum tipo de lógica da aplicação que decida o que fazer quando as tarefas forem concluídas. Qual serviço de aplicação você deve utilizar?**
  - A. *Amazon Simple Queue Service* (*Amazon SQS*).
  - B. *Amazon Simple Workflow Service* (*Amazon SWF*).
  - C. *Amazon Simple Storage Service* (*Amazon S3*).
  - D. *Amazon Simple Email Service* (*Amazon SES*).

10. **Como o Amazon Simple Queue Service (Amazon SQS) entrega as mensagens?**
  - A. Último a entrar, primeiro a sair (*Last In, First Out* – *LIFO*).
  - B. Primeiro a entrar, primeiro a sair (*First In, First Out* – *FIFO*).
  - C. Sequencialmente.
  - D. O Amazon SQS não garante a entrega das mensagens em uma ordem específica.

11. **Qual das alternativas apresenta uma maneira eficiente de distribuir uma única mensagem do Amazon Simple Notification Service (Amazon SNS) para várias filas do Amazon Simple Queue Service (Amazon SQS)?**
  - A. Criar um tópico no Amazon SNS. Em seguida, criar várias filas do Amazon SQS e inscrevê-las nesse tópico.
  - B. Criar uma única fila do Amazon SQS que se inscreva em vários tópicos do Amazon SNS.
  - C. O Amazon SNS permite exatamente um assinante por tópico; portanto, a distribuição para vários destinos (*fanout*) não é possível.
  - D. Criar um tópico no Amazon SNS. Desenvolver uma aplicação que se inscreva nesse tópico, duplique a mensagem e envie as cópias para várias filas do Amazon SQS.

12. **Sua aplicação consulta frequentemente uma fila do Amazon Simple Queue Service (Amazon SQS) e recebe respostas imediatamente, muitas vezes com resultados vazios em `ReceiveMessageResponse`. O que pode ser feito para reduzir os custos do Amazon SQS?**
  - A. A precificação do Amazon SQS não inclui custos por solicitações ao serviço; portanto, não há motivo para preocupação.
  - B. Aumentar o valor do tempo limite do *Short Polling* para aguardar mais tempo pelas mensagens antes de retornar uma resposta.
  - C. Aumentar o valor do tempo de visibilidade das mensagens.
  - D. Utilizar *Long Polling*, informando um valor de `WaitTimeSeconds` maior que zero ao chamar `ReceiveMessage`.

13. **Qual é o maior tempo permitido para o intervalo de espera (*timeout*) do *Long Polling* no Amazon Simple Queue Service (Amazon SQS)?**
  - A. 10 segundos.
  - B. 20 segundos.
  - C. 30 segundos.
  - D. 1 hora.

14. **Qual é o maior período configurável de retenção de mensagens no Amazon Simple Queue Service (Amazon SQS)?**
  - A. 30 minutos.
  - B. 4 dias.
  - C. 30 segundos.
  - D. 14 dias.

15. **Qual é o período padrão de retenção de mensagens no Amazon Simple Queue Service (Amazon SQS)?**
  - A. 30 minutos.
  - B. 4 dias.
  - C. 30 segundos.
  - D. 14 dias.

16. **O Amazon Simple Notification Service (Amazon SNS) é um serviço de notificações do tipo *push* que permite enviar mensagens individuais ou múltiplas para um grande número de destinatários. Quais tipos de clientes são suportados?**
  - A. Clientes Java e JavaScript que oferecem suporte aos tipos publicador e assinante.
  - B. Produtores e consumidores suportados por clientes C e C++.
  - C. Suporte a dispositivos móveis e *AMQP* para os tipos de clientes publicador e assinante.
  - D. Tipos de clientes publicador (*publisher*) e assinante (*subscriber*).

17. **No Amazon Simple Workflow Service (Amazon SWF), qual é a responsabilidade de um *Decider*?**
  - A. Executar cada etapa do trabalho.
  - B. Definir a lógica de coordenação do trabalho, especificando a sequência das atividades, os tempos de execução e as condições de falha.
  - C. Executar o *workflow*.
  - D. Registrar atividades e *workflows* no Amazon SWF.

18. **Um tópico do Amazon Simple Notification Service (Amazon SNS) pode ser recriado utilizando um nome de tópico que já foi utilizado anteriormente?**
  - A. Sim. Normalmente, o nome do tópico deverá estar disponível após 24 horas da exclusão do tópico anterior com o mesmo nome.
  - B. Sim. Normalmente, o nome do tópico deverá estar disponível entre 1 e 3 horas após a exclusão do tópico anterior com o mesmo nome.
  - C. Sim. Normalmente, o nome do tópico deverá estar disponível entre 30 e 60 segundos após a exclusão do tópico anterior com o mesmo nome.
  - D. Atualmente, esse recurso não é suportado.

19. **O que você deve fazer para conceder a outra conta AWS permissão de acesso à sua fila do Amazon Simple Queue Service (Amazon SQS)?**
  - A. Compartilhar as credenciais da sua conta AWS e permitir que as aplicações da outra conta utilizem essas credenciais para acessar a fila do Amazon SQS.
  - B. Criar um usuário para essa conta no *AWS Identity and Access Management* (*IAM*) e estabelecer uma política *IAM* que conceda acesso à fila.
  - C. Criar uma política para a fila do Amazon SQS que conceda acesso à outra conta.
  - D. Utilizar o emparelhamento de *VPCs* (*Amazon VPC Peering*) para alcançar esse objetivo.

20. **Uma mensagem do Amazon Simple Notification Service (Amazon SNS) pode ser excluída depois de ter sido publicada em um tópico?**
  - A. Somente se os assinantes ainda não tiverem lido a mensagem.
  - B. Somente se o parâmetro de recuperação de mensagem (*recall message*) do Amazon SNS tiver sido configurado.
  - C. Não. Depois que uma mensagem é publicada com sucesso em um tópico, ela não pode ser recuperada.
  - D. Sim. Entretanto, ela só pode ser excluída se os assinantes forem filas do Amazon SQS.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **D** — *Amazon DynamoDB* é um banco de dados NoSQL, não um protocolo de entrega do *Amazon SNS*.
> 2. **A** — Ao criar um tópico no *Amazon SNS*, um *ARN* (*Amazon Resource Name*) é criado automaticamente.
> 3. **A, C e D** — O modelo *pub/sub* do *Amazon SNS* envolve *publishers* (publicadores), *subscribers* (assinantes) e *topics* (tópicos).
> 4. **A** — O *Visibility Timeout* padrão de uma mensagem no *Amazon SQS* é de **30 segundos**.
> 5. **D** — O *Visibility Timeout* máximo permitido no *Amazon SQS* é de **12 horas**.
> 6. **B e D** — *Message ID* e *Body* são propriedades da mensagem no *Amazon SQS*.
> 7. **B** — *Workflows* dentro do mesmo domínio (*Domain*) podem interagir entre si; domínios isolam o escopo.
> 8. **A, B e C** — *Activity Workers*, *Workflow Starters* e *Deciders* são os atores principais do *Amazon SWF*.
> 9. **B** — O *Amazon SWF* coordena tarefas distribuídas com lógica de decisão sobre o andamento e conclusão das atividades.
> 10. **D** — Por padrão, o *Amazon SQS* não garante ordem específica de entrega das mensagens.
> 11. **A** — Inscrever várias filas *SQS* em um tópico *SNS* implementa o padrão *fanout* de forma nativa e escalável.
> 12. **D** — Configurar `WaitTimeSeconds` maior que zero ativa o *Long Polling*, reduzindo chamadas vazias repetitivas e custos.
> 13. **B** — O *Long Polling* no *Amazon SQS* aguarda entre 1 e **20 segundos**.
> 14. **D** — O período máximo configurável de retenção de mensagens no *Amazon SQS* é de **14 dias**.
> 15. **B** — O período padrão de retenção de mensagens no *Amazon SQS* é de **4 dias**.
> 16. **D** — O *Amazon SNS* opera com clientes publicadores (*publisher*) e assinantes (*subscriber*).
> 17. **B** — O *Decider* define a lógica de coordenação, sequência de tarefas, tempos de execução e tratamento de falhas.
> 18. **C** — Em cenários de recriação após exclusão de tópico, o nome costuma ficar disponível entre **30 e 60 segundos** (embora tópicos excluídos não sejam recuperados diretamente e assinaturas pendentes/excluídas possam ter regras próprias).
> 19. **C** — A forma adequada é configurar uma política na fila *SQS* concedendo permissão à outra conta AWS.
> 20. **C** — Uma vez publicada com sucesso em um tópico *SNS*, a mensagem não pode ser recuperada ou revogada.

---

## 6. Referências oficiais

- [Amazon SQS Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SQS Visibility Timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [Amazon SQS Short and Long Polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html)
- [Amazon SWF Documentation](https://docs.aws.amazon.com/amazonswf/latest/developerguide/swf-welcome.html)
- [Amazon SNS Documentation](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)