---
tags:
  - aws
  - iam
  - seguranca
  - arquitetura
  - obsidian
aliases:
  - IAM - Identity and Access Management
  - AWS IAM
---

# AWS IAM — Identity and Access Management

> [!abstract] Objetivo da nota
> Compreender como o **AWS IAM** gerencia autenticação e autorização na AWS, diferenciando *principals*, credenciais de acesso, políticas baseadas em ARN e federação de identidades.

## 1. Visão geral e escopo

O **IAM** é o serviço de controle de acesso aos recursos da AWS. Ele concede ou nega **autenticação** e **autorização** específicas da infraestrutura AWS — **não** deve ser confundido com a autenticação/autorização interna da sua aplicação.

> [!tip] Atenção para a prova
> O IAM controla quem pode acessar o quê na AWS (API, console, recursos). O gerenciamento de usuários finais da sua aplicação costuma pertencer à lógica da própria aplicação ou a serviços específicos de identidade de aplicação.

---

## 2. Principals e credenciais de acesso

**Principals** são as entidades ou identidades que fazem requisições para a AWS e recebem permissões. Na visão prática de estudo, destacam-se os seguintes tipos de identidade e acesso:

| Tipo | Descrição | Uso e características |
| :--- | :--- | :--- |
| **Root user** | Conta raiz criada junto com a conta AWS | Possui acesso irrestrito e permanente a tudo. Deve ser protegido com MFA e evitado no dia a dia. |
| **IAM User** | Identidade permanente com credenciais próprias | Indicado para pessoas ou sistemas com acesso contínuo. Permissões devem seguir o princípio do menor privilégio. |
| **IAM Roles / Credenciais temporárias** | Identidade assumida com tokens de curta duração | Ideal para conceder acesso temporário e seguro (ex.: leitura no S3 por poucas horas ou acesso de serviços AWS sem chaves fixas). |

> [!info] Nota técnica sobre Roles e Principals
> Na documentação oficial da AWS, *roles* também atuam como *principals* quando assumidas (por exemplo, por um serviço AWS, uma instância EC2, outro usuário ou um provedor federado), gerando credenciais temporárias em vez de chaves estáticas de longo prazo.

### Formas de autenticação

As principais formas de autenticar na AWS incluem:

1. **Usuário e senha (`User + Password`):** usado principalmente para login no Console de Gerenciamento da AWS (comum no *root user* e em *IAM users* humanos).
2. **Access Key (`Access Key ID` + `Secret Access Key`):** credenciais de longo prazo usadas por programas, SDKs e CLI para autenticar chamadas de API.
3. **Credenciais temporárias (`Access Key ID` + `Secret Access Key` + `Session Token`):** geradas via **AWS STS** (*Security Token Service*) ao assumir uma *role* ou sessão temporária — mais seguras por expirarem automaticamente.

---

## 3. Políticas de autorização (Policies)

As políticas de permissão na AWS seguem uma estrutura JSON baseada em elementos centrais, entre os quais se destacam:

- **Effect:** define se a regra **permite** (`Allow`) ou **nega** (`Deny`) o acesso. *(Nota: um `Deny` explícito sobrepõe um `Allow`).*
- **Service:** indica a qual serviço AWS a permissão se aplica (ex.: `s3`, `ec2`, `iam`).
- **Resource:** especifica o recurso exato da AWS afetado por meio de um **ARN** (*Amazon Resource Name*).

### Formato de um ARN

Embora varie levemente conforme o serviço, o formato geral de um ARN segue o padrão:

```text
arn:aws:service:region:account-id:[resourcetype:]resource
```

---
tags:
  - aws
  - iam
  - seguranca
  - resumo
  - exame
---

# IAM — Conceitos importantes para o exame e questões de revisão

## Conceitos importantes para o exame

* **Principals do IAM:** As três entidades que autenticam e interagem com recursos AWS são:
  * **Root user:** associado diretamente à conta AWS e não pode ser restringido de nenhuma forma.
  * **IAM users:** identidades persistentes controladas pelo IAM.
  * **Roles:** permitem que pessoas ou processos atuem temporariamente com outra identidade por meio de um *temporary security token* (token de segurança temporário) com prazo de expiração.
* **Autenticação de principals:**
  * **Console de gerenciamento AWS:** combinação de usuário e senha (*root user* ou *IAM user*).
  * **Chamadas de API via programa:** *access key* em duas partes (*Access Key ID* e *Secret Access Key*) para *root user* ou *IAM user*.
  * **Token de segurança temporário:** *access key* + *session token* exclusivo daquele token temporário.
* **Estrutura de uma política (Policy):** Documento em formato **JSON** que define uma ou mais permissões. Cada permissão contém *effect*, *service*, *action* e *resource*, podendo incluir uma ou mais *conditions*. A AWS oferece políticas prontas chamadas *managed policies*.
* **Associação de políticas:** Um *principal* autenticado pode ter de zero a várias políticas. Em *IAM users*, podem ser anexadas diretamente ao usuário ou a um *IAM group* do qual ele faz parte. Tokens temporários recebem permissões ao assumir uma *IAM role*.
* **MFA (Multi-Factor Authentication):** Reforça a segurança combinando senha (*algo que você sabe*) com um código rotativo OTP de dispositivo físico (como *Gemalto*) ou aplicativo MFA virtual (*algo que você tem*).
* **Rotação de chaves (*Key rotation*):** Chaves de acesso devem ser rotacionadas periodicamente. A AWS permite duas chaves ativas simultaneamente para facilitar a transição segura:
  1. Gerar uma nova *access key*.
  2. Configurar a aplicação para usar a nova chave e testar.
  3. Desativar a chave original e testar.
  4. Excluir a chave original e testar novamente.
* **Roles e Federação:** *Roles* são conjuntos pré-empacotados de permissões sem credenciais fixas. Instâncias EC2 associadas a uma *IAM role* obtêm tokens temporários automaticamente via SDK sem armazenar credenciais na instância. Na **federação**, um provedor de identidade externo (*IdP*, como **SAML** ou **OIDC**) é integrado ao IAM, mapeado a uma *role* e retorna um token temporário.
* **Resolução de permissões conflitantes:**
  * Se uma ação em um recurso não for explicitamente permitida (`Allow`), ela é **negada** (`Deny`) por padrão.
  * Se houver conflito entre políticas (um `Allow` e um `Deny` para a mesma ação/recurso — comum quando uma política abre uma frota inteira de EC2 e outra bloqueia uma instância específica), prevalece o **Deny**.

---

## Perguntas importantes

1. **Quais dos métodos a seguir permitem que uma aplicação usando o AWS SDK seja autenticada como um *principal* para acessar serviços da AWS Cloud? (Escolha 2 respostas)**
   - A. Criar um usuário IAM e armazenar o nome de usuário e a senha na configuração da aplicação.
   - B. Criar um usuário IAM e armazenar as duas partes da *access key* na configuração da aplicação.
   - C. Executar a aplicação em uma instância Amazon EC2 com uma *IAM role* atribuída.
   - D. Fazer todas as chamadas de API por uma conexão SSL.

2. **Quais dos itens a seguir são encontrados em uma política IAM? (Escolha 2 respostas)**
   - A. *Service Name*
   - B. *Region*
   - C. *Action*
   - D. *Password*

3. **O administrador da sua conta AWS deixou a empresa hoje. Ele tinha acesso ao *root user* e a uma conta pessoal de administrador IAM, com as quais criou outras contas e chaves IAM. O que você deve fazer hoje para proteger a infraestrutura AWS? (Escolha 4 respostas)**
   - A. Alterar a senha e adicionar MFA ao *root user*.
   - B. Aplicar uma restrição de IP no *root user*.
   - C. Rotacionar chaves e alterar senhas de contas IAM.
   - D. Excluir todas as contas IAM.
   - E. Excluir a conta pessoal de administrador IAM do ex-funcionário.
   - F. Relançar todas as instâncias Amazon EC2 com novas *roles*.

4. **Quais das ações a seguir podem ser autorizadas pelo IAM? (Escolha 2 respostas)**
   - A. Instalar o ASP.NET em um Windows Server.
   - B. Iniciar uma instância Amazon Linux EC2.
   - C. Consultar um banco de dados Oracle.
   - D. Adicionar uma mensagem a uma fila do Amazon SQS.

5. **Quais dos itens a seguir são recursos de segurança do IAM? (Escolha 2 respostas)**
   - A. *Password policies* (políticas de senha)
   - B. Índices secundários globais do Amazon DynamoDB
   - C. MFA
   - D. *Consolidated Billing*

6. **Quais são os benefícios de usar *roles* do Amazon EC2? (Escolha 2 respostas)**
   - A. Nenhuma política é necessária.
   - B. Credenciais não precisam ser armazenadas na instância Amazon EC2.
   - C. A rotação de chaves não é necessária.
   - D. A integração com o Active Directory é automática.

7. **Quais dos itens a seguir são baseados em *temporary security tokens*? (Escolha 2 respostas)**
   - A. *Amazon EC2 roles*
   - B. MFA
   - C. *Root user*
   - D. *Federation*

8. **Sua equipe de segurança está preocupada com a vulnerabilidade das contas de administrador IAM. Quais medidas podem ser tomadas para proteger essas contas? (Escolha 3 respostas)**
   - A. Adicionar autenticação multifator (MFA) às contas.
   - B. Limitar *logins* a um estado específico dos EUA.
   - C. Implementar uma política de senha na conta AWS.
   - D. Aplicar uma condição de endereço IP de origem na política que só concede permissões quando o usuário está na rede corporativa.
   - E. Adicionar um teste CAPTCHA às contas.

9. **Você quer dar aos integrantes da equipe de rede permissão total para manipular instâncias Amazon EC2. O que atinge esse objetivo? (Escolha 2 respostas)**
   - A. Criar uma nova política permitindo ações `EC2:*` e nomeá-la `NetworkTeam`.
   - B. Atribuir a política gerenciada `EC2FullAccess` a um grupo chamado `NetworkTeam` e adicionar as contas de usuário IAM dos membros da equipe a esse grupo.
   - C. Criar uma nova política que concede ações `EC2:*` em todos os recursos e atribuí-la individualmente a cada usuário IAM da equipe de rede.
   - D. Criar um grupo IAM `NetworkTeam` e fazer cada membro entrar no Console AWS usando o usuário/senha do grupo.

10. **Qual é o formato de uma política IAM?**
    - A. XML
    - B. Pares chave/valor
    - C. JSON
    - D. Texto delimitado por tabulação

> [!question]- Gabarito e justificativas (clique para expandir)
> 1. **B e C** — Aplicações com AWS SDK autenticam usando uma *access key* (duas partes) ou rodando em EC2 com *IAM role* (que fornece credenciais temporárias automaticamente). Senha de console não autentica SDK e SSL apenas criptografa o transporte.
> 2. **A e C** — Políticas IAM contêm nome de serviço (*service*), *action*, *effect*, *resource* e opcionalmente *conditions*. Região e senha não fazem parte da estrutura de permissão da política.
> 3. **A, C, E e F** — Trocar senha e ativar MFA no *root user*, rotacionar chaves/senhas IAM, remover a conta do ex-administrador e recriar/relançar instâncias com novas *roles* protegem o ambiente. Não há restrição de IP nativa no *root user*, e apagar *todas* as contas IAM interromperia operações legítimas.
> 4. **B e D** — Iniciar uma instância EC2 e publicar mensagem no SQS são chamadas de API/ações de recursos AWS autorizadas pelo IAM. Instalar ASP.NET ou consultar um banco Oracle ocorre dentro do sistema operacional/aplicação/banco, fora do controle de autorização do IAM.
> 5. **A e C** — *Password policies* e **MFA** são recursos nativos de segurança do IAM.
> 6. **B e C** — Com *EC2 roles*, credenciais temporárias são fornecidas automaticamente sem ficar gravadas na instância, eliminando a necessidade de gerenciar rotação manual de chaves estáticas.
> 7. **A e D** — *Amazon EC2 roles* e **Federation** utilizam credenciais temporárias geradas com tokens de sessão.
> 8. **A, C e D** — Ativar **MFA**, aplicar **política de senha** e restringir por **IP de origem** na política são controles válidos.
> 9. **B e C** — A abordagem recomendada é anexar a política gerenciada `EC2FullAccess` ao grupo `NetworkTeam` com os usuários nele (B), ou associar diretamente a política `EC2:*` em todos os recursos a cada usuário (C). Um grupo IAM não possui login próprio de usuário/senha.
> 10. **C** — Políticas IAM são escritas no formato **JSON**.