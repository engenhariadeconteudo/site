---
tags: [sprint-planning, planejamento, capacidade, tarefas]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 09:

Esta etapa deve ser executada após [[Etapa_08_-_Definition_of_Done (DoD)]] e antes de [[Etapa_10_-_Cerimônias_Scrum]].
Fornecer orientação prática sobre como planejar uma Sprint de forma eficaz, incluindo **definição da capacidade do time, seleção de histórias do backlog priorizado, decomposição em tarefas e estabelecimento da meta da Sprint**. O resultado é um plano factível e comprometido pelo time.

---

### O que deve ser feito (checklist da Etapa 09):

#### 1. Preparação Antes do Planejamento
- O backlog do produto está priorizado (Etapa 06) e as histórias do topo atendem à Definição de Pronto (Etapa 07).
- O Product Owner revisou e refinou as histórias candidatas.
- O time tem dados históricos (velocidade média das últimas Sprints, se houver).

#### 2. Definir a Duração da Sprint
- **Sprints curtas:** 1-2 semanas (mais frequência, menos risco).
- **Sprints longas:** 3-4 semanas (mais escopo, menos cerimônias).
- Recomendação para times iniciantes: **2 semanas**.

#### 3. Calcular a Capacidade do Time
- **Fórmula:** (Número de desenvolvedores + QAs) × (horas úteis por dia × dias úteis na Sprint) – (horas para cerimônias, reuniões, suporte).
- Exemplo: 5 devs × 6húteis/dia × 10 dias = 300h – 20h (cerimônias) = 280h de capacidade.
- Se usar story points: use a **velocidade histórica** (ex: time entrega 30 pontos por Sprint).

#### 4. Selecionar Histórias para a Sprint
- O Product Owner apresenta as histórias de maior prioridade.
- O time estima o esforço (se ainda não estimou) e verifica a capacidade.
- Seleciona histórias até **preencher 80-90% da capacidade** (reserva para imprevistos).
- **Regra de ouro:** Não comprometer mais do que o time consegue entregar com qualidade (DoD).

#### 5. Definir a Meta da Sprint (Sprint Goal)
- Uma frase curta que responde: **"O que queremos alcançar nesta Sprint que justifique a escolha dessas histórias?"**
- Exemplo: *"Entregar o fluxo completo de cadastro e primeiro pedido de um cliente."*
- A meta guia decisões durante a Sprint (se algo der errado, o time foca na meta).

#### 6. Decompor Histórias em Tarefas Técnicas
- Para cada história selecionada, o time quebra em **tarefas de 2 a 8 horas**.
- Exemplo (história "cadastro de cliente"):  
  - Criar tela de formulário (4h)  
  - Implementar validação de CPF (2h)  
  - Integrar com API de envio de e-mail (3h)  
  - Escrever testes unitários (2h)  
  - Testar manualmente (2h)

#### 7. Identificar Dependências e Riscos na Sprint
- Alguém precisa de outro time? Há feriado? Alguém está de férias?
- Documente e crie planos de contingência.

#### 8. Obter o Compromisso do Time
- Cada membro do time concorda com o plano e se compromete a entregar a meta.
- O Product Owner confirma que as histórias selecionadas trazem o máximo valor.

#### 9. Registrar o Plano da Sprint
- Histórias e tarefas no quadro (Jira, Trello, físico).
- Ata do planning com data, capacidade, velocidade prevista, meta da Sprint.

---

### Critérios para você saber que a Etapa 09 está bem feito:

- [ ] O time selecionou histórias que cabem dentro da capacidade (80-90%).
- [ ] Há uma meta de Sprint clara, curta e mensurável.
- [ ] Cada história foi decomposta em tarefas de no máximo 8 horas.
- [ ] Dependências e riscos foram identificados e mitigados.
- [ ] Todos os membros do time participaram ativamente da estimativa e planejamento.
- [ ] O compromisso é explícito (ninguém foi forçado a aceitar algo irrealista).
- [ ] O plano está visível e atualizado.

---

### Erros comuns na Etapa 09:

- ❌ **Não calcular capacidade** (time supercomprometido ou ocioso).
- ❌ **PO força histórias** sem o time concordar (quebra o compromisso).
- ❌ **Ignorar dependências** (a Sprint trava no meio).
- ❌ **Sem meta de Sprint** (time vira "fazedor de tarefas" sem direção).
- ❌ **Tarefas muito grandes** (mais de 1 dia – difícil acompanhar progresso).
- ❌ **Planejar 100% da capacidade** (imprevistos sempre acontecem).

---

### Exemplo prático (time de 5 devs, Sprint de 2 semanas):

**Capacidade:**  
5 devs × 6h/dia × 10 dias = 300h – 30h (cerimônias/reuniões) = **270h disponíveis**.

**Histórias selecionadas (total estimado 220h – ~80% da capacidade):**
| História | Pontos | Estimativa (h) |
|----------|--------|----------------|
| Cadastro de restaurante | 5 | 40h |
| Cliente faz pedido | 8 | 80h |
| Motorista aceita entrega | 3 | 30h |
| Notificação push | 3 | 30h |
| Acompanhamento simples (sem mapa) | 5 | 40h |
| **Total** | **24** | **220h** |

**Meta da Sprint:**  
*"Entregar o fluxo mínimo funcional: restaurante se cadastra, cliente pede, motorista aceita e recebe notificação, com acompanhamento básico."*

**Tarefas para uma história (ex: Cadastro de restaurante):**
- Criar tela com CNPJ e endereço (6h)
- Consultar API de CNPJ automático (4h)
- Validar dados e salvar no banco (5h)
- Enviar e-mail de confirmação (3h)
- Testes unitários (5h)
- Testes manuais (3h)
- Code review e ajustes (4h)

---

### Relação com os outros passos:

- **Etapa 06 (Priorização):** fornece as histórias mais valiosas para o topo do backlog.
- **Etapa 07 (DoR):** garante que as histórias estão prontas para entrar.
- **Etapa 08 (DoD):** usado para saber quando a história está realmente terminada.
- **Etapa 10 (Cerimônias):** o Planning é a primeira cerimônia da Sprint.
- **Etapa 11 (Métricas):** a velocidade planejada vs realizada será medida.
- **Etapa 12 (Melhoria Contínua):** a retrospectiva avalia a precisão do planejamento.

---

### Produto (entregável) da Etapa 09:

> **Plano da Sprint** contendo:
> - Meta da Sprint
> - Lista de User Stories selecionadas (com pontos de esforço)
> - Decomposição em tarefas (responsável e horas estimadas)
> - Capacidade calculada e velocidade prevista
> - Dependências e riscos documentados
> - Data de início e fim da Sprint

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Calcule a capacidade do time (horas ou pontos). |
| 2 | PO apresenta topo do backlog priorizado. |
| 3 | Time estima/escolhe histórias até ~80-90% da capacidade. |
| 4 | Escreva a meta da Sprint (1 frase). |
| 5 | Quebre cada história em tarefas de 2-8 horas. |
| 6 | Identifique dependências e riscos. |
| 7 | Obtenha compromisso explícito de todos. |
| 8 | Registre o plano e torne-o visível. |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central e Mapa de Navegação]] ← Ponto central
- [[Etapa_08_-_Definition_of_Done (DoD)]] ← Etapa anterior
- [[Etapa_10_-_Cerimônias_Scrum]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_06_-_Priorização_do_Backlog]]
- [[Etapa_07_-_Definition_of_Ready (DoR)]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua (Kaizen)]]

### Técnico
- [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]

---

tags: #scrum #etapa-09 #sprint #planning #planejamento
