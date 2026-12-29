# Trilha prática AWS --- do Hello World à arquitetura escalável

**Objetivo:** aprender a provisionar, conectar, proteger, monitorar e
remover serviços AWS por meio de laboratórios pequenos e verificáveis.

**Aplicação-base:** `hello-aws`, uma API mínima em .NET 10.

**Região sugerida:** `us-east-1` (Norte da Virgínia), mantendo todos os
recursos na mesma região durante a trilha.

> **Atenção a custos:** este guia é educacional. Não presuma que os
> recursos serão gratuitos. EC2, EBS, RDS, endereços IPv4 públicos, NAT
> Gateway, ALB, KMS e CloudWatch podem gerar custos. Confira os preços
> da região e as condições da sua conta antes de criar recursos. Ao
> terminar cada laboratório, execute a seção de limpeza e confira o
> Billing/Cost Explorer. AWS Budgets gera alertas, mas não é um limite
> rígido de gastos.

------------------------------------------------------------------------

## Como usar este guia

-   Faça um laboratório por vez. Não avance enquanto os critérios de
    conclusão não forem atendidos.
-   Use nomes com prefixo `lab-aws-`, por exemplo `lab-aws-ec2-hello`.
-   Anote IDs, nomes, endpoints e decisões, mas **nunca coloque chaves
    privadas, senhas ou tokens no repositório**.
-   Primeiro use o Console AWS para reconhecer as configurações. Depois
    valide com AWS CLI quando indicado.
-   Não crie NAT Gateway nos primeiros exercícios.
-   Prefira permissões mínimas e Security Groups referenciando outros
    Security Groups, em vez de liberar redes inteiras.
-   Os nomes de menus do Console podem mudar. Se um rótulo estiver
    diferente, procure pelo nome do serviço e pela configuração
    descrita.

## Visão geral da trilha

  -----------------------------------------------------------------------
  Lab               Tema              Serviços          Resultado
                                      principais        
  ----------------- ----------------- ----------------- -----------------
  00                Preparação e      IAM, MFA, Budgets Conta preparada
                    custos                              

  01                Primeira          EC2, EBS, VPC,    API publicada
                    aplicação         Security Groups,  
                                      SSH/SCP           

  02                Banco gerenciado  RDS MySQL, DB     API persiste
                                      subnet group      dados

  03                Objetos           S3, IAM           Upload/download

  04                Mensageria        SNS, SQS, DLQ     Processamento
                                                        assíncrono

  05                Observabilidade   CloudWatch, SNS   Logs, dashboard e
                                                        alarme

  06                Segurança         IAM, KMS          Objeto
                                                        criptografado

  07                Escalabilidade    ALB, Launch       Múltiplas
                                      Template, Auto    instâncias
                                      Scaling           

  08                Consolidação      Todos             Arquitetura
                                                        integrada
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Laboratório 00 --- Preparação da conta e controle de custos

**Duração estimada:** 30--45 minutos.

## Objetivo

Preparar a conta para os experimentos e entender onde acompanhar gastos
e permissões.

## Passo a passo

1.  Entre no AWS Management Console e selecione `us-east-1`.
2.  Confirme se a conta é nova ou antiga e consulte as condições de Free
    Tier/créditos disponíveis para ela.
3.  Ative MFA na conta root. Não use a conta root nas tarefas diárias.
4.  Para o laboratório, use uma identidade administrativa individual com
    MFA ou IAM Identity Center, conforme a configuração disponível na
    conta. Evite criar access keys permanentes sem necessidade.
5.  Abra **Billing and Cost Management** e conheça:
    -   Bills: cobrança detalhada;
    -   Cost Explorer: análise de custos;
    -   Budgets: alertas de orçamento.
6.  Crie um orçamento mensal pequeno, compatível com o valor que aceita
    gastar, e configure alertas em diferentes percentuais, por exemplo
    50%, 80% e 100%.
7.  Se disponível, configure alertas de custo por e-mail.
8.  Abra IAM e observe Users, Groups, Roles e Policies. Não conceda
    permissões administrativas indiscriminadamente a aplicações.

## Validação

-   MFA ativo na conta root.
-   Acesso administrativo de laboratório funcionando.
-   Orçamento e alertas criados.
-   Você sabe localizar Bills e Cost Explorer.

## Perguntas de revisão

1.  Qual a diferença entre usuário IAM e IAM Role?
2.  Por que não se deve usar root no dia a dia?
3.  Um AWS Budget impede automaticamente que recursos sejam criados
    quando o limite é atingido?

**Resposta da pergunta 3:** não. Budgets alerta; não é, por si só, um
bloqueio de consumo.

## Limpeza

Não há infraestrutura de aplicação neste laboratório. Mantenha o
orçamento e os alertas.

------------------------------------------------------------------------

# Laboratório 01 --- Publicar um Hello World em EC2 e anexar EBS

**Duração estimada:** 60--90 minutos.

## Objetivo

Criar uma máquina Linux, conectar-se por SSH a partir do seu computador,
transferir o código-fonte, publicar uma API .NET e anexar um volume EBS.

## Arquitetura simplificada

``` text
Seu computador Linux
   | SSH (22) / SCP
   v
Internet Gateway -> Security Group -> EC2 (Amazon Linux 2023)
                                      |-- aplicação .NET :8080
                                      |-- volume raiz EBS
                                      |-- volume adicional EBS
```

## Parte A --- Criar a aplicação na sua máquina

Os comandos abaixo consideram Linux (por exemplo, Zorin OS/Ubuntu) com o
SDK .NET 10 instalado.

1.  Abra um terminal.
2.  Confira o SDK:

``` bash
dotnet --info
```

3.  Crie o projeto:

``` bash
mkdir -p ~/Projetos/aws-labs
cd ~/Projetos/aws-labs
dotnet new web -n HelloAws
cd HelloAws
```

4.  Substitua o conteúdo de `Program.cs` por:

``` csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => Results.Ok(new
{
    message = "Hello AWS!",
    environment = "EC2",
    status = "healthy"
}));

app.MapGet("/health", () => Results.Ok(new
{
    status = "healthy",
    timestampUtc = DateTime.UtcNow
}));

app.MapGet("/info", () => Results.Ok(new
{
    application = "hello-aws",
    runtime = Environment.Version.ToString(),
    machine = Environment.MachineName
}));

app.Run();
```

5.  Execute localmente:

``` bash
dotnet run --urls http://localhost:8080
```

6.  Em outro terminal, teste:

``` bash
curl http://localhost:8080/
curl http://localhost:8080/health
curl http://localhost:8080/info
```

7.  Interrompa a aplicação com `Ctrl+C`.

**Resultado esperado:** JSON com `message: Hello AWS!` e
`status: healthy`.

## Parte B --- Criar a instância EC2 no Console

1.  Abra o serviço **EC2**.
2.  Selecione **Instances \> Launch instances**.
3.  Nome: `lab-aws-ec2-hello`.
4.  AMI: Amazon Linux 2023.
5.  Tipo de instância: escolha uma opção pequena e elegível para as
    condições/preços da sua conta e região. Confira o custo antes de
    lançar.
6.  Crie ou selecione um Key Pair no formato `.pem`. Baixe a chave e
    guarde-a em local seguro. A AWS não permite baixar novamente a chave
    privada criada.
7.  Em Network settings:
    -   use a VPC padrão para este primeiro laboratório, se disponível;
    -   selecione uma subnet pública;
    -   habilite IP público;
    -   crie um Security Group chamado `lab-aws-ec2-sg`.
8.  Regras de entrada:
    -   SSH TCP 22: **My IP**, nunca `0.0.0.0/0`;
    -   Custom TCP 8080: temporariamente `0.0.0.0/0` apenas para testar
        a API neste laboratório. Remova essa regra ao terminar. Em uma
        configuração mais segura, restrinja o acesso ou coloque um
        ALB/reverse proxy na frente.
9.  Armazenamento: mantenha o volume raiz pequeno, respeitando o mínimo
    exigido pela AMI.
10. Revise o resumo e lance a instância.
11. Aguarde os status checks ficarem aprovados.
12. Anote o **Public IPv4 address** e o **Public IPv4 DNS**.

## Parte C --- Preparar a chave SSH no computador

No terminal local, mova a chave para `~/.ssh`. Exemplo:

``` bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
mv ~/Downloads/lab-aws-key.pem ~/.ssh/
chmod 400 ~/.ssh/lab-aws-key.pem
```

Ajuste o nome do arquivo ao nome real baixado. A permissão `400` evita
que outros usuários locais leiam a chave privada.

Descubra o DNS público na tela de detalhes da EC2. Nos comandos
seguintes, substitua `DNS_PUBLICO_DA_EC2` pelo valor real:

``` bash
ssh -i ~/.ssh/lab-aws-key.pem ec2-user@DNS_PUBLICO_DA_EC2
```

Na primeira conexão, o SSH pode perguntar se você confia na identidade
do servidor. Confirme somente se estiver conectando à instância
esperada.

**Importante:** para Amazon Linux, o usuário padrão costuma ser
`ec2-user`. Para Ubuntu Server, costuma ser `ubuntu`. O usuário depende
da AMI.

## Parte D --- Enviar arquivos da sua máquina para a EC2 (SCP)

Esta é a parte central do laboratório.

### Opção 1 --- Enviar o projeto inteiro

Execute no **terminal local**, não dentro da EC2:

``` bash
cd ~/Projetos/aws-labs
scp -i ~/.ssh/lab-aws-key.pem -r HelloAws \
  ec2-user@DNS_PUBLICO_DA_EC2:/home/ec2-user/
```

O que cada parte significa:

-   `scp`: cópia segura sobre SSH;
-   `-i`: caminho da chave privada;
-   `-r`: copia diretórios recursivamente;
-   `HelloAws`: pasta local de origem;
-   `ec2-user@...`: usuário e endereço da instância;
-   `:/home/ec2-user/`: diretório de destino remoto.

### Opção 2 --- Publicar localmente e enviar somente o artefato

Esta opção reduz a quantidade de arquivos enviados e é mais próxima de
um deploy simples.

No computador local:

``` bash
cd ~/Projetos/aws-labs/HelloAws
dotnet publish -c Release -o ./publish
```

Envie a pasta publicada:

``` bash
scp -i ~/.ssh/lab-aws-key.pem -r ./publish \
  ec2-user@DNS_PUBLICO_DA_EC2:/home/ec2-user/hello-aws-publish
```

O `dotnet publish` gera os arquivos necessários para executar a
aplicação. Neste exercício usaremos publicação dependente do runtime,
então o runtime compatível precisa existir na EC2.

### Opção 3 --- Git

Como alternativa, coloque o projeto em um repositório Git privado e, na
EC2, clone o repositório:

``` bash
git clone URL_DO_REPOSITORIO
```

Não coloque chaves `.pem`, senhas, connection strings com segredos ou
arquivos `.env` com credenciais no Git. Para este primeiro exercício,
prefira SCP: você verá claramente como a transferência SSH funciona.

## Parte E --- Instalar .NET e executar na EC2

Conecte-se por SSH:

``` bash
ssh -i ~/.ssh/lab-aws-key.pem ec2-user@DNS_PUBLICO_DA_EC2
```

Na EC2 (Amazon Linux 2023), instale o runtime .NET 10:

``` bash
sudo dnf install aspnetcore-runtime-10.0
dotnet --info
```

Se preferir compilar dentro da instância, instale o SDK:

``` bash
sudo dnf install -y dotnet-sdk-10.0
```

Para executar a pasta publicada:

``` bash
cd /home/ec2-user/hello-aws-publish
dotnet HelloAws.dll --urls http://0.0.0.0:8080
```

Mantenha o processo em execução durante o teste. Em outro terminal
local, acesse:

``` bash
curl http://DNS_PUBLICO_DA_EC2:8080/
```

Ou abra no navegador:

``` text
http://DNS_PUBLICO_DA_EC2:8080/
```

Se não funcionar, verifique: - instância em estado `Running` e status
checks aprovados; - IP/DNS público correto; - regra TCP 8080 no Security
Group; - aplicação escutando em `0.0.0.0:8080`, não somente em
`localhost`; - logs no terminal da EC2; - firewall do sistema, se
configurado.

**Não deixe a porta 8080 aberta para a internet depois do laboratório.**
Em uma etapa posterior, usaremos ALB e/ou proxy reverso.

## Parte F --- Executar como serviço (opcional, mas recomendado)

Para que a aplicação continue executando após sair da sessão SSH, crie
um serviço systemd.

Na EC2:

``` bash
sudo tee /etc/systemd/system/hello-aws.service > /dev/null <<'EOF'
[Unit]
Description=Hello AWS .NET API
After=network.target

[Service]
WorkingDirectory=/home/ec2-user/hello-aws-publish
ExecStart=/usr/bin/dotnet /home/ec2-user/hello-aws-publish/HelloAws.dll --urls http://0.0.0.0:8080
Restart=always
RestartSec=5
User=ec2-user
Environment=ASPNETCORE_ENVIRONMENT=Production

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now hello-aws
sudo systemctl status hello-aws
```

Consulte logs:

``` bash
sudo journalctl -u hello-aws -f
```

Se o caminho do executável `dotnet` for diferente, descubra com
`which dotnet` e ajuste `ExecStart`.

## Parte G --- Criar e anexar um volume EBS adicional

1.  No Console EC2, abra **Elastic Block Store \> Volumes**.
2.  Crie um volume pequeno, por exemplo 1--2 GiB se o tipo e a região
    permitirem.
3.  Escolha a **mesma Availability Zone** da instância EC2.
4.  Use um tipo de volume econômico, como gp3, conferindo tamanho mínimo
    e preço.
5.  Depois de criado, selecione o volume e escolha **Actions \> Attach
    volume**.
6.  Selecione a instância `lab-aws-ec2-hello`.
7.  Conecte-se à EC2 e identifique o dispositivo:

``` bash
lsblk
```

Em Nitro, o nome exibido no Console pode diferir do nome visto pelo
Linux. Use `lsblk` para identificar o disco novo pelo tamanho e confirme
cuidadosamente antes de formatar.

**Atenção:** os comandos seguintes apagam o conteúdo do dispositivo
escolhido. Execute somente no volume novo e vazio, nunca no disco raiz.

Exemplo, se o disco novo for `/dev/nvme1n1`:

``` bash
sudo mkfs -t xfs /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -h
```

Teste gravação:

``` bash
echo "Persistência EBS - $(date -Is)" | sudo tee /data/teste.txt
cat /data/teste.txt
```

Para persistir a montagem após reinicialização, obtenha o UUID:

``` bash
sudo blkid /dev/nvme1n1
```

Edite `/etc/fstab` usando o UUID real:

``` text
UUID=UUID_REAL  /data  xfs  defaults,nofail  0  2
```

Valide antes de reiniciar:

``` bash
sudo mount -a
findmnt /data
```

Depois reinicie a instância e confirme que `/data/teste.txt` continua
disponível.

## Critérios de conclusão

-   [ ] API executando localmente.
-   [ ] EC2 criada e acessível por SSH.
-   [ ] Chave privada protegida com `chmod 400`.
-   [ ] Código transferido por SCP.
-   [ ] API publicada e acessível.
-   [ ] Volume EBS adicional anexado, formatado e montado.
-   [ ] Arquivo no volume sobreviveu à reinicialização.
-   [ ] Você sabe diferenciar o volume raiz do volume adicional.

## Conceitos para revisar

AMI, EC2, instance type, Key Pair, SSH, SCP, Security Group, VPC, subnet
pública, Internet Gateway, IP público, EBS, Availability Zone, gp3,
montagem de disco e systemd.

## Limpeza obrigatória

1.  Pare a aplicação.
2.  Remova a regra pública TCP 8080 do Security Group.
3.  Termine a instância EC2 quando não precisar mais dela.
4.  Confira o comportamento de exclusão do volume raiz e dos volumes
    adicionais. Volumes EBS podem permanecer e continuar cobrando.
5.  Exclua o volume adicional se não for reutilizá-lo.
6.  Confira se snapshots, Elastic IPs ou outros recursos foram criados.
7.  Confirme no EC2 Console que não há volumes esquecidos.

------------------------------------------------------------------------

# Laboratório 02 --- Amazon RDS MySQL privado

**Duração estimada:** 60--90 minutos.

## Objetivo

Provisionar um banco gerenciado e permitir que somente a EC2 acesse a
porta do MySQL.

## Passo a passo

1.  Crie ou inicie uma EC2 na VPC que será usada pelo exercício.
2.  No RDS, escolha **Databases \> Create database**.
3.  Engine: MySQL. Use uma versão disponível e compatível com o driver
    da aplicação.
4.  Escolha Standard create para visualizar as opções.
5.  Para exercício econômico, escolha uma configuração Single-AZ e
    pequena, se disponível. Não habilite Multi-AZ neste laboratório.
6.  Configure identificador, usuário administrativo e senha forte. Não
    coloque a senha no Git nem em texto de documentação.
7.  Escolha armazenamento pequeno e revise a opção de autoscaling de
    storage.
8.  Em Connectivity:
    -   mesma VPC da EC2;
    -   Public access: **No**;
    -   DB subnet group cobrindo pelo menos duas Availability Zones;
    -   Security Group do RDS permitindo TCP 3306 como origem **o
        Security Group da EC2**, não `0.0.0.0/0`.
9.  Crie o banco e aguarde o status `Available`.
10. Anote o endpoint DNS do RDS, não o IP.
11. Conecte-se à EC2 e instale um cliente MySQL compatível, se
    necessário.
12. Teste a conectividade:

``` bash
mysql -h ENDPOINT_RDS -P 3306 -u USUARIO -p
```

13. Crie um database e uma tabela de teste:

``` sql
CREATE DATABASE helloaws;
USE helloaws;

CREATE TABLE messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    content VARCHAR(200) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO messages (content) VALUES ('Olá, RDS!');
SELECT * FROM messages;
```

14. Configure a aplicação para usar o endpoint e credenciais de forma
    segura. Para um exercício inicial, use variáveis de ambiente e não
    comite segredos. Em um exercício posterior, use Secrets Manager.
15. Faça INSERT e SELECT pela API.

## Validação

-   [ ] RDS em `Available`.
-   [ ] Public access desabilitado.
-   [ ] Porta 3306 liberada somente para o SG da EC2.
-   [ ] EC2 conecta ao RDS.
-   [ ] API persiste e consulta registros.

## Perguntas de revisão

1.  Qual a diferença entre RDS e instalar MySQL na EC2?
2.  O que é DB subnet group?
3.  O que Multi-AZ resolve? É igual a read replica?
4.  Por que usar o endpoint DNS em vez de fixar o IP?

## Limpeza

Exclua a instância RDS ao terminar. Decida conscientemente se precisa de
snapshot final: snapshots podem gerar armazenamento cobrado. Verifique
backups automáticos, snapshots manuais, Security Groups e volumes
relacionados.

------------------------------------------------------------------------

# Laboratório 03 --- Amazon S3: upload, download e versionamento

**Duração estimada:** 45--60 minutos.

## Objetivo

Armazenar arquivos como objetos no S3, sem depender do disco da EC2.

## Passo a passo

1.  Abra S3 e crie um bucket com nome globalmente único, por exemplo
    `lab-aws-hello-<sufixo-unico>`.
2.  Escolha a região usada nos laboratórios.
3.  Mantenha **Block all public access** habilitado.
4.  Habilite Bucket Versioning.
5.  Mantenha criptografia padrão habilitada (SSE-S3 neste exercício
    inicial).
6.  Crie uma IAM Role para EC2 com uma policy restrita ao bucket e
    prefixo do laboratório.
7.  Associe a role à EC2 por meio de um Instance Profile.
8.  Instale/configure AWS CLI se necessário e valide a identidade:

``` bash
aws sts get-caller-identity
```

9.  Faça upload de um arquivo de teste:

``` bash
aws s3 cp ./arquivo.txt s3://NOME_DO_BUCKET/lab/arquivo.txt
```

10. Liste os objetos:

``` bash
aws s3 ls s3://NOME_DO_BUCKET/lab/
```

11. Baixe o arquivo:

``` bash
aws s3 cp s3://NOME_DO_BUCKET/lab/arquivo.txt ./baixado.txt
```

12. Altere o arquivo local e envie novamente para o mesmo caminho.
13. No Console, abra o objeto e examine suas versões.
14. Faça download de uma versão anterior.
15. Observe que excluir um objeto versionado pode criar um delete marker
    em vez de apagar imediatamente todas as versões.

## Validação

-   [ ] Bucket privado.
-   [ ] Versionamento habilitado.
-   [ ] Role EC2 consegue acessar o prefixo permitido.
-   [ ] Upload e download funcionam.
-   [ ] Versões anteriores podem ser identificadas.

## Perguntas de revisão

1.  Qual a diferença entre S3 e EBS?
2.  Qual a diferença entre bucket e object?
3.  O que é um ARN?
4.  Por que uma aplicação EC2 deve usar IAM Role em vez de access key
    fixa?
5.  O que é lifecycle policy?

## Limpeza

Exclua todas as versões e delete markers se for remover o bucket. Um
bucket versionado não fica vazio apenas com a exclusão da versão atual.
Confira objetos e versões antes de excluir.

------------------------------------------------------------------------

# Laboratório 04 --- SNS e SQS: mensageria assíncrona

**Duração estimada:** 60--90 minutos.

## Objetivo

Desacoplar a API do processamento. A API publica um evento; um
consumidor processa a mensagem posteriormente.

## Fluxo

``` text
API -> SNS Topic -> SQS Queue -> Worker/Consumer
                              -> DLQ (mensagens não processadas)
```

## Passo a passo

1.  No SQS, crie uma fila Standard chamada `lab-aws-hello-dlq`.
2.  Crie outra fila Standard chamada `lab-aws-hello-queue`.
3.  Na fila principal, configure Redrive policy apontando para a DLQ e
    um limite de recebimentos pequeno para o teste.
4.  No SNS, crie um tópico Standard `lab-aws-hello-topic`.
5.  Crie uma subscription do tipo SQS para a fila principal.
6.  Confirme que a subscription foi criada/confirmada.
7.  Verifique a policy da fila: ela deve permitir `sqs:SendMessage` ao
    serviço SNS, restringindo o `aws:SourceArn` ao tópico criado.
8.  Publique uma mensagem de teste no tópico SNS.
9.  Abra a fila SQS e use Poll for messages.
10. Inspecione o corpo da mensagem.
11. Exclua a mensagem depois de processá-la.
12. Observe o Visibility Timeout: enquanto a mensagem está invisível,
    outro consumidor não deve recebê-la normalmente.
13. Faça um teste controlado de falha: receba uma mensagem repetidamente
    sem excluí-la até atingir o limite de redrive. Verifique sua chegada
    à DLQ.
14. Documente por que consumidores precisam ser idempotentes: uma
    mensagem pode ser entregue mais de uma vez.

## Validação

-   [ ] Tópico SNS criado.
-   [ ] Fila SQS inscrita.
-   [ ] Mensagem publicada no SNS chegou à SQS.
-   [ ] Mensagem processada e excluída.
-   [ ] Teste de Visibility Timeout compreendido.
-   [ ] Mensagem de teste encaminhada à DLQ.

## Perguntas de revisão

1.  Quando escolher SNS e quando escolher SQS?
2.  O que é fan-out?
3.  O que é long polling?
4.  O que significa entrega pelo menos uma vez?
5.  Para que serve uma DLQ?
6.  Por que o consumidor deve ser idempotente?

## Limpeza

Exclua subscription, tópico, fila principal e DLQ se não forem
reutilizados. Verifique se não há mensagens retidas.

------------------------------------------------------------------------

# Laboratório 05 --- CloudWatch: logs, métricas, dashboard e alarmes

**Duração estimada:** 45--60 minutos.

## Objetivo

Observar a saúde da infraestrutura e da aplicação, e reagir a uma
condição anormal.

## Passo a passo

1.  Abra CloudWatch na mesma região.
2.  Explore Metrics e localize métricas de EC2, como CPUUtilization.
3.  Crie um Log Group chamado `/lab-aws/hello-aws`.
4.  Defina uma retenção curta para os logs do laboratório.
5.  Crie uma IAM Role para EC2 com permissões necessárias para o
    CloudWatch Agent publicar logs/métricas.
6.  Instale o CloudWatch Agent na EC2 usando o pacote/documentação
    apropriados para Amazon Linux 2023.
7.  Configure o agente para enviar logs da aplicação e, se desejado,
    métricas do sistema operacional.
8.  Inicie o agente e confira o Log Group.
9.  Crie um dashboard `lab-aws-dashboard`.
10. Adicione widget com CPUUtilization da EC2.
11. Crie um alarme para CPU acima de um limite escolhido durante alguns
    períodos.
12. Configure uma ação de notificação usando um tópico SNS e confirme a
    subscription por e-mail.
13. Gere carga controlada e moderada, observando métricas. Não execute
    stress test prolongado.
14. Verifique o estado do alarme e a notificação.

## Validação

-   [ ] Logs chegando ao CloudWatch.
-   [ ] Métrica da EC2 visível.
-   [ ] Dashboard criado.
-   [ ] Alarme criado.
-   [ ] Notificação SNS recebida ou o fluxo de notificação validado.

## Perguntas de revisão

1.  Qual a diferença entre logs e métricas?
2.  O que é namespace?
3.  O que é dimensão?
4.  O que são períodos e thresholds em alarmes?
5.  Métricas básicas de EC2 e métricas detalhadas têm o mesmo
    intervalo/custo?

## Limpeza

Exclua alarmes e dashboards de teste se não forem necessários. Remova o
agente se não for reutilizar a instância. Reduza ou exclua Log Groups de
teste e confira custos de ingestão/armazenamento.

------------------------------------------------------------------------

# Laboratório 06 --- IAM e KMS: criptografia e controle de acesso

**Duração estimada:** 60 minutos.

## Objetivo

Criptografar objetos S3 com uma chave KMS gerenciada pelo cliente e
comparar permissões de acesso.

## Passo a passo

1.  Abra KMS e crie uma Customer managed key simétrica para uso
    criptográfico.
2.  Escolha administradores da chave e usuários/roles que poderão
    usá-la. Separe administração da chave de uso criptográfico quando
    possível.
3.  Observe a Key Policy. KMS usa tanto a política da chave quanto
    políticas IAM aplicáveis.
4.  Crie um bucket S3 de laboratório, mantendo bloqueio de acesso
    público.
5.  Configure Default encryption como SSE-KMS usando a chave criada.
6.  Crie uma IAM Role de teste autorizada a executar as operações S3
    necessárias e usar a chave KMS.
7.  Faça upload de um arquivo.
8.  Confira as propriedades do objeto e a criptografia.
9.  Use uma identidade sem permissão de uso da chave para tentar acessar
    o objeto. Espere `AccessDenied`.
10. Conceda somente as permissões necessárias à identidade autorizada e
    repita o teste.
11. Abra CloudTrail/Event history e procure eventos de uso da chave,
    conforme disponibilidade e configuração da conta.

## Validação

-   [ ] Chave KMS criada.
-   [ ] Bucket configurado com SSE-KMS.
-   [ ] Upload autorizado funciona.
-   [ ] Identidade sem permissão não consegue usar a chave.
-   [ ] Você consegue explicar Key Policy versus IAM Policy.

## Perguntas de revisão

1.  Qual a diferença entre SSE-S3 e SSE-KMS?
2.  O que é Customer managed key?
3.  O que é envelope encryption?
4.  Qual a diferença entre permissão para administrar uma chave e
    permissão para usá-la?
5.  O que acontece se a chave KMS for desabilitada ou agendada para
    exclusão?

## Limpeza

Remova objetos e versões do bucket. Desassocie políticas de teste. Se
não precisar mais da chave, agende a exclusão conforme as regras do KMS
e o período de espera aplicável. Uma chave KMS pode gerar custo enquanto
existir.

------------------------------------------------------------------------

# Laboratório 07 --- ALB e Auto Scaling Group

**Duração estimada:** 90--120 minutos.

## Objetivo

Distribuir requisições entre instâncias EC2 e permitir que o grupo
aumente ou reduza sua capacidade.

## Arquitetura

``` text
Internet
   |
Application Load Balancer (subnets públicas em 2 AZs)
   |
Target Group (HTTP :8080, health check /health)
   |
Auto Scaling Group
   |-- EC2 A (AZ 1)
   |-- EC2 B (AZ 2)
   |-- EC2 adicional sob demanda
```

## Pré-requisitos

-   VPC com pelo menos duas Availability Zones.
-   Duas subnets públicas para o ALB.
-   Subnets adequadas para as instâncias do ASG.
-   Aplicação que inicia automaticamente e responde em `/health`.
-   IAM Instance Profile se a aplicação precisar acessar AWS.
-   Planejamento de custos: ALB e instâncias podem gerar cobrança
    enquanto provisionados.

## Passo a passo

1.  Prepare uma AMI ou use uma configuração de inicialização
    automatizada (User Data) que instale o runtime e disponibilize a
    aplicação.
2.  Crie um Security Group para o ALB permitindo HTTP 80 da internet.
3.  Crie um Security Group para as instâncias permitindo TCP 8080
    **somente a partir do Security Group do ALB**.
4.  Crie um Target Group para instâncias, protocolo HTTP, porta 8080,
    health check `/health`.
5.  Crie um Application Load Balancer internet-facing em pelo menos duas
    subnets públicas de AZs distintas.
6.  Crie listener HTTP 80 encaminhando ao Target Group.
7.  Crie um Launch Template:
    -   AMI Amazon Linux 2023;
    -   tipo pequeno e adequado ao orçamento;
    -   Security Group das instâncias;
    -   IAM Instance Profile se necessário;
    -   User Data para instalar e iniciar a aplicação.
8.  Crie um Auto Scaling Group usando o Launch Template.
9.  Selecione pelo menos duas AZs/subnets apropriadas.
10. Defina capacidade mínima 1, desejada 2 e máxima 3 para o exercício,
    se o orçamento permitir.
11. Associe o Target Group ao ASG.
12. Configure health checks do EC2 e do ELB.
13. Acesse o DNS do ALB e teste `/`, `/health` e `/info`.
14. Configure uma política de scaling baseada em CPU ou outra métrica
    adequada.
15. Observe instâncias no ASG e targets saudáveis no Target Group.
16. Simule uma falha de forma controlada terminando uma instância de
    teste e observe a substituição.
17. Não mantenha o laboratório ativo depois da validação.

## Validação

-   [ ] ALB em duas AZs.
-   [ ] Target Group com targets saudáveis.
-   [ ] API acessível pelo DNS do ALB.
-   [ ] Instâncias sem acesso HTTP público direto.
-   [ ] ASG mantém capacidade desejada.
-   [ ] Substituição de instância validada.

## Perguntas de revisão

1.  Qual a diferença entre ALB e Auto Scaling?
2.  O que é Target Group?
3.  O que é health check?
4.  Qual a diferença entre desired, minimum e maximum capacity?
5.  Por que as instâncias podem ficar em subnets privadas?
6.  Por que o Security Group das instâncias deve aceitar tráfego somente
    do ALB?

## Limpeza

Exclua o Auto Scaling Group (ou reduza capacidade para zero antes de
excluí-lo), Load Balancer, Target Group e Launch Template se não forem
reutilizados. Verifique instâncias, volumes EBS, snapshots, endereços IP
e regras de Security Groups.

------------------------------------------------------------------------

# Laboratório 08 --- Integração e revisão de arquitetura

**Duração estimada:** 2--3 horas, divididas em sessões.

## Objetivo

Desenhar e explicar uma arquitetura integrada, sem adicionar
funcionalidades desnecessárias.

## Arquitetura-alvo

``` text
Usuário
  |
ALB
  |
Auto Scaling Group / EC2
  |             \
  |              -> S3 (arquivos)
  |
  +-> RDS MySQL (privado)
  |
  +-> SNS -> SQS -> consumidor
  |
  +-> CloudWatch (logs/métricas/alarmes)

IAM Roles: permissões das aplicações
KMS: criptografia de dados selecionados
```

## Tarefas

1.  Desenhe a arquitetura com VPC, subnets, AZs, ALB, EC2/ASG, RDS, S3,
    SNS, SQS, CloudWatch, IAM e KMS.
2.  Marque quais componentes são públicos e quais são privados.
3.  Explique o caminho de uma requisição HTTP.
4.  Explique o caminho de uma mensagem assíncrona.
5.  Explique como a aplicação acessa S3 sem credenciais fixas.
6.  Explique como o banco fica protegido de acesso público.
7.  Explique como uma instância é substituída.
8.  Identifique pontos únicos de falha.
9.  Identifique os serviços com maior potencial de custo.
10. Faça uma lista de recursos que precisam ser removidos após um
    laboratório.

## Entrega

Um arquivo `arquitetura.md` com: - diagrama; - serviços utilizados; -
justificativa de cada serviço; - controles de segurança; - estratégia de
disponibilidade; - estratégia de monitoramento; - estimativa/consulta de
custos; - procedimento de limpeza.

------------------------------------------------------------------------

# Checklist geral de encerramento

Antes de encerrar qualquer sessão de laboratório:

-   [ ] Pare ou termine instâncias que não serão utilizadas.
-   [ ] Exclua volumes EBS não necessários.
-   [ ] Confira snapshots.
-   [ ] Exclua bancos RDS de teste.
-   [ ] Confira Load Balancers e NAT Gateways.
-   [ ] Confira endereços IPv4 públicos/Elastic IPs.
-   [ ] Confira buckets e versões S3.
-   [ ] Confira chaves KMS que não serão reutilizadas.
-   [ ] Confira logs e métricas com retenção/cobrança.
-   [ ] Confira recursos em todas as regiões em que trabalhou.
-   [ ] Revise Bills e Cost Explorer.

# Glossário mínimo

  -----------------------------------------------------------------------
  Termo                               Significado
  ----------------------------------- -----------------------------------
  Region                              Região geográfica AWS

  Availability Zone (AZ)              Zona isolada dentro de uma região

  VPC                                 Rede virtual isolada

  Subnet                              Segmento de rede dentro de uma AZ

  Internet Gateway                    Permite conectividade entre VPC e
                                      internet conforme rotas e regras

  Route Table                         Define para onde o tráfego de rede
                                      é encaminhado

  Security Group                      Firewall stateful associado a
                                      recursos

  NACL                                Controle de tráfego stateless em
                                      nível de subnet

  AMI                                 Imagem usada para lançar instâncias
                                      EC2

  EC2                                 Computação em máquinas virtuais

  EBS                                 Armazenamento em bloco para EC2

  S3                                  Armazenamento de objetos

  RDS                                 Banco de dados relacional
                                      gerenciado

  IAM Role                            Identidade assumível por serviço ou
                                      principal autorizado

  SNS                                 Serviço de publicação e assinatura
                                      de mensagens

  SQS                                 Fila de mensagens

  DLQ                                 Fila para mensagens que não foram
                                      processadas com sucesso

  CloudWatch                          Métricas, logs, alarmes e
                                      dashboards

  KMS                                 Serviço de gerenciamento de chaves
                                      criptográficas

  ALB                                 Balanceador de carga de camada 7

  ASG                                 Grupo de Auto Scaling de instâncias
                                      EC2
  -----------------------------------------------------------------------

# Documentação oficial para consulta

Use a documentação oficial como referência principal, especialmente
quando os menus e opções do Console mudarem.

-   [AWS Free Tier](https://aws.amazon.com/free/)
-   [AWS
    Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
-   [Conectar a uma instância EC2 Linux por
    SSH](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html)
-   [Transferir arquivos para EC2 usando
    SCP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/linux-file-transfer-scp.html)
-   [Amazon Linux 2023 ---
    .NET](https://docs.aws.amazon.com/linux/al2023/ug/dotnet.html)
-   [Criar
    RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.html)
-   [RDS MySQL --- criar e
    conectar](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html)
-   [Documentação Amazon
    S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
-   [Documentação Amazon
    SNS](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
-   [Documentação Amazon
    SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
-   [CloudWatch
    Agent](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
-   [AWS
    KMS](https://docs.aws.amazon.com/kms/latest/developerguide/overview.html)
-   [Tutorial Auto Scaling com Load
    Balancer](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html)

------------------------------------------------------------------------

## Registro de execução

Use esta tabela para acompanhar seu progresso.

  Laboratório               Status         Data   Observações
  ------------------------- -------------- ------ -------------
  00 --- Preparação         Não iniciado          
  01 --- EC2/EBS/Deploy     Não iniciado          
  02 --- RDS MySQL          Não iniciado          
  03 --- S3                 Não iniciado          
  04 --- SNS/SQS            Não iniciado          
  05 --- CloudWatch         Não iniciado          
  06 --- IAM/KMS            Não iniciado          
  07 --- ALB/Auto Scaling   Não iniciado          
  08 --- Integração         Não iniciado          

**Regra de conclusão:** marque um laboratório como concluído somente
depois de validar os critérios e executar a limpeza dos recursos que não
serão reutilizados.
