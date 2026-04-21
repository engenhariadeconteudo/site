---
tags: [priorizacao, backlog, moscow, valor]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 06:

Esta etapa deve ser executada após [[Etapa_05_-_Criando_User_Stories]] e antes de [[Etapa_07_-_Definition_of_Ready (DoR)]].
Classificar as User Stories (e épicos) em ordem de importância, garantindo que a equipe **entregue o que gera mais valor de negócio o mais cedo possível**, respeitando restrições técnicas e dependências.

---

### O que deve ser feito (checklist da Etapa 06):

#### 1. Reunir as Informações Necessárias
- Lista de User Stories (da Etapa 05)
- Objetivos de negócio e métricas (Etapa 03)
- Restrições (prazo, equipe, dependências)
- Visão do produto (Etapa 04)

#### 2. Escolher uma Técnica de Priorização (ou combinar)

| Técnica | Quando usar | Como funciona |
|---------|-------------|----------------|
| **MoSCoW** | Para alinhar expectativas com stakeholders | Classifica em: **Must** (obrigatório), **Should** (deveria), **Could** (poderia), **Won't** (não agora) |
| **Matriz Valor vs Esforço** | Para decisões baseadas em ROI | Eixo X: esforço (baixo a alto); Eixo Y: valor (baixo a alto). Priorizar alto valor + baixo esforço |
| **Kano Model** | Para identificar encantadores vs básicos | Categoriza: básico (obrigatório), de desempenho (quanto mais melhor), atrativo (surpresa) |
| **Weighted Shortest Job First (WSJF)** | Para backlogs grandes em SAFe | Divide custo de atraso pelo tamanho (job). Maior WSJF primeiro |

#### 3. Aplicar a Priorização (exemplo prático com MoSCoW)

- **Must have (obrigatório)**: Sem isso o produto não funciona ou o MVP falha.  
  Ex: "Cadastro de usuário" para um app que exige login.

- **Should have (deveria ter)**: Importante, mas há workaround temporário.  
  Ex: "Recuperação de senha por e-mail" (dá para redefinir manualmente no início).

- **Could have (poderia ter)**: Agradável, mas não crítico.  
  Ex: "Tema escuro" ou "compartilhar nas redes sociais".

- **Won't have (não agora)**: Decisão explícita de não fazer neste ciclo (mas pode voltar depois).

#### 4. Identificar Dependências Técnicas e de Negócio
- Alguma história precisa ser feita antes de outra? (ex: login antes de comprar)
- Anote como **bloqueio** e reordene o backlog respeitando a ordem natural.

#### 5. Estimar Esforço (se ainda não estimou)
- Use **story points** (1,2,3,5,8,13) ou horas relativas.
- Importante para a matriz Valor vs Esforço e para planejamento de Sprint (Etapa 09).

#### 6. Atribuir Valor de Negócio (escala 1-10)
- O Product Owner (PO) é o responsável por dar nota de valor para cada história.
- Baseie-se nos objetivos de negócio (receita, satisfação, redução de custo, compliance).

#### 7. Gerar o Backlog Priorizado
- Ordene as histórias da maior prioridade para a menor.
- As primeiras posições serão as candidatas para a primeira Sprint.

#### 8. Revisar com Stakeholders (especialmente o PO)
- O PO tem a palavra final sobre o que é Must/Should.
- A equipe técnica pode ajudar na estimativa de esforço e dependências.

---

### Critérios para você saber que a Etapa 06 está bem feito:

- [ ] Cada User Story tem uma classificação clara (Must, Should, Could, Won't – ou posição ordinal 1..N).
- [ ] O Product Owner aprovou a ordem de prioridade.
- [ ] As histórias **Must** somam esforço compatível com o prazo (ex: cabem nas primeiras Sprints).
- [ ] Dependências foram identificadas e refletidas na ordem.
- [ ] O backlog está visível e compartilhado com o time.

---

### Erros comuns na Etapa 06:

- ❌ **Tudo é Must** (nada é priorizado – perde-se o propósito).
- ❌ Priorizar por **facilidade técnica** em vez de valor de negócio.
- ❌ Ignorar dependências (depois a Sprint trava).
- ❌ Não revisar com o PO (o time decide sozinho o que é valioso).
- ❌ Esquecer de revisar a priorização a cada Sprint (o backlog é dinâmico).

---

### Exemplo prático (app de entregas):

| User Story | Valor (1-10) | Esforço (SP) | Prioridade (MoSCoW) | Posição |
|------------|--------------|--------------|----------------------|---------|
| Restaurante se cadastra | 10 | 5 | Must | 1 |
| Cliente faz pedido | 10 | 8 | Must | 2 |
| Motorista aceita entrega | 9 | 5 | Must | 3 |
| Cliente vê mapa da entrega | 7 | 13 | Should | 4 |
| Histórico de pedidos | 5 | 3 | Could | 5 |
| Tema escuro | 2 | 2 | Won't (futuro) | 6 |

**Matriz Valor vs Esforço aplicada:**  
- Alto valor + baixo esforço: "Restaurante cadastra" e "Motorista aceita" (prioridade máxima).  
- Alto valor + alto esforço: "Cliente faz pedido" (fazer, mas talvez quebrar em histórias menores).  
- Baixo valor + baixo esforço: "Histórico de pedidos" (depois).  
- Baixo valor + alto esforço: "Mapa da entrega" (reavaliar ou cortar do MVP).

---

### Produto (entregável) da Etapa 06:

> **Backlog do Produto Priorizado** (Product Backlog) contendo:
> - Lista ordenada de User Stories (da mais prioritária para a menos)
> - Para cada história: prioridade (Must/Should/Could/Won't ou posição), estimativa de esforço, valor de negócio
> - Dependências anotadas
> - Data da última revisão

---

### Relação com os outros passos:

- **Etapa 05** fornece as histórias.
- **Etapa 06** as ordena.
- **Etapa 07 e 6** (Definição de Pronto/Feito) são usados para saber se uma história está apta a entrar na Sprint (Pronto) e quando está completa (Feito).
- **Etapa 09** (Planejamento de Sprint) usa o topo do backlog priorizado para selecionar o que será feito na Sprint.

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Liste todas as User Stories. |
| 2 | Escolha a técnica (recomendo MoSCoW + Valor vs Esforço). |
| 3 | Atribua valor de negócio (PO) e esforço (time). |
| 4 | Classifique cada história como Must, Should, Could ou Won't. |
| 5 | Identifique dependências. |
| 6 | Ordene o backlog (Must primeiro, depois Should, depois Could). |
| 7 | Valide com o PO e stakeholders. |
| 8 | Mantenha o backlog vivo (revisar a cada Sprint). |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central e Mapa de Navegação]] ← Ponto central
- [[Etapa_05_-_Criando_User_Stories]] ← Etapa anterior
- [[Etapa_07_-_Definition_of_Ready (DoR)]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_08_-_Definition_of_Done (DoD)]]
- [[Etapa_09_-_Sprint_Planning]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua (Kaizen)]]

### Técnico
- [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]

---

tags: #scrum #etapa-06 #priorizacao #valor #backlog
