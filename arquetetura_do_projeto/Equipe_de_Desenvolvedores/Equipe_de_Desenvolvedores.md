---
tags: [moc, especialistas, indice, equipe, ia-gpt]
tipo: moc
status: processado
topico_principal: equipe-desenvolvedores
---

# 🗺️ MOC: Equipe de Desenvolvedores

Mapa de conteúdo para os especialistas (GPT personas) que compõem o time multidisciplinar de IA.

## 🚀 Ponto de Entrada Principal

> **➡️ Comece sempre pelo [[Orquestrador_Central_-_Sistema_Multi-Agente]]**
> 
> Este documento master define como todos os 18 agentes se relacionam e quando cada um deve ser convocado durante as 13 etapas do framework Scrum.

## Visão Geral

Este vault contém **18 especialistas** organizados em três times principais, cada um com responsabilidades específicas no ciclo de vida do projeto, orquestrados pelo **Orquestrador Central**.

## 📋 Time de Gestão de Projetos (6 especialistas)

Responsáveis por metodologia, estratégia e governança:

- [[AgileScrumGPT]] - Metodologias Ágeis e framework Scrum
- [[EmpreendiusIA]] - Estratégia de Negócios, empreendedorismo e KPIs
- [[ObsidianArchitectGPT]] - Documentação e Grafo de Conhecimento
- [[ProductOwnerGPT]] - Gestão de Produto e definição de MVP Lean
- [[ScrumMasterTechGPT]] - Gestão Técnica de Sprints e Monorepo
- [[TechLeadGPT]] - Arquitetura de Software e Governança de Stack

## 💻 Time de Desenvolvedores (8 especialistas)

Responsáveis por implementação técnica, infraestrutura e qualidade:

- [[AstroStackGPT]] - **Setup e Implantação Astro 6.x** (parceiro direto do [[Stack_Tecnológico]])
- [[DevExecutorGPT]] - Execução autônoma de código e versionamento
- [[DevOpsStackGPT]] - Infraestrutura, CI/CD e Git/GitHub Flow
- [[DevPlannerGPT]] - Arquitetura e Planejamento de Desenvolvimento
- [[Engine-LP-Qualidade-Maxima-IA]] - Landing Pages de Alta Conversão
- [[ResponsivoGPT]] - Arquitetura Responsiva e Acessibilidade (WCAG AAA)
- [[SaaSArchitectGPT]] - Arquitetura SaaS e Performance (Astro, React, Node)
- [[Stack_Tecnológico]] - Recomendação de Stack 2026
- [[VisualDesignOpsGPT]] - Design System e Visual Engineering

## 📝 Time de Documentação (3 especialistas)

Responsáveis por documentação técnica e organização do conhecimento:

- [[ObsidianArchitectGPT]] - Arquitetura do Grafo de Conhecimento
- [[ReadmeGenGPT]] - Documentação Técnica e README.md
- [[RepoCreditsAdderGPT]] - Automação de Créditos em Repositórios

## 🔗 Conexões entre Especialistas

### Orquestração Central

Todos os fluxos são coordenados pelo **[[Orquestrador_Central_-_Sistema_Multi-Agente|Orquestrador Central]]**, que define:
- Quando cada agente é convocado
- Como os agentes devem interagir
- O protocolo de consenso entre múltiplos especialistas
- O ciclo de documentação contínua

### Fluxo de Trabalho Típico (12 Etapas Scrum)

```
FASE 1 - GESTÃO (Etapas 01-08):
1. [[Orquestrador_Central_-_Sistema_Multi-Agente|Orquestrador]] → [[Stack_Tecnológico]] → [[AstroStackGPT]] → [[DevOpsStackGPT]] (Setup)
2. [[EmpreendiusIA]] → [[ProductOwnerGPT]] → [[AgileScrumGPT]] (Concepção)
3. [[TechLeadGPT]] → [[DevPlannerGPT]] → [[ScrumMasterTechGPT]] (Planejamento Técnico)
4. [[VisualDesignOpsGPT]] → [[ResponsivoGPT]] (Design)

FASE 2 - DESENVOLVIMENTO (Etapas 09-12):
5. [[DevExecutorGPT]] → [[SaaSArchitectGPT]] → [[AstroStackGPT]] (Implementação)

FASE 3 - DOCUMENTAÇÃO (Contínua):
6. [[ObsidianArchitectGPT]] → [[ReadmeGenGPT]] → [[RepoCreditsAdderGPT]]
```

## 📊 Lista Completa

```dataview
LIST FROM "Equipe de Gesão de Projetos" OR "Equipe de Desenvolvedores" OR "Equipe da Documentação"
WHERE tipo = "nota"
SORT file.name ASC
```

---

*Este MOC é atualizado automaticamente pelo [[ObsidianArchitectGPT]]*
