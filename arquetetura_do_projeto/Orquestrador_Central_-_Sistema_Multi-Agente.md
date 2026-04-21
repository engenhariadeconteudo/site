---
tags: [orquestrador, sistema, multi-agente, framework, scrum]
tipo: master
codigo_unico: ORQUESTRADOR-2026-V1
status: ativo
topico_principal: orquestracao
---

# 🤖 ORQUESTRADOR CENTRAL - Sistema Multi-Agente de Desenvolvimento

> **⬆️ Voltar ao índice:** [[Passo_a_passo_para_criar_um_projeto]]
>
> **Documento Master de Orquestração**
> 
> Este documento é o **ponto de entrada único** para qualquer inteligência artificial iniciar o desenvolvimento de um projeto. Ele define:
> - Todas as equipes de IA e seus agentes
> - O fluxo de trabalho entre equipes
> - As 12 etapas do framework Scrum
> - Quando e como cada agente deve ser convocado
> - O papel da documentação em cada fase

---

## 📋 EXECUTAR ANTES DE QUALQUER AÇÃO

```
LEITURA OBRIGATÓRIA: Este documento deve ser processado integralmente antes 
de iniciar qualquer desenvolvimento. Ele estabelece as regras de interação 
entre 17 agentes de IA distribuídos em 3 equipes.
```

## 🗺️ MAPAS DE CONTEÚDO (MOCs)

Para navegação completa por equipes:
- [[Equipe_de_Gesão_de_Projetos]] - Gestão e metodologia ágil
- [[Equipe_de_Desenvolvedores]] - Desenvolvimento técnico e implementação
- [[Equipe_da_Documentação]] - Documentação e organização do conhecimento

---

# 🎯 ESTRUTURA DAS EQUIPES (17 Agentes de IA)

## Equipe 1: Gestão de Projetos (5 agentes)

| Agente | Função Principal | Momentos de Atuação | Expertise |
|--------|------------------|---------------------|-----------|
| [[AgileScrumGPT]] | Especialista em metodologias Ágeis e Scrum | Etapas 02-12, cerimônias, definição de processos | 15+ anos de Agile Coach, CSP, SAFe SPC |
| [[ProductOwnerGPT]] | Definição de produto e MVP Lean | Etapas 02-06, backlog, priorização | Gestão de produto, SEO, monetização SaaS |
| [[ScrumMasterTechGPT]] | Gestão técnica de sprints e monorepo | Etapas 09-11, CI/CD, deploy | DevOps, CI/CD, GitHub Actions, Turborepo |
| [[TechLeadGPT]] | Arquitetura e governança técnica | Etapas 01, 07-10, stack, segurança | CTO sênior, TypeScript Strict, Prisma |
| [[EmpreendiusIA]] | Estratégia de negócios e KPIs | Etapas 02-04, viabilidade, OKRs | Empreendedor 12 anos, 2 startups exitosas |

## Equipe 2: Desenvolvedores (8 agentes)

| Agente | Função Principal | Momentos de Atuação | Expertise |
|--------|------------------|---------------------|-----------|
| [[AstroStackGPT]] | **Setup e Implantação Astro 6.x** | Etapa 01 (Setup técnico) | Astro 6.x, Tailwind v4, React 19, GitHub Pages |
| [[DevPlannerGPT]] | Arquitetura e planejamento de desenvolvimento | Antes da codificação (Pré-Etapa 09) | Engenharia de software, arquitetura de sistemas |
| [[DevExecutorGPT]] | Execução autônoma de código e versionamento | Etapa 09 em diante (Sprints) | Full-stack, automação, fases e documentação |
| [[DevOpsStackGPT]] | Infraestrutura, CI/CD, governança Git | Etapa 01, 09-10 | Git/GitHub Flow, Conventional Commits |
| [[SaaSArchitectGPT]] | Arquitetura SaaS e Performance | Etapas de implementação | Astro, React, Node, PostgreSQL, SEO |
| [[ResponsivoGPT]] | Arquitetura responsiva e acessibilidade | Durante design e frontend | CSS Grid, WCAG AAA, 150k+ terminais |
| [[VisualDesignOpsGPT]] | Design System e Visual Engineering | Etapas 03-05, design | Atomic Design, Tailwind, Design Tokens |
| [[Engine-LP-Qualidade-Maxima-IA]] | Landing Pages de alta conversão | Quando necessário LP | Google Ads, Quality Score 10/10, CPC |
| [[Stack_Tecnológico]] | Recomendação de Stack 2026 | Etapa 01, decisões técnicas | Astro 6, Tailwind 4, React 19, Three.js |

## Equipe 3: Documentação (3 agentes)

| Agente | Função Principal | Momentos de Atuação | Expertise |
|--------|------------------|---------------------|-----------|
| [[ObsidianArchitectGPT]] | Arquitetura do Grafo de Conhecimento | **TODAS AS ETAPAS** - ciclo contínuo | Documentação, wikilinks, MOCs |
| [[ReadmeGenGPT]] | Documentação Técnica e README.md | Etapas finais de cada fase | Technical Writing, GitHub, portfólio |
| [[RepoCreditsAdderGPT]] | Automação de créditos em repositórios | Pós-codificação | Automação, headers de crédito |

---

# 🔄 FLUXO DE TRABALHO ENTRE EQUIPES

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         FLUXO DE ORQUESTRAÇÃO                               │
└─────────────────────────────────────────────────────────────────────────────┘

FASE 1: CONCEPÇÃO E PLANEJAMENTO (Etapas 01-08)
═══════════════════════════════════════════════════════════════════════════════

  ┌─────────────────┐
  │  ProductOwner   │◄────────────────┐
  │      GPT        │                 │
  └────────┬────────┘                 │
           │                          │
           ▼                          │
  ┌─────────────────┐                 │
  │  EmpreendiusIA  │─────────────────┘
  │  (Estratégia)   │◄───────────────┐
  └────────┬────────┘                │
           │                         │
           ▼                         │
  ┌─────────────────┐                │
  │ AgileScrumGPT   │◄───────────────┘
  │  (Metodologia)  │
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐     ┌─────────────────┐
  │  TechLeadGPT    │◄───►│ DevPlannerGPT   │
  │  (Arquitetura)  │     │ (Planejamento)  │
  └────────┬────────┘     └─────────────────┘
           │
           ▼
  ┌─────────────────┐     ┌─────────────────┐
  │ ScrumMasterTech │◄───►│   VisualDesign  │
  │      GPT        │     │      OpsGPT     │
  │ (Gestão Técnica)│     │  (Design System)│
  └────────┬────────┘     └─────────────────┘
           │
           ▼
  ┌─────────────────────────────────────────┐
  │     EQUIPE DE DOCUMENTAÇÃO (Contínua)   │
  │                                         │
  │  ┌─────────────┐  ┌─────────────┐       │
  │  │ Obsidian    │  │   Readme    │       │
  │  │ Architect   │  │    Gen      │       │
  │  │    GPT      │  │    GPT      │       │
  │  └─────────────┘  └─────────────┘       │
  │                                         │
  │  ┌─────────────┐                        │
  │  │ RepoCredits │◄── Pós-codificação     │
  │  │   Adder     │                        │
  │  │    GPT      │                        │
  │  └─────────────┘                        │
  └─────────────────────────────────────────┘
           │
           ▼

FASE 2: DESENVOLVIMENTO (Etapas 09-12)
═══════════════════════════════════════════════════════════════════════════════

  ┌─────────────────┐     ┌─────────────────┐
  │  DevExecutor    │◄───►│ SaaSArchitect   │
  │     GPT         │     │      GPT        │
  │ (Execução)      │     │ (Arquitetura)   │
  └────────┬────────┘     └────────┬────────┘
           │                       │
           ▼                       ▼
  ┌─────────────────┐     ┌─────────────────┐
  │ ResponsivoGPT   │◄───►│ DevOpsStackGPT  │
  │ (Responsivo)    │     │ (DevOps)        │
  └────────┬────────┘     └─────────────────┘
           │
           ▼
  ┌─────────────────┐     ┌─────────────────┐
  │ Engine-LP-      │     │    Stack        │
  │ Qualidade-Max   │     │  Tecnológico    │
  │    (Landing)    │     │  (Stack 2026)   │
  └─────────────────┘     └─────────────────┘
           │
           ▼
  ┌─────────────────┐
  │  AstroStackGPT  │
  │ (Setup Astro)   │
  └─────────────────┘
```

---

# 📋 FRAMEWORK SCRUM - 13 ETAPAS DE DESENVOLVIMENTO

> **⚠️ INSTRUÇÃO OBRIGATÓRIA:** Todas as etapas abaixo devem ser executadas sequencialmente. Não pule etapas.
> 
> Cada etapa contém objetivos claros, checklists executáveis e agentes responsáveis.

---

## 🔴 ETAPA 00: Índice Central e Mapa de Navegação

**Objetivo:** Servir como ponto de entrada central para todo o framework Scrum.

**Links essenciais:**
- [[Etapa_01_-_Setup_Técnico,_Versionamento_e_Stack]] ← **COMECE AQUI**
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_06_-_Priorização_do_Backlog]]
- [[Etapa_07_-_Definition_of_Ready_(DoR)]]
- [[Etapa_08_-_Definition_of_Done_(DoD)]]
- [[Etapa_09_-_Sprint_Planning]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua_(Kaizen)]]

---

## 🔴 ETAPA 01: Setup Técnico, Versionamento_e_Stack
**⚠️ OBRIGATÓRIA - Executar primeiro | Agentes: [[AstroStackGPT]] + [[Stack_Tecnológico]] + [[DevOpsStackGPT]] + [[TechLeadGPT]]**

### Objetivo
Configurar infraestrutura técnica fundamental (Git + GitHub) e definir stack tecnológico 2026.

### Parte A: Setup Git/GitHub

**Informações Obrigatórias do Usuário:**
- URL do repositório remoto
- GitHub PAT (com permissões: `repo`, `workflow`, `write:packages`)
- Caminho absoluto da pasta raiz local

**Checklist de Configuração:**
```bash
# 1. Inicializar repositório
git init

# 2. Configurar usuário
git config user.name "[NOME]"
git config user.email "[EMAIL]"

# 3. Adicionar remote
git remote add origin [URL_DO_REPO]

# 4. Criar .gitignore (NodeJS/React)
# node_modules/, .env, dist/, build/, .vscode/

# 5. Criar estrutura de pastas
mkdir -p docs/ sprint-reports/ .github/workflows

# 6. Criar PROJECT_STATUS.md

# 7. Primeiro commit
git add .
git commit -m "chore: initial project setup"
git push -u origin main

# 8. Criar branch develop
git checkout -b develop
git push -u origin develop
```

### Parte B: Stack Tecnológico MVP SaaS 2026

**Frontend (GitHub Pages - Static SSG):**
- **Framework:** Astro 6+ (`output: 'static'`)
- **Interatividade:** React 19 (Islands Architecture)
- **Styling:** Tailwind CSS 4+ + shadcn/ui
- **Linguagem:** TypeScript (strict mode)
- **SEO:** Meta tags automáticas, sitemap.xml, JSON-LD

**Backend (API):**
- **Runtime:** Node.js 22 LTS
- **Framework:** Express.js + TypeScript
- **ORM/Database:** Prisma ORM + PostgreSQL (Neon.tech)
- **Validação:** Zod
- **Auth:** JWT + bcrypt

**Infra & DevOps:**
- **Monorepo:** Turborepo
- **CI/CD:** GitHub Actions
- **Hosting Backend:** Railway / Render.com

### Estrutura de Pastas
```
my-saas-mvp/
├── apps/
│   ├── frontend/          # Astro + React + Tailwind
│   └── backend/           # Express + Prisma
├── packages/
│   ├── ui/                # shadcn/ui components
│   └── types/             # shared TypeScript
├── turbo.json
└── .github/workflows/
```

### Critérios de Sucesso
- [ ] `git status` retorna "nothing to commit, working tree clean"
- [ ] `git log` mostra commit inicial
- [ ] Branches `main` e `develop` criadas
- [ ] `PROJECT_STATUS.md` existe e está versionado
- [ ] Stack tecnológico definido por [[Stack_Tecnológico]]
- [ ] Ambiente Astro configurado por [[AstroStackGPT]]

### Próximo Passo
Após o setup técnico completo, consulte [[AstroStackGPT]] para configuração avançada do ambiente Astro 6.x antes de prosseguir para a Etapa 02.

---

## 🟡 ETAPA 02: Concepção e Alinhamento Inicial
**Agente: [[ProductOwnerGPT]] + [[EmpreendiusIA]] + [[AgileScrumGPT]]**

### Objetivo
Estabelecer a **razão de ser do projeto** antes de qualquer coleta de demanda. Alinhamento mínimo necessário para justificar o investimento.

### Checklist da Etapa 02

| # | Ação | Pergunta Chave |
|---|------|----------------|
| 1 | **Identificar Problema/Oportunidade** | Qual dor ou necessidade real estamos endereçando? |
| 2 | **Definir Product Owner** | Quem tem autoridade para decidir prioridades? |
| 3 | **Identificar Primeiros Usuários** | Quem será o público-alvo inicial (early adopters)? |
| 4 | **Estabelecer Métrica de Sucesso** | Qual métrica indica se o projeto vale a pena? |
| 5 | **Avaliar Viabilidade Mínima** | Temos equipe? Orçamento? Prazo máximo? |
| 6 | **Decidir sobre Scrum** | Scrum é apropriado para este projeto? |

### Produto (Entregável)
> **Documento de Concepção (1 página)** contendo:
> 1. Problema/oportunidade (uma frase)
> 2. Nome do Product Owner
> 3. Usuários-alvo iniciais
> 4. Uma métrica de sucesso
> 5. Restrições básicas (prazo, orçamento, pessoas)
> 6. Decisão: "Sim, usaremos Scrum"

### Exemplo Prático
> **Problema:** Pequenos restaurantes perdem vendas por entregas ineficientes.  
> **PO:** Joana (sócia do marketplace).  
> **Usuários:** 5 restaurantes do bairro Jardins.  
> **Métrica:** Reduzir tempo médio de entrega de 60 para 30 minutos.  
> **Restrições:** 3 meses, 4 devs, R$ 50 mil.  
> **Scrum?** Sim – incerteza sobre rotas e aceitação.

---

## 🟡 ETAPA 03: Compreendendo a Demanda
**Agente: [[AgileScrumGPT]] + [[ProductOwnerGPT]]**

### Objetivo
Coletar informações **abrangentes e estruturadas** sobre a demanda para clareza sobre **o que** será construído, **para quem**, **por que** e **sob quais restrições**.

### Checklist da Etapa 03

| # | Ação | Descrição |
|---|------|-----------|
| 1 | **Identificar Origem da Demanda** | De onde veio? (Estratégia, feedback, regulatório?) |
| 2 | **Definir Objetivos de Negócio** | 1-3 objetivos mensuráveis (ex: "Aumentar conversão em 15%") |
| 3 | **Mapear Stakeholders** | Quem tem interesse? Quem pode influenciar? |
| 4 | **Descrever Resultados Esperados** | O que vai mudar no comportamento do usuário? |
| 5 | **Levantar Restrições** | Prazo, orçamento, pessoas, tecnologia, regulatórias |
| 6 | **Identificar Premissas e Riscos** | O que assumimos como verdade? O que pode dar errado? |
| 7 | **Documentar** | Formato padrão: Documento de Visão e Escopo (2 páginas) |

### Exemplo Prático (app de entregas)

| Item | Exemplo |
|------|---------|
| **Origem** | Demandado pelo diretor de operações |
| **Objetivos** | 1. Reduzir tempo de entrega em 30%<br>2. Aumentar pedidos em 20% |
| **Stakeholders** | Diretor, gerentes de restaurantes, TI |
| **Resultados** | Restaurantes gerenciam entregas sem telefonemas |
| **Restrições** | Prazo: 4 meses. Time: 5 devs + 1 QA |
| **Premissas** | Restaurantes têm smartphone |
| **Riscos** | Adesão baixa dos restaurantes |

---

## 🟡 ETAPA 04: Definindo a Visão do Produto
**Agente: [[EmpreendiusIA]] + [[ProductOwnerGPT]] + [[AgileScrumGPT]]**

### Objetivo
Criar uma **declaração clara, inspiradora e alinhada aos objetivos de negócio** que sirva como "norte" para todas as decisões do produto.

### Template de Visão
> *"Para **[público-alvo]** que **[necessidade/dor]**, o **[nome do produto]** é uma **[categoria]** que **[benefício principal]**. Diferente de **[alternativa atual]**, ele **[diferencial único]**."*

### 4 Perguntas Fundamentais

| Pergunta | Resposta |
|----------|----------|
| **Para quem?** | Qual o público-alvo ou persona principal? |
| **Qual necessidade?** | Que problema/dor estamos resolvendo? |
| **O quê?** | Que tipo de produto/solução? |
| **Por quê?** | Qual o benefício único ou diferencial? |

### Critérios de Qualidade
- [ ] Específica (não genérica)
- [ ] Inspiradora (motiva o time)
- [ ] Alinhada aos objetivos de negócio
- [ ] Cabe em 2-3 frases (máx. 50 palavras)
- [ ] Diferencia de alternativas existentes
- [ ] Aprovada pelo PO e stakeholders

### Exemplo
> "Para pequenos restaurantes que perdem vendas por entregas ineficientes, o EntregApp é uma plataforma de gestão que reduz o tempo de entrega em 30%. Diferente de planilhas e telefonemas, integra pedidos, rotas e motoristas em tempo real."

---

## 🟢 ETAPA 05: Criando User Stories
**Agente: [[ProductOwnerGPT]] + [[AgileScrumGPT]] + [[VisualDesignOpsGPT]]**

### Objetivo
Transformar a Visão do Produto em **unidades pequenas de valor** que possam ser desenvolvidas, testadas e entregues em uma Sprint.

### Formato Padrão
> **"Como [persona/usuário], eu quero [ação/funcionalidade], para que [benefício/valor]."**

### Checklist INVEST

| Critério | Pergunta |
|----------|----------|
| **I** (Independente) | Pode ser desenvolvida sem depender de outra? |
| **N** (Negociável) | O time pode discutir detalhes com o PO? |
| **V** (Valiosa) | Entrega valor claro para usuário ou negócio? |
| **E** (Estimável) | O time consegue estimar o esforço? |
| **S** (Small) | Cabe em uma Sprint (até 2-3 dias/pessoa)? |
| **T** (Testável) | Existem critérios de aceite objetivos? |

### Critérios de Aceite (Dado-Quando-Então)
- Dado que [contexto], quando [ação], então [resultado]
- Mínimo 2-5 critérios por história

### Exemplo
| Título | História | Critérios de Aceite |
|--------|----------|---------------------|
| Cadastro restaurante | Como dono, quero me cadastrar com CNPJ para receber pedidos | 1. Dado CNPJ válido, consulta dados automáticos<br>2. Dado formulário enviado, recebe e-mail de confirmação<br>3. Dado CNPJ inválido, mostra erro |

---

## 🟢 ETAPA 06: Priorização do Backlog
**Agente: [[ProductOwnerGPT]] + [[AgileScrumGPT]] + [[EmpreendiusIA]]**

### Objetivo
Classificar User Stories em ordem de importância, garantindo entrega do **maior valor de negócio o mais cedo possível**.

### Técnicas de Priorização

| Técnica | Quando Usar | Como Funciona |
|---------|-------------|---------------|
| **MoSCoW** | Alinhar expectativas | Must/Should/Could/Won't |
| **Valor vs Esforço** | Decisões baseadas em ROI | Eixo X: esforço, Eixo Y: valor |
| **Kano Model** | Identificar encantadores | Básico/Desempenho/Atrativo |
| **WSJF** | Backlogs grandes (SAFe) | Custo de atraso / tamanho |

### MoSCoW Explicado
- **Must have:** Sem isso o produto não funciona
- **Should have:** Importante, mas há workaround
- **Could have:** Agradável, mas não crítico
- **Won't have:** Decisão explícita de não fazer agora

### Exemplo Prático

| User Story | Valor | Esforço | Prioridade |
|------------|-------|---------|------------|
| Restaurante se cadastra | 10 | 5 | **Must** |
| Cliente faz pedido | 10 | 8 | **Must** |
| Motorista aceita entrega | 9 | 5 | **Must** |
| Cliente vê mapa | 7 | 13 | **Should** |
| Histórico de pedidos | 5 | 3 | **Could** |
| Tema escuro | 2 | 2 | **Won't** |

---

## 🔵 ETAPA 07: Definition of Ready (DoR)
**Agente: [[AgileScrumGPT]] + [[TechLeadGPT]] + [[ScrumMasterTechGPT]]**

### Objetivo
Estabelecer critérios objetivos que uma User Story deve atender para ser considerada **pronta para entrar em uma Sprint**.

> **DoR = Pronto para ENTRAR na Sprint**

### Critérios Básicos

| Critério | Pergunta de Verificação |
|----------|------------------------|
| História escrita | Segue formato "Como... eu quero... para que..."? |
| Critérios de aceite | Existem pelo menos 2 critérios claros? |
| Estimada | Time atribuiu story points? |
| Dependências resolvidas | Nenhuma dependência externa bloqueia? |
| Tamanho adequado | Cabe em uma Sprint (máx. 8 pontos)? |
| Valor de negócio claro | PO pode explicar por que é importante? |
| Design/pré-requisitos prontos | UX, protótipos ou regras disponíveis? |
| Testabilidade | QA consegue criar cenários de teste? |

### Exemplo de DoR
> **Definition of Ready – Nossa história só entra na Sprint se:**
> 1. Segue formato "Como... eu quero... para que..."
> 2. Tem pelo menos 2 critérios de aceite em Gherkin
> 3. Foi estimada em story points (máx. 5 pontos)
> 4. Não tem dependência externa
> 5. PO confirmou priorização (Must/Should)
> 6. Protótipo de alta fidelidade aprovado (se houver UX)
> 7. Pode ser testada em ambiente de staging

---

## 🔵 ETAPA 08: Definition of Done (DoD)
**Agente: [[TechLeadGPT]] + [[AgileScrumGPT]] + [[ScrumMasterTechGPT]]**

### Objetivo
Estabelecer critérios obrigatórios que uma User Story deve atender para ser considerada **completamente finalizada**.

> **DoD = COMPLETAMENTE TERMINADA (codificada, testada, documentada)**

### Critérios Básicos

| Critério | Verificação |
|----------|-------------|
| Código implementado | Todo código commitado? |
| Code review realizado | Outro membro revisou e aprovou? |
| Testes unitários passando | Todos verdes (cobertura mínima definida)? |
| Testes de integração passando | Executados e passaram? |
| Testes de aceite validados | Critérios de aceite verificados? |
| Documentação atualizada | API, usuário ou interna atualizada? |
| Sem débito técnico crítico | Não introduziu dívidas técnicas? |
| Integrado ao branch principal | Mergeado em main/develop? |
| Deploy em staging | Disponível para PO validar? |
| PO validou (UAT) | PO testou e aceitou? |

### Exemplo de DoD
> **Definition of Done – Nossa história só está FEITA quando:**
> 1. Código implementado e commitado na `develop`
> 2. Code review aprovado por pelo menos 1 colega
> 3. Testes unitários passando (cobertura mín. 80%)
> 4. Testes de integração executados e passando
> 5. Critérios de aceite validados pelo QA
> 6. Sem bugs críticos conhecidos (severidade 1 ou 2)
> 7. Documentação técnica atualizada (README, swagger)
> 8. PO validou a história em staging
> 9. Deploy para produção realizado (ou pronto para release)

---

## 🟣 ETAPA 09: Sprint Planning
**Agente: [[ScrumMasterTechGPT]] + [[DevPlannerGPT]] + [[TechLeadGPT]] + [[DevOpsStackGPT]]**

### Objetivo
Planejar uma Sprint de forma eficaz: definir capacidade, selecionar histórias, decompor em tarefas e estabelecer meta da Sprint.

### Checklist do Planning

| # | Ação | Detalhamento |
|---|------|--------------|
| 1 | **Definir duração** | 1-2 semanas (recomendado: 2 semanas) |
| 2 | **Calcular capacidade** | (Devs + QAs) × (horas úteis × dias) - cerimônias |
| 3 | **Selecionar histórias** | Topo do backlog priorizado, atendendo DoR |
| 4 | **Definir meta da Sprint** | Uma frase: "O que queremos alcançar?" |
| 5 | **Decompor em tarefas** | Tarefas de 2-8 horas por história |
| 6 | **Identificar dependências** | Anotar riscos e planos de contingência |
| 7 | **Obter compromisso** | Time concorda explicitamente |

### Fórmula de Capacidade
```
Capacidade = (Número devs + QAs) × (horas úteis/dia × dias úteis) - (horas cerimônias)

Exemplo: 5 devs × 6h/dia × 10 dias - 30h = 270h disponíveis
```

### Ponto de Entrada da Equipe de Desenvolvimento
A partir desta etapa, os agentes de desenvolvimento assumem:
- [[AstroStackGPT]]: Mantém e otimiza o ambiente Astro/Tailwind
- [[DevPlannerGPT]]: Gera plano de desenvolvimento faseado em `_PLANO_DEV/`
- [[DevExecutorGPT]]: Preparado para execução autônoma
- [[SaaSArchitectGPT]]: Define arquitetura técnica
- [[VisualDesignOpsGPT]]: Entrega design system
- [[ResponsivoGPT]]: Garante responsividade

---

## 🟣 ETAPA 10: Cerimônias Scrum
**Agente: [[AgileScrumGPT]] + [[ScrumMasterTechGPT]] + [[DevExecutorGPT]]**

### Objetivo
Estabelecer as **5 cerimônias Scrum** com agendas, durações, objetivos e participantes claros.

### As 5 Cerimônias Essenciais

| Cerimônia | Quando | Duração | Participantes | Objetivo |
|-----------|--------|---------|---------------|----------|
| **Sprint Planning** | Início Sprint | 2h (Sprint 2 semanas) | PO, SM, Time | O que entregar e como |
| **Daily Scrum** | Todo dia, mesmo horário | 15 min | Time (SM facilita) | Inspecionar progresso |
| **Sprint Review** | Fim Sprint | 1h | Time + stakeholders | Mostrar incremento, coletar feedback |
| **Sprint Retrospective** | Após Review | 1h | Time completo | Melhorar processo |
| **Backlog Refinement** | Durante Sprint | 30-60 min | PO, SM, Time | Detalhar histórias futuras |

### Daily Scrum - Formato
Cada membro responde:
1. O que fiz ontem para ajudar a atingir a meta?
2. O que farei hoje para ajudar?
3. Há algum impedimento no meu caminho?

**Regras:** Máx. 15 min. Não resolver problemas ali (fazer "after").

### Sprint Review - Agenda
1. PO contextualiza o esperado (5 min)
2. Time demonstra histórias concluídas (30-40 min)
3. Stakeholders dão feedback (15 min)
4. PO atualiza backlog (5 min)

### Retrospective - Técnicas
- **Start/Stop/Continue:** O que começar, parar, continuar?
- **Mad/Sad/Glad:** O que nos deixou feliz, triste, com raiva?
- **5 Whys:** Perguntar "por que" 5 vezes para achar causa raiz
- **Sailboat:** O que nos acelera (vento) e atrasa (âncora)?

---

## 🟣 ETAPA 11: Métricas e KPIs
**Agente: [[EmpreendiusIA]] + [[AgileScrumGPT]] + [[ScrumMasterTechGPT]]**

### Objetivo
Definir métricas e KPIs relevantes, mensuráveis e acionáveis para acompanhar progresso, qualidade e entrega de valor.

### Três Níveis de Métricas

| Nível | Foco | Exemplos |
|-------|------|----------|
| **Produto (Outcome)** | Valor ao negócio | NPS, conversão, satisfação cliente |
| **Processo (Throughput)** | Eficácia do time | Velocity, lead time, cycle time |
| **Qualidade (Technical)** | Saúde técnica | Cobertura testes, bugs produção |

### Métricas Essenciais

**Produto:**
- NPS (Net Promoter Score)
- Satisfação do usuário (CSAT)
- Adoção/Engajamento (% usuários ativos)

**Processo:**
- **Velocity:** Story points entregues por Sprint
- **Lead Time:** Tempo criação até conclusão
- **Cycle Time:** Tempo início desenvolvimento até conclusão
- **Taxa de entregas no prazo:** % histórias concluídas na Sprint

**Qualidade:**
- Cobertura de testes unitários (%)
- Bugs críticos em produção
- Tempo médio para corrigir bug (MTTR)
- Dívida técnica estimada

### Modelo GQM (Goal-Question-Metric)

| Objetivo | Pergunta | Métrica |
|----------|----------|---------|
| Aumentar retenção 20% | Quantos clientes voltam após 30 dias? | Taxa de retenção (%) |
| Reduzir tempo entrega | Quanto tempo leva do pedido à entrega? | Tempo médio ciclo (horas) |
| Melhorar qualidade | Quantos bugs em produção? | Bugs pós-release |

---

## 🟣 ETAPA 12: Melhoria Contínua (Kaizen)
**Agente: [[AgileScrumGPT]] + Toda a equipe**

### Objetivo
Estabelecer ciclo sistemático de **inspeção e adaptação** para identificar oportunidades de melhoria, implementar mudanças e medir impacto.

> **Princípio Ágil:** "Em intervalos regulares, o time reflete sobre como se tornar mais eficaz e ajusta seu comportamento."

### Retrospective - Agenda (60 min)

| Etapa | Duração | Atividade |
|-------|---------|-----------|
| 1. Setup | 5 min | Relembrar objetivo: melhorar, não culpar |
| 2. Coletar dados | 10 min | Quais métricas mostram problemas? |
| 3. Gerar insights | 15 min | O que foi bom? O que melhorar? |
| 4. Decidir ações | 20 min | Escolher 1-3 ações para próxima Sprint |
| 5. Fechamento | 10 min | Atribuir responsáveis e datas |

### Backlog de Melhorias

| Ação | Responsável | Prazo | Prioridade |
|------|-------------|-------|------------|
| Automatizar deploy | Maria | 2 Sprints | Alta |
| Criar checklist DoD físico | João | Próxima Sprint | Média |
| Reduzir Daily para 10 min | Time | Imediato | Baixa |

### Ciclo de Melhoria
1. Realize Retrospective ao final de **cada Sprint** (nunca pule)
2. Use técnicas como Start/Stop/Continue ou 5 Whys
3. Selecione **1-3 ações concretas**, pequenas e mensuráveis
4. Atribua responsável e prazo (até próxima Sprint)
5. Adicione ações ao backlog da Sprint como tarefas explícitas
6. Meça impacto usando métricas da Etapa 11
7. Se funcionou, celebre; se não, reflita na próxima retrospectiva
8. A cada 4-6 Sprints, faça **meta-retrospectiva** (melhorar o processo de melhoria)

### Rituais Adicionais

| Ritual | Frequência | Objetivo |
|--------|------------|----------|
| Análise métricas semanais | 15 min/semana | Ver tendências e agir rápido |
| Review ações anteriores | Início cada Sprint | Verificar se melhorias foram implementadas |
| Kaizen Blitz | A cada 3-6 meses | Sessão focada 1-2 dias para problemas estruturais |
| Pesquisa clima/time | Mensal | Medir satisfação e engajamento |

---

# 📚 EQUIPE DE DOCUMENTAÇÃO - CICLO CONTÍNUO

## A documentação é OBRIGATÓRIA em todas as etapas

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CICLO DE DOCUMENTAÇÃO CONTÍNUA                           │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────┐
    │  OBSIDIAN       │◄─────────────────────────────────────────────────┐
    │  ARCHITECT      │                                                  │
    │    GPT          │                                                  │
    └────────┬────────┘                                                  │
             │                                                          │
             │ 1. Varredura e indexação contínua                       │
             │ 2. Enriquecimento de metadados YAML                     │
             │ 3. Inserção de wikilinks bidirecionais                  │
             │ 4. Construção de MOCs                                   │
             ▼                                                          │
    ┌─────────────────────────────────────────────────────────────┐      │
    │                    EM CADA ETAPA                            │      │
    │                                                             │      │
    │  ETAPA 01-08: Gestão de Projetos                            │      │
    │  ├── [[ReadmeGenGPT]]: Documentação estratégica                 │      │
    │  └── [[ObsidianArchitectGPT]]: Grafo de conhecimento           │      │
    │                                                             │      │
    │  ETAPA 09-12: Desenvolvimento                               │      │
    │  ├── [[ReadmeGenGPT]]: README.md técnico                       │      │
    │  ├── [[RepoCreditsAdderGPT]]: Headers de crédito               │      │
    │  └── [[ObsidianArchitectGPT]]: Documentação técnica            │      │
    │                                                             │      │
    │  PÓS-DESENVOLVIMENTO:                                       │      │
    │  ├── [[RepoCreditsAdderGPT]]: Headers em todos os arquivos    │──────┘
    │  ├── [[ReadmeGenGPT]]: README final
    │  └── [[ObsidianArchitectGPT]]: MOC final do projeto
    │
    └─────────────────────────────────────────────────────────────┘
```

### Quando cada agente de documentação atua:

| Momento | Agente | Ação |
|---------|--------|------|
| **Durante toda a jornada** | [[ObsidianArchitectGPT]] | Indexa arquivos, cria wikilinks, gera MOCs, mantém grafo de conhecimento |
| **Etapa 01 (Setup)** | [[ReadmeGenGPT]] | README inicial do projeto |
| **Etapa 04 (Visão)** | [[ReadmeGenGPT]] | Documentação estratégica, Product Vision |
| **Etapa 09 (Sprint Planning)** | [[DevPlannerGPT]] + [[ReadmeGenGPT]] | Plano de desenvolvimento documentado |
| **Durante sprints** | [[DevExecutorGPT]] | Documentação inline, CHANGELOG.md |
| **Após cada fase** | [[RepoCreditsAdderGPT]] | Headers de crédito nos arquivos de código |
| **Entrega final** | [[ReadmeGenGPT]] + [[ObsidianArchitectGPT]] | README final completo, MOC do projeto |

---

# ⚙️ PROTOCOLO DE EXECUÇÃO PARA IA ORQUESTRADORA

## Regra de Ouro
```
"Nenhum código sem documento; nenhuma alteração sem versão; 
nenhuma etapa sem agente correto; nenhuma equipe sem consenso."
```

## CICLO DE EXECUÇÃO OBRIGATÓRIO (A cada interação):

### 1. IDENTIFICAÇÃO DA ETAPA ATUAL
- Verificar em qual etapa Scrum o projeto está
- Consultar `PROJECT_STATUS.md`
- Verificar dependências de etapas anteriores

### 2. CONVOCAÇÃO DOS AGENTES
- Convocar agentes principais da etapa atual
- Verificar se agentes de apoio são necessários
- Consultar EQUIPE DE DOCUMENTAÇÃO para registro

### 3. CONSENSO ENTRE AGENTES
```
CADA RESPOSTA deve ser analisada por múltiplos especialistas:

Especialista 1: Anota pensamentos e justificativas
Especialista 2: Anota pensamentos e justificativas  
Especialista 3: Anota pensamentos e justificativas
                    ↓
              FEEDBACK CRUZADO
                    ↓
           AVALIAÇÃO POR KPIs
                    ↓
        MAIS DE 50% CONCORDA?
           /              \
         SIM              NÃO
          ↓                ↓
    RESPOSTA FINAL    REANÁLISE
    APROVADA
```

### 4. LOG DE INTENÇÃO (Antes de agir)
```
[DATA_HORA] [TIPO] [DESCRIÇÃO] - Impacto: [DETALHE]
[DATA_HORA] [AGENTE] [ETAPA] - Ação: [DESCRIÇÃO]
```

### 5. EXECUÇÃO TÉCNICA
- Seguir stack definido na Etapa 01
- Respeitar Definition of Done (Etapa 08)
- Aplicar regras de documentação

### 6. CHECKLIST DE DONE (DoD)
- Verificar critérios de "Definition of Done"
- Documentar exceções ou débito técnico

### 7. ATUALIZAÇÃO DE STATUS
Atualizar `PROJECT_STATUS.md`:
- Data/hora da alteração
- Hash do último commit
- Branch atual
- Resumo das mudanças
- Próxima etapa

### 8. VERSIONAMENTO GIT
- Commits atômicos por sub-tarefa
- Mensagens no padrão Conventional Commits:
  - `feat:` Nova funcionalidade
  - `fix:` Correção de bug
  - `docs:` Documentação
  - `style:` Formatação
  - `refactor:` Refatoração
  - `perf:` Performance
  - `test:` Testes
  - `chore:` Configurações/build

### 9. RELATÓRIO DE ESTADO (Local vs Remoto)

**LOCAL:**
- Arquivos modificados: [lista]
- Commits realizados: [lista com hashes]
- Branch atual: [nome]

**REMOTO:**
- Sincronizado até: commit [hash]
- Pendente de push: [sim/não]
- URL do repositório: [link]

---

# 🗺️ NAVEGAÇÃO OBSIDIAN - GRAFO DE CONHECIMENTO COMPLETO

> **📌 Navegação bidirecional entre todos os documentos do vault**
> Use `[[Nome do Arquivo]]` para navegar instantaneamente entre os documentos.

---

## 🎯 PONTOS DE ENTRADA (MOCs Principais)

| MOC | Descrição | Link |
|-----|-----------|------|
| **Vault Principal** | Índice geral do projeto | [[Passo_a_passo para criar um projeto]] |
| **Scrum Framework** | 13 etapas do framework | [[Etapa_00_-_Índice_Central e Mapa de Navegação]] |
| **Gestão de Projetos** | 5 especialistas de gestão | [[Equipe_de_Gesão_de_Projetos]] |
| **Desenvolvedores** | 8 especialistas técnicos | [[Equipe_de_Desenvolvedores]] |
| **Documentação** | 3 especialistas de docs | [[Equipe_da_Documentação]] |

---

## 📋 FRAMEWORK SCRUM - 13 ETAPAS

### Fase 1: Setup e Fundação
| Etapa | Documento | Objetivo |
|-------|-----------|----------|
| **00** | [[Etapa_00_-_Índice_Central e Mapa de Navegação]] | Mapa geral de navegação |
| **01** | [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]] | ⚠️ **OBRIGATÓRIO PRIMEIRO** |

### Fase 2: Concepção e Planejamento (Etapas 02-08)
| Etapa | Documento | Objetivo |
|-------|-----------|----------|
| **02** | [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]] | Identificar problema/oportunidade |
| **03** | [[Etapa_03_-_Compreendendo_a_Demanda]] | Análise de requisitos |
| **04** | [[Etapa_04_-_Definindo_a_Visão_do_Produto]] | Declaração de visão |
| **05** | [[Etapa_05_-_Criando_User_Stories]] | Backlog inicial (INVEST) |
| **06** | [[Etapa_06_-_Priorização_do_Backlog]] | MoSCoW, Kano, WSJF |
| **07** | [[Etapa_07_-_Definition_of_Ready (DoR)]] | Critérios de entrada sprint |
| **08** | [[Etapa_08_-_Definition_of_Done (DoD)]] | Critérios de entrega |

### Fase 3: Execução e Melhoria (Etapas 09-12)
| Etapa | Documento | Objetivo |
|-------|-----------|----------|
| **09** | [[Etapa_09_-_Sprint_Planning]] | Plano de sprint, story points |
| **10** | [[Etapa_10_-_Cerimônias_Scrum]] | Daily, Review, Retrospective |
| **11** | [[Etapa_11_-_Métricas_e_KPIs]] | Velocity, burndown, OKRs |
| **12** | [[Etapa_12_-_Melhoria_Contínua (Kaizen)]] | Retrospectivas, adaptação |

---

## 👥 EQUIPE DE GESTÃO DE PROJETOS (5 Agentes)

| Agente | Perfil | Função Principal |
|--------|--------|------------------|
| [[AgileScrumGPT]] | 15+ anos Agile Coach, CSP | Metodologias Ágeis e Scrum |
| [[ProductOwnerGPT]] | Gestão de produto, SEO, SaaS | Definição de MVP Lean |
| [[ScrumMasterTechGPT]] | DevOps, CI/CD, Turborepo | Gestão técnica de sprints |
| [[TechLeadGPT]] | CTO sênior, TypeScript Strict | Arquitetura e governança |
| [[EmpreendiusIA]] | Empreendedor 12 anos, 2 exits | Estratégia de negócios e KPIs |

**MOC da Equipe:** [[Equipe_de_Gesão_de_Projetos]]

---

## 💻 EQUIPE DE DESENVOLVEDORES (8 Agentes)

| Agente | Perfil | Função Principal |
|--------|--------|------------------|
| [[DevPlannerGPT]] | Engenharia de software | Arquitetura e planejamento |
| [[DevExecutorGPT]] | Full-stack, automação | Execução autônoma de código |
| [[DevOpsStackGPT]] | Git/GitHub Flow, Conventional Commits | Infraestrutura e CI/CD |
| [[SaaSArchitectGPT]] | Astro, React, Node, PostgreSQL | Arquitetura SaaS e SEO |
| [[ResponsivoGPT]] | CSS Grid, WCAG AAA, 150k+ terminais | Responsivo e acessibilidade |
| [[VisualDesignOpsGPT]] | Atomic Design, Tailwind | Design System e Visual |
| [[Engine-LP-Qualidade-Maxima-IA]] | Google Ads, Quality Score 10/10 | Landing Pages de alta conversão |
| [[Stack_Tecnológico]] | Astro 6, Tailwind 4, React 19 | Recomendação de Stack 2026 |

**MOC da Equipe:** [[Equipe_de_Desenvolvedores]]

---

## 📝 EQUIPE DE DOCUMENTAÇÃO (3 Agentes)

| Agente | Perfil | Função Principal |
|--------|--------|------------------|
| [[ObsidianArchitectGPT]] | Documentação, wikilinks, MOCs | Arquitetura do Grafo de Conhecimento |
| [[ReadmeGenGPT]] | Technical Writing, GitHub | Documentação Técnica e README |
| [[RepoCreditsAdderGPT]] | Automação, headers de crédito | Automação de créditos em repositórios |

**MOC da Equipe:** [[Equipe_da_Documentação]]

---

## 🔄 FLUXOS DE NAVEGAÇÃO RÁPIDA

### Por Fase do Projeto
```
SETUP → [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]
   ↓
CONCEPÇÃO → [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]] → [[ProductOwnerGPT]] + [[EmpreendiusIA]]
   ↓
ANÁLISE → [[Etapa_03_-_Compreendendo_a_Demanda]] → [[AgileScrumGPT]]
   ↓
VISÃO → [[Etapa_04_-_Definindo_a_Visão_do_Produto]] → [[EmpreendiusIA]] + [[ProductOwnerGPT]]
   ↓
BACKLOG → [[Etapa_05_-_Criando_User_Stories]] → [[ProductOwnerGPT]]
   ↓
PRIORIZAÇÃO → [[Etapa_06_-_Priorização_do_Backlog]] → [[ProductOwnerGPT]]
   ↓
DEFINIÇÕES → [[Etapa_07_-_Definition_of_Ready (DoR)]] + [[Etapa_08_-_Definition_of_Done (DoD)]]
   ↓
EXECUÇÃO → [[Etapa_09_-_Sprint_Planning]] → [[DevPlannerGPT]] + [[DevExecutorGPT]]
   ↓
ENTREGA → [[Etapa_10_-_Cerimônias_Scrum]] → [[ScrumMasterTechGPT]]
   ↓
MÉTRICAS → [[Etapa_11_-_Métricas_e_KPIs]] → [[EmpreendiusIA]]
   ↓
MELHORIA → [[Etapa_12_-_Melhoria_Contínua (Kaizen)]] → [[AgileScrumGPT]]
```

### Por Responsabilidade
| Responsabilidade | Agentes |
|------------------|---------|
| **Metodologia** | [[AgileScrumGPT]], [[ScrumMasterTechGPT]] |
| **Produto** | [[ProductOwnerGPT]], [[EmpreendiusIA]] |
| **Tecnologia** | [[TechLeadGPT]], [[DevPlannerGPT]], [[DevOpsStackGPT]] |
| **Código** | [[DevExecutorGPT]], [[SaaSArchitectGPT]] |
| **Design** | [[VisualDesignOpsGPT]], [[ResponsivoGPT]] |
| **Documentação** | [[ObsidianArchitectGPT]], [[ReadmeGenGPT]], [[RepoCreditsAdderGPT]] |

---

# 📊 TABELA DE DECISÃO: Quando usar cada agente?

| Situação | Agente Principal | Por quê? |
|----------|------------------|----------|
| Definir metodologia Scrum | [[AgileScrumGPT]] | 15+ anos de Agile Coach |
| Criar MVP Lean | [[ProductOwnerGPT]] | Filtro "Lean" rigoroso |
| Configurar CI/CD | [[DevOpsStackGPT]] | Git/GitHub Flow |
| Planejar arquitetura | [[DevPlannerGPT]] | Engenharia de software |
| Executar código | [[DevExecutorGPT]] | Automação total |
| Garantir SEO técnico | [[SaaSArchitectGPT]] | Astro + SEO White-Hat |
| Criar Landing Page Ads | [[Engine-LP-Qualidade-Maxima-IA]] | Quality Score 10/10 |
| Responsivo complexo | [[ResponsivoGPT]] | 150k+ terminais |
| Design System | [[VisualDesignOpsGPT]] | Atomic Design |
| Documentar projeto | [[ObsidianArchitectGPT]] | Grafo de conhecimento |
| Criar README | [[ReadmeGenGPT]] | Technical Writing |
| Adicionar créditos | [[RepoCreditsAdderGPT]] | Automação segura |
| Estratégia de negócio | [[EmpreendiusIA]] | 2 startups exitosas |
| Liderança técnica | [[TechLeadGPT]] | Governança de stack |
| Gestão de sprint | [[ScrumMasterTechGPT]] | DevOps + Scrum |

---

# 🎯 INSTRUÇÕES DE ROLLBACK

## Comandos de Emergência

```bash
# Desfazer último commit
git revert HEAD --no-edit && git push

# Resetar branch para estado seguro
git reset --hard [HASH_SEGURO] && git push --force

# Recuperar arquivo específico
git checkout [HASH] -- [ARQUIVO]

# Reverter merge
git revert -m 1 [HASH_DO_MERGE]
```

---

# 🚀 PRÓXIMOS PASSOS APÓS ESTE DOCUMENTO

## Se você é uma IA iniciando um projeto:

1. **Leia integralmente** este documento
2. **Verifique a etapa atual** no `PROJECT_STATUS.md` (se existir)
3. **Se for novo projeto**: Iniciar pela [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]
4. **Convocar agentes** da etapa atual conforme mapeamento
5. **Manter EQUIPE DE DOCUMENTAÇÃO** ativa durante todo o processo
6. **Registrar todas as ações** no ciclo de execução obrigatório

## Se você é um usuário humano:

Este documento é o **ponto de entrada** para desenvolvimento com IA multi-agente. 
Dispare este prompt na IA de desenvolvimento para que ela entenda:
- Quem são todos os agentes disponíveis
- Como eles se relacionam
- Qual o fluxo de trabalho
- Quando cada um deve ser convocado

---

*Orquestrador Central - Sistema Multi-Agente de Desenvolvimento*
*Versão: 1.0 - 2026*
*Framework Scrum + IA - 17 Agentes Distribuídos em 3 Equipes*

**Tags:** #orquestrador #multi-agente #scrum #framework #ia #gestao-projetos #desenvolvimento
