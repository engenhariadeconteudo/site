---
tags: [user-stories, backlog, invest, criterios]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 05:

Esta etapa deve ser executada após [[Etapa_04_-_Definindo_a_Visão_do_Produto]] e antes de [[Etapa_06_-_Priorização_do_Backlog]].
Transformar a Visão do Produto (Etapa 04) em **unidades pequenas de valor** que possam ser desenvolvidas, testadas e entregues em uma Sprint. Cada User Story representa uma necessidade real de um usuário específico e orienta o time sobre **o que construir** e **por que**.

---

### O que deve ser feito (checklist da Etapa 05):

#### 1. Identificar Personas ou Perfis de Usuário
- Liste os tipos de usuário que interagem com o produto (ex: cliente, administrador, motorista, gerente).
- Para cada User Story, defina claramente **quem** é o usuário.

#### 2. Escrever as Histórias no Formato Padrão
> **"Como [persona/usuário], eu quero [ação/funcionalidade], para que [benefício/valor]."**

**Exemplo:**  
*"Como cliente registrado, eu quero salvar meus cartões de crédito, para que eu não precise digitar os dados a cada compra."*

#### 3. Adicionar Critérios de Aceite (Acceptance Criteria)
São condições objetivas que a história deve atender para ser considerada **concluída**.  
Use o formato **Dado-Quando-Então** (Gherkin) ou lista de verificação.

**Exemplo para a história acima:**
- Dado que estou logado e na tela de pagamento, quando clico em "Salvar cartão", então o sistema armazena os dados de forma segura.
- Dado que tenho um cartão salvo, quando finalizo uma compra, então o cartão aparece como opção de pagamento sem necessidade de redigitar.
- Dado que quero remover um cartão, quando clico em "Remover", então o cartão é excluído e não aparece mais.

#### 4. Avaliar cada História pelos Critérios INVEST
| Critério | Pergunta a verificar |
|----------|----------------------|
| **I** (Independente) | Essa história pode ser desenvolvida sem depender de outra? |
| **N** (Negociável) | O time pode discutir detalhes com o PO, ou está engessada? |
| **V** (Valiosa) | Entrega valor claro para o usuário ou negócio? |
| **E** (Estimável) | O time consegue estimar o esforço (em horas ou story points)? |
| **S** (Small/Pequena) | Cabe em uma Sprint (idealmente até 2-3 dias/pessoa)? |
| **T** (Testável) | Existem critérios de aceite objetivos? |

#### 5. Priorizar as Histórias (preparação para a Etapa 06)
- Marque quais são essenciais (Must have) para o MVP.
- Separe as que podem vir depois.

#### 6. Revisar com o Product Owner e o Time
- O PO valida se a história representa o que o negócio precisa.
- O time de desenvolvimento valida se é tecnicamente viável e estimável.

---

### Critérios para você saber que a Etapa 05 está bem feito:

- [ ] Cada User Story segue o formato padrão (Como... eu quero... para que...).
- [ ] Cada história tem pelo menos **2 a 5 critérios de aceite** claros e testáveis.
- [ ] As histórias atendem aos critérios INVEST (especialmente I, S, T).
- [ ] Nenhuma história é maior do que 30% da capacidade de uma Sprint (ex: não leva mais de 2-3 dias de trabalho).
- [ ] O Product Owner aprovou as histórias como representativas do valor desejado.
- [ ] O time consegue estimar cada história (ex: usando story points: 1, 2, 3, 5, 8...).

---

### Erros comuns na Etapa 05:

- ❌ **História muito grande** (épico não quebrado): *"Como usuário, quero todo o sistema de pagamentos"*
- ❌ **Sem critérios de aceite** ou critérios vagos: *"funcionar corretamente"*
- ❌ **Formato errado**: *"O sistema deve ter um botão de login"* (não foca no usuário)
- ❌ **Dependência externa não explicitada**: uma história que depende de outra pronta
- ❌ **Sem valor explícito**: falta o "para que" ou o benefício é genérico

---

### Relação com os outros passos:

- **Etapa 04 (Visão)** é desdobrada em várias User Stories.
- **Etapa 06 (Priorização)** usa as histórias para definir o que entra primeiro no backlog.
- **Etapa 07 (Definição de Pronto)** e **Etapa 08 (Definição de Feito)** complementam as histórias com critérios de entrada e saída.
- Durante o **Planejamento da Sprint**, as histórias são quebradas em tarefas técnicas.

---

### Produto (entregável) da Etapa 05:

> **Um conjunto de User Stories (mínimo de 5 para um MVP)** contendo:
> - Título curto
> - Descrição no formato padrão
> - Critérios de aceite (mínimo 2)
> - Estimativa inicial (se possível)
> - Identificação da persona

---

### Exemplo prático completo (para o app de entregas):

| Título | História | Critérios de Aceite |
|--------|----------|---------------------|
| **Cadastro de restaurante** | Como dono de restaurante, eu quero me cadastrar com CNPJ e endereço, para que eu possa receber pedidos pelo app. | 1. Dado que não sou cadastrado, quando preencho CNPJ válido, então o sistema consulta dados automáticos. 2. Dado que envio o formulário, então recebo e-mail de confirmação. 3. Dado que CNPJ é inválido, então vejo mensagem de erro. |
| **Acompanhamento de entrega** | Como cliente, eu quero ver o mapa com a localização do entregador, para que eu saiba quando meu pedido chegará. | 1. Dado que fiz um pedido, quando o entregador sai do restaurante, então vejo um marcador em movimento no mapa. 2. Dado que o pedido está a 5 minutos, então recebo notificação push. |
| **Gestão de motoristas** | Como administrador, eu quero atribuir pedidos a motoristas disponíveis, para que a entrega seja mais rápida. | 1. Dado que um pedido é confirmado, o sistema sugere o motorista mais próximo. 2. Dado que aceito a sugestão, o motorista recebe notificação. 3. Dado que o motorista recusa, o pedido é reatribuído em até 1 minuto. |

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Liste as personas principais (quem usa o produto). |
| 2 | Para cada funcionalidade prevista, escreva a frase "Como... eu quero... para que...". |
| 3 | Adicione critérios de aceite (cenários de teste). |
| 4 | Verifique INVEST: especialmente se é pequena, independente e testável. |
| 5 | Estime o esforço (se possível, em story points). |
| 6 | Valide com o Product Owner. |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central_e_Mapa_de_Navegação]] ← Ponto central
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]] ← Etapa anterior
- [[Etapa_06_-_Priorização_do_Backlog]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_07_-_Definition_of_Ready_(DoR)]]
- [[Etapa_08_-_Definition_of_Done_(DoD)]]
- [[Etapa_09_-_Sprint_Planning]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua_(Kaizen)]]

### Técnico
- [[Etapa_01_-_Setup_Técnico,_Versionamento_e_Stack]]

---

tags: #scrum #etapa-05 #user-stories #backlog #historias
