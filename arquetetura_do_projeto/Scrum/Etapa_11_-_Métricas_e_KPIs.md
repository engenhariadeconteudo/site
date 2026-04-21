---
tags: [metricas, kpis, gqm, dashboard]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 11:

Esta etapa deve ser executada após [[Etapa_10_-_Cerimônias_Scrum]] e antes de [[Etapa_12_-_Melhoria_Contínua_(Kaizen)]].
Definir **métricas e KPIs relevantes, mensuráveis e acionáveis** para acompanhar o progresso do time, a qualidade do produto e a entrega de valor ao negócio. As métricas servem para **inspecionar e adaptar** – não para punir ou criar competição interna.

> **Princípio Ágil:** "O que não é medido não pode ser melhorado. O que é medido de forma errada destrói comportamentos desejáveis."

---

### O que deve ser feito (checklist da Etapa 11):

#### 1. Entender os Três Níveis de Métricas no Scrum

| Nível | Foco | Exemplos |
|-------|------|----------|
| **Produto (Outcome)** | Valor entregue ao negócio e ao usuário | NPS, conversão, tempo de ciclo, satisfação do cliente |
| **Processo (Throughput)** | Eficácia do time Scrum | Velocidade (story points), lead time, tempo de resposta |
| **Qualidade (Technical)** | Saúde técnica e débito | Cobertura de testes, bugs em produção, dívida técnica |

#### 2. Escolher Métricas Essenciais (mínimo recomendado)

**Métricas de Produto (valor):**
- **NPS (Net Promoter Score):** "Qual a chance de recomendar nosso produto?" (1-10)
- **Satisfação do usuário:** Pesquisa CSAT pós-entrega
- **Adoção/Engajamento:** % de usuários ativos diários/semanais
- **Tempo de resolução de problema do cliente** (ex: de 5 dias para 2 dias)

**Métricas de Processo (time Scrum):**
- **Velocidade (Velocity):** Total de story points entregues por Sprint (média das últimas 3 Sprints)
- **Lead Time:** Tempo desde a criação da história até sua conclusão
- **Cycle Time:** Tempo desde o início do desenvolvimento até a conclusão
- **Taxa de entregas no prazo:** % de histórias concluídas dentro da Sprint planejada
- **Impedimentos resolvidos:** Tempo médio para remover bloqueios

**Métricas de Qualidade:**
- **Cobertura de testes unitários (%)**
- **Número de bugs críticos em produção (severidade 1 e 2)**
- **Tempo médio para corrigir um bug (MTTR)**
- **Dívida técnica estimada (horas ou pontos)**

#### 3. Aplicar o Modelo "GQM" (Goal-Question-Metric)

Para cada objetivo de negócio (da Etapa 03), crie perguntas e métricas:

| Objetivo | Pergunta | Métrica |
|----------|----------|---------|
| Aumentar retenção de clientes em 20% | Quantos clientes voltam após 30 dias? | Taxa de retenção (%) |
| Reduzir tempo de entrega | Quanto tempo leva do pedido à entrega? | Tempo médio de ciclo (horas) |
| Melhorar qualidade | Quantos bugs são encontrados em produção? | Número de bugs pós-release |

#### 4. Definir Métricas para o Time (não para chefia)

- **Uso saudável:** O time usa métricas para se auto-organizar e melhorar.
- **Evitar métricas vazias:** "Horas trabalhadas" ou "linhas de código" não geram valor.
- **Transparência:** Todas as métricas são públicas e visíveis para o time.

#### 5. Estabelecer Baseline e Metas

- Meça o valor atual (ex: velocidade média = 25 pontos).
- Defina uma meta realista para 2-3 Sprints (ex: atingir 30 pontos sem sacrificar qualidade).
- Revise periodicamente.

#### 6. Criar um Dashboard Visual (Painel de Métricas)

- Ferramentas: Jira dashboards, Power BI, Google Data Studio, Excel, ou quadro físico.
- Exibir: Velocidade (gráfico de tendência), lead time, bugs abertos, cobertura de testes.
- Atualizar automaticamente sempre que possível.

#### 7. Revisar Métricas nas Cerimônias Certas

| Cerimônia | Quais métricas revisar |
|-----------|------------------------|
| **Daily Scrum** | Impedimentos, progresso em relação à meta da Sprint |
| **Sprint Review** | Métricas de produto (NPS, adoção, bugs em produção) |
| **Sprint Retrospective** | Métricas de processo e qualidade (velocidade, lead time, cobertura) |
| **Backlog Refinement** | Não foca em métricas, mas pode usar para priorizar débito técnico |

#### 8. Evitar as 5 Armadilhas Comuns de Métricas

1. **Métrica de vaidade** (ex: número de commits – não significa valor).
2. **Métrica que incentiva comportamento ruim** (ex: bugs encontrados por QA – incentiva esconder bugs).
3. **Comparação entre times** (cada time tem contexto diferente).
4. **Medir sem agir** (coletar dados e não melhorar).
5. **Foco apenas em saída (output)** em vez de resultado (outcome).

---

### Critérios para você saber que a Etapa 11 está bem feito:

- [ ] Foram definidas de **3 a 6 métricas principais** (evitar overdose de dados).
- [ ] Cada métrica tem uma **definição clara** (como calcular, frequência, responsável).
- [ ] As métricas cobrem os três níveis: produto, processo e qualidade.
- [ ] O time usa as métricas **ativamente** nas retrospectivas para melhorar.
- [ ] Nenhuma métrica incentiva comportamento prejudicial (ex: pressão por velocidade).
- [ ] O Product Owner e o time concordam com as métricas de produto.

---

### Erros comuns na Etapa 11:

- ❌ **Usar velocidade para comparar pessoas** (métrica de time, não individual).
- ❌ **Medir apenas saída** (ex: story points entregues) sem medir resultado (ex: satisfação do cliente).
- ❌ **Ignorar métricas de qualidade** (dívida técnica cresce).
- ❌ **Métricas manuais e desatualizadas** (perdem a utilidade).
- ❌ **Não agir com base nas métricas** (burocracia sem melhoria).

---

### Exemplo prático de Dashboard (Sprint 5):

| Métrica | Valor atual | Meta | Tendência | Frequência |
|---------|-------------|------|-----------|------------|
| Velocidade (story points) | 28 | 30 | ↗️ +2 | Por Sprint |
| Lead time (dias) | 5 | 4 | ↘️ -0.5 | Por Sprint |
| Bugs críticos em produção | 2 | 0 | 🔴 | Semanal |
| Cobertura de testes (%) | 78% | 85% | ↗️ | Por Sprint |
| NPS (última pesquisa) | 42 | 50 | 🟡 | Quinzenal |
| Satisfação do time (1-5) | 4.2 | 4.5 | 🟢 | Por Sprint |

**Ações derivadas:**
- Bugs críticos aumentaram → Adicionar "teste de regressão" ao DoD.
- Lead time alto → Refinar histórias menores (quebrar épicos).

---

### Relação com os outros passos:

- **Etapa 03 (Demanda):** Objetivos de negócio definem as métricas de produto.
- **Etapa 05 (User Stories):** A qualidade das histórias afeta métricas de qualidade.
- **Etapa 08 (DoD):** Cumprir o DoD melhora métricas de qualidade (ex: menos bugs).
- **Etapa 09 (Planejamento):** A velocidade ajuda a planejar capacidade futura.
- **Etapa 10 (Cerimônias):** As métricas são revisadas na Review e Retrospectiva.
- **Etapa 12 (Melhoria Contínua):** As métricas alimentam as ações de melhoria.

---

### Produto (entregável) da Etapa 11:

> **Painel de Métricas (Dashboard)** contendo:
> - Lista de 3-6 KPIs principais
> - Definição de cada métrica (cálculo, fonte, frequência)
> - Baseline e meta
> - Responsável por atualizar (pode ser automatizado)
> - Local visível (quadro ou ferramenta)
> - Data da última revisão

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Liste os objetivos de negócio da Etapa 03. |
| 2 | Para cada objetivo, defina uma métrica de resultado (outcome). |
| 3 | Adicione métricas de processo (velocidade, lead time) e qualidade (cobertura, bugs). |
| 4 | Escolha no máximo 6 métricas (evite excesso). |
| 5 | Defina como calcular, frequência e baseline atual. |
| 6 | Crie um dashboard visual (Jira, Excel, Miro). |
| 7 | Na Retrospectiva, analise as métricas e defina ações de melhoria. |
| 8 | Revise as métricas a cada 2-3 Sprints (elimine as que não ajudam). |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central_e_Mapa_de_Navegação]] ← Ponto central
- [[Etapa_10_-_Cerimônias_Scrum]] ← Etapa anterior
- [[Etapa_12_-_Melhoria_Contínua_(Kaizen)]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_06_-_Priorização_do_Backlog]]
- [[Etapa_07_-_Definition_of_Ready_(DoR)]]
- [[Etapa_08_-_Definition_of_Done_(DoD)]]
- [[Etapa_09_-_Sprint_Planning]]

### Técnico
- [[Etapa_01_-_Setup_Técnico,_Versionamento_e_Stack]]

---

tags: #scrum #etapa-11 #metricas #kpis #velocity
