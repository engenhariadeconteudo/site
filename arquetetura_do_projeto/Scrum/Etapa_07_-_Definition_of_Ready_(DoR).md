---
tags: [dor, definition-ready, criterios, qualidade]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 07:

Esta etapa deve ser executada após [[Etapa_06_-_Priorização_do_Backlog]] e antes de [[Etapa_08_-_Definition_of_Done_(DoD)]].
Estabelecer uma **lista de critérios objetivos** que uma User Story deve atender para ser considerada **pronta para ser puxada para uma Sprint**. Isso evita que histórias vagas, incompletas ou com dependências ocultas entrem no planejamento e travem o time.

> **Diferença fundamental:**  
> - **Pronto (DoR)** = a história está madura o suficiente para **entrar** na Sprint.  
> - **Feito (DoR – Definition of Done)** = a história está **completamente terminada** (codificada, testada, documentada, em produção).  
> *(O Etapa 08 tratará do "Feito")*

---

### O que deve ser feito (checklist da Etapa 07):

#### 1. Entender o Propósito da DoR
- Evitar retrabalho e interrupções durante a Sprint.
- Garantir que o time de desenvolvimento tenha tudo o que precisa antes de começar.
- Dar visibilidade ao Product Owner sobre o que falta nas histórias.

#### 2. Definir Critérios Básicos da DoR (mínimo recomendado)
Os critérios devem ser **objetivos** (sim/não), **verificáveis** e **acordados pelo time**.

| Critério | Pergunta de verificação |
|----------|--------------------------|
| **História escrita** | A história segue o formato "Como... eu quero... para que..."? |
| **Critérios de aceite definidos** | Existem pelo menos 2 critérios de aceite claros e testáveis? |
| **Estimada** | O time atribuiu story points ou estimativa de esforço? |
| **Dependências resolvidas** | Nenhuma dependência externa bloqueia o início (ou está claramente mapeada)? |
| **Tamanho adequado** | A história cabe em uma Sprint (ex: máximo 8 story points ou 2-3 dias/pessoa)? |
| **Valor de negócio claro** | O Product Owner pode explicar por que isso é importante agora? |
| **Design/pré-requisitos prontos** | Se há UX, protótipos ou regras de negócio, eles estão disponíveis? |
| **Testabilidade** | O time de QA consegue criar cenários de teste a partir dos critérios de aceite? |

#### 3. Adaptar os Critérios ao Contexto do Time
- Times maduros podem ter menos critérios (ex: apenas "estimada + critérios de aceite").
- Times distribuídos ou com muitos stakeholders podem precisar de mais itens (ex: "aprovação do compliance").
- Exemplo de critério adicional: "Ambiente de testes disponível" ou "Integração com API mockada".

#### 4. Documentar a DoR de Formo Visível
- Coloque a lista no quadro da equipe (físico ou virtual – Trello, Jira, Azure DevOps).
- Todo membro do time (PO, SM, devs, QA) deve conhecer e aplicar.

#### 5. Aplicar a DoR no Refinamento do Backlog (Grooming)
- Durante as reuniões de refinamento, o time verifica cada história candidata contra a DoR.
- Se faltar algo, a história **não está pronta** e volta para o PO completar.

#### 6. Revisar a DoR Periodicamente (a cada 2-3 Sprints)
- Na Retrospectiva, pergunte: "Nossos critérios de pronto estão ajudando ou atrapalhando?"
- Ajuste conforme a maturidade do time e o tipo de projeto.

---

### Critérios para você saber que a Etapa 07 está bem feito:

- [ ] O time tem uma **lista explícita** de critérios DoR (mínimo 5 itens).
- [ ] Todo mundo (PO, Scrum Master, time) concorda com a lista.
- [ ] Nenhuma história entra no Planning da Sprint sem atender **todos** os critérios (ou com exceção justificada e documentada).
- [ ] O tempo médio de "refinamento até pronto" é conhecido e está sob controle.
- [ ] A DoR é revisitada e ajustada a cada 2-3 meses.

---

### Erros comuns na Etapa 07:

- ❌ **Não ter DoR** (histórias entram na Sprint incompletas – time perde tempo perguntando).
- ❌ **Critérios subjetivos** (ex: "história bem entendida" – o que é "bem"?).
- ❌ **Excesso de burocracia** (10+ critérios que travam tudo).
- ❌ **Ignorar a DoR** no dia a dia (criou a lista, mas não usa).
- ❌ **Confundir DoR com DoD** (pronto vs feito – são diferentes).

---

### Exemplo prático de DoR (para um time de 5 devs + 2 QA):

**Definition of Ready – Nossa história só entra na Sprint se:**

1. [ ] Segue o formato "Como... eu quero... para que...".
2. [ ] Tem pelo menos 2 critérios de aceite escritos em Gherkin (Dado/Quando/Então).
3. [ ] Foi estimada em story points (máx. 5 pontos por história).
4. [ ] Não tem dependência de outro time ou sistema (ou está documentada e com data).
5. [ ] O Product Owner confirmou que a priorização está correta (Must/Should).
6. [ ] Se houver UX, o protótipo de alta fidelidade está aprovado.
7. [ ] A história pode ser testada em ambiente de staging.

---

### Relação com os outros passos:

- **Etapa 05** gera as histórias (a DoR ajuda a completá-las).
- **Etapa 06** prioriza (só histórias "prontas" entram no topo do backlog).
- **Etapa 08** (Definição de Feito) complementa – DoR é entrada, DoD é saída.
- **Etapa 09** (Planejamento de Sprint) usa a DoR para selecionar as histórias.
- **Etapa 12** (Melhoria Contínua) pode ajustar a DoR.

---

### Produto (entregável) da Etapa 07:

> **Documento "Definition of Ready (DoR)"** contendo:
> - Lista de 5 a 8 critérios objetivos
> - Data da última revisão
> - Responsável por verificar cada critério (ex: PO verifica valor, time verifica estimativa)
> - Local visível (wiki, quadro)

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Reúna o time (PO, SM, devs, QA) em uma reunião de 1 hora. |
| 2 | Liste os problemas que já aconteceram por histórias mal preparadas. |
| 3 | Proponha critérios objetivos para evitar esses problemas. |
| 4 | Acorde de 5 a 8 critérios (use o checklist básico como base). |
| 5 | Documente e torne visível. |
| 6 | Nas próximas reuniões de refinamento, verifique cada história contra a DoR. |
| 7 | Na retrospectiva, pergunte se a DoR precisa de ajustes. |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central_e_Mapa_de_Navegação]] ← Ponto central
- [[Etapa_06_-_Priorização_do_Backlog]] ← Etapa anterior
- [[Etapa_08_-_Definition_of_Done_(DoD)]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_09_-_Sprint_Planning]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua_(Kaizen)]]

### Técnico
- [[Etapa_01_-_Setup_Técnico,_Versionamento_e_Stack]]

---

tags: #scrum #etapa-07 #dor #definition-of-ready #pronto
