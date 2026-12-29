---
tags:
- aws
- compliance
- governance
- shared-responsibility
- risk-management
- certifications
- obsidian
aliases:
- Risco, Conformidade e Controles de TI na AWS
- Governança e Certificações AWS
---

# Risco, Conformidade e Controles de TI na AWS

> [!abstract] Objetivo do capítulo
> Consolidar como a AWS comunica seu ambiente de **segurança e controles**, como o **Modelo de Responsabilidade Compartilhada** se estende à **governança e aos controles de TI**, quais são os pilares de **gestão de riscos** e as principais **certificações e atestados** para revisão e prova.

---

## 1. Comunicação, Controles de TI e Governança

A AWS comunica práticas de segurança e controles por três vias principais:

- **Certificações e atestados independentes:** conquistas de conformidade com *frameworks* de terceiros.
- **Publicações públicas:** informações em *site*, *whitepapers* e *blogs*.
- **Entrega direta de documentação:** certificados, relatórios e evidências (em alguns casos, sob *NDA*).

### Responsabilidade Compartilhada em Controles de TI

- **Infraestrutura vs. cargas:** a AWS gerencia controles da infraestrutura física; o cliente gerencia controles do sistema operacional convidado para cima (conforme o serviço).
- **Governança é do cliente:** manter governança adequada sobre todo o ambiente de controles de TI continua sendo responsabilidade do cliente, em cenários *on-premises*, na nuvem ou híbridos.
- **Dois formatos de informação de controle:** definição específica de controles e conformidade geral com padrões de controle.

---

## 2. Gestão de Riscos, Ambiente de Controle e Certificações

### Pilares do Programa de Risco e Conformidade

- **Áreas centrais:** gestão de riscos (*risk management*), ambiente de controle (*control environment*) e segurança da informação (*information security*).
- **Revisão proativa:** a AWS mantém plano de negócios para identificar e mitigar riscos, reavaliado pela liderança **ao menos duas vezes por ano**.
- **Ambiente além da tecnologia:** abrange **pessoas**, **processos** e **tecnologia** (políticas, fluxos e atividades de controle).

### Certificações, Padrões e Atestados Citados

| Categoria / Sigla | Finalidade resumida no capítulo |
| :--- | :--- |
| **FedRAMP / FISMA e DIACAP** | Requisitos e autorizações governamentais/federais (EUA) |
| **FIPS 140-2** | Padrão criptográfico para módulos de segurança |
| **HIPAA** | Proteção de dados de saúde |
| **ISO 9001 / ISO 27001** | Gestão da qualidade e gestão de segurança da informação |
| **ITAR** | Controles de exportação de defesa |
| **PCI DSS Level 1** | Segurança de dados de cartão de pagamento |
| **SOC 1/ISAE 3402, SOC 2 e SOC 3** | Relatórios de controles financeiros, operacionais e de confiança |

---

## 3. Pontos Essenciais para Prova (*Exam Essentials*)

- **Escopo de conformidade:** mover parte ou todo o ambiente para a AWS não transfere automaticamente a conformidade integral da carga de trabalho; o cliente deve verificar objetivos, controles de terceiros e requisitos específicos.
- **Redes e zonas:** cada *Availability Zone* reúne múltiplos *data centers* independentes com energia e conectividade redundantes.
- **Varreduras e *security groups*:** a AWS varre *endpoints* públicos e notifica responsáveis; a configuração segura dos *security groups* pertence ao cliente.

> [!important] Atenção para a prova
> Auditores de clientes **não** recebem acesso direto aos *data centers* da AWS para inspeção física irrestrita; evidências são fornecidas via certificações, relatórios e *NDA*. Evite também objetivos genéricos desconectados dos requisitos reais da organização.

---

## 6. Questões de revisão — Parte 2 (Risco, Conformidade e Controles de TI)

> [!note] Instruções
> Responda antes de abrir o gabarito. Algumas questões pedem mais de uma alternativa.

1. **A AWS se comunica com clientes sobre segurança e controles por quais mecanismos? (Escolha 3 respostas.)**
  - A. Certificações do setor e atestados independentes de terceiros.
  - B. Publicação de práticas em *site*, *whitepapers* e *blogs*.
  - C. Fornecimento direto de certificados, relatórios e documentação (sob *NDA* quando aplicável).
  - D. Acesso direto de auditores de clientes a *data centers*, infraestrutura e equipe sênior da AWS.

2. **Qual afirmação é verdadeira sobre o *Shared Responsibility Model* da AWS?**
  - A. Limita-se à segurança e não cobre controles de TI.
  - B. Aplica-se apenas a clientes em conformidade com *SOC 1 Type II*.
  - C. Não se limita à segurança; estende-se também aos controles de TI.
  - D. Aplica-se apenas a clientes em conformidade com *ISO 27001*.

3. **De quais formas a AWS fornece informações de controles de TI aos clientes?**
  - A. Por definição específica de controles ou conformidade geral com padrões de controle.
  - B. Por definição específica de controles ou *SAS 70*.
  - C. Por conformidade geral com padrões de controle e *ISO 27001*.
  - D. Por *ISO 27001* e *SOC 1 Type II*.

4. **Quais são relatórios, certificações ou atestados válidos para a AWS? (Escolha 3 respostas.)**
  - A. *SOC 1*.
  - B. *PCI DSS Level 1*.
  - C. *SOC 4*.
  - D. *ISO 27001*.

5. **Qual afirmação é verdadeira?**
  - A. A governança de TI continua sendo responsabilidade do cliente mesmo na AWS.
  - B. A plataforma AWS é *PCI DSS Level 1* e torna aplicações web automaticamente conformes.
  - C. O modelo de responsabilidade compartilhada não envolve governança.
  - D. A AWS não trata gestão de riscos com seriedade.

6. **Qual afirmação é verdadeira sobre risco e conformidade na AWS?**
  - A. Cargas precisam ir inteiras para a AWS para obter conformidade.
  - B. Apenas componentes críticos precisam ir para a AWS.
  - C. Apenas componentes não críticos precisam ir para a AWS.
  - D. Parte ou todo o ambiente pode ir para a AWS, mas a conformidade da carga inteira é responsabilidade do cliente.

7. **Qual afirmação descreve melhor uma *Availability Zone*?**
  - A. Um único *data center* isolado com energia e rede redundantes.
  - B. Múltiplos *data centers* distintos com energia e conectividade redundantes.
  - C. Múltiplas regiões com um único *data center*.
  - D. Múltiplos *data centers* com energia compartilhada e rede redundante.

8. **Sobre varreduras de vulnerabilidades e avaliações de ameaças na AWS, quais afirmações são verdadeiras? (Escolha 2 respostas.)**
  - A. A AWS realiza varreduras regulares de *IPs* de *endpoints* públicos.
  - B. As varreduras da AWS incluem instâncias de clientes.
  - C. A segurança da AWS notifica partes responsáveis para remediar vulnerabilidades.
  - D. Clientes podem executar varreduras a qualquer momento sem aviso prévio.

9. **Qual alternativa descreve melhor a comunicação de risco e conformidade entre clientes e AWS?**
  - A. Ambos comunicam continuamente seus ambientes de controle um ao outro.
  - B. A AWS publica informações online e sob *NDA*; clientes não precisam comunicar configurações como obrigação de divulgação contínua à AWS.
  - C. Clientes comunicam sempre suas configurações; a AWS não divulga práticas.
  - D. Ambos mantêm tudo em sigilo absoluto.

10. **Sobre gestão de riscos, qual afirmação é verdadeira?**
  - A. A AWS não mantém plano de negócios estratégico.
  - B. A AWS tem plano de negócios para riscos e o cliente não precisa do próprio plano.
  - C. A AWS mantém plano de negócios para riscos e o cliente também deve manter o próprio plano de gestão de riscos.
  - D. Nenhuma das partes precisa de plano de gestão de riscos.

11. **O ambiente de controle coletivo da AWS NÃO inclui explicitamente:**
  - A. Pessoas.
  - B. Energia.
  - C. Tecnologia.
  - D. Processos.

12. **Quem é responsável pela configuração de *security groups* na AWS?**
  - A. Responsabilidade conjunta automática entre AWS e cliente.
  - B. Exclusivamente a AWS.
  - C. Nenhuma das partes (configuração automática por heurística).
  - D. A AWS fornece o recurso, mas o cliente é responsável por configurar com segurança.

13. **Qual abordagem NÃO é recomendada para governança e conformidade de TI?**
  - A. Abordagem holística: revisar informações da AWS e demais fontes e documentar requisitos.
  - B. Verificar objetivos e operação efetiva dos controles-chave.
  - C. Implementar objetivos genéricos não alinhados aos requisitos da organização.
  - D. Identificar e documentar controles de terceiros.

> [!question]- Gabarito e comentários (clique para expandir)
> 1. **A, B e C** — Certificações/atestados, publicações e entrega direta (inclusive sob *NDA*) são os canais oficiais; não há acesso irrestrito de auditores aos *data centers*.
> 2. **C** — O modelo abrange tanto segurança quanto controles de TI.
> 3. **A** — Definição específica de controles ou conformidade geral com padrões.
> 4. **A, B e D** — *SOC 1*, *PCI DSS Level 1* e *ISO 27001* (*SOC 4* não existe no padrão).
> 5. **A** — Governança de TI permanece com o cliente.
> 6. **D** — A escopo de migração varia, mas a responsabilidade pela conformidade final da carga é do cliente.
> 7. **B** — Cada *AZ* reúne múltiplos *data centers* isolados com energia e conectividade redundantes.
> 8. **A e C** — Varreduras em *endpoints* públicos e notificação para remediação.
> 9. **B** — Publicação pública/sob *NDA* pela AWS sem exigência de envio contínuo de configurações do cliente.
> 10. **C** — Ambos os lados devem gerenciar riscos em seus respectivos escopos.
> 11. **B** — O ambiente de controle explícito inclui pessoas, processos e tecnologia (não *energia*).
> 12. **D** — Configuração segura de *security groups* é responsabilidade do cliente.
> 13. **C** — Objetivos genéricos desconectados dos requisitos reais não atendem à governança.