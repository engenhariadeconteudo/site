# Sprint Planning - Engenharia de Conteúdo 2026

## Informações da Sprint
- **Sprint Number:** [NÚMERO]
- **Duração:** 2 semanas
- **Período:** [DATA INÍCIO] - [DATA FIM]
- **Sprint Goal:** [OBJETIVO DA SPRINT EM UMA FRASE]

## Participantes
- Product Owner: [NOME]
- Scrum Master: [NOME]
- Desenvolvedores: [LISTA]
- QA/Testers: [LISTA]

## Capacidade do Time
### Cálculo
```
Capacidade = (Devs + QAs) × (horas úteis/dia × dias úteis) - (horas cerimônias)

Exemplo: 5 devs × 6h/dia × 10 dias - 30h = 270h disponíveis
```

### Capacidade Real
- **Total de Pessoas:** [NÚMERO]
- **Horas Úteis por Dia:** [NÚMERO]
- **Dias Úteis:** [NÚMERO]
- **Horas de Cerimônias:** [NÚMERO]
- **Capacidade Total:** [NÚMERO] horas

## Seleção de Histórias

### Backlog Considerado
| ID | User Story | Prioridade | Story Points | DoD Status |
|----|------------|------------|--------------|------------|
| US-XXX | [Título] | [Must/Should] | [PTS] | [Ready/Not Ready] |

### Histórias Selecionadas
| ID | User Story | Story Points | Risco | Dependências |
|----|------------|--------------|-------|--------------|
| US-003 | Repositório Git configurado | 3 | Baixo | Nenhuma |
| US-001 | Framework completo acessível | 5 | Médio | US-003 |
| US-002 | Ambiente Astro 6+ configurado | 8 | Alto | US-001 |

### Total de Pontos: [NÚMERO]

## Decomposição em Tarefas

### US-003: Repositório Git Configurado (3 pts)
| Tarefa | Responsável | Estimativa (horas) | Status |
|--------|-------------|-------------------|---------|
| Configurar usuário Git | Dev1 | 1 | To Do |
| Criar .gitignore | Dev1 | 1 | To Do |
| Criar estrutura de pastas | Dev1 | 2 | To Do |
| Primeiro commit | Dev1 | 1 | To Do |
| Criar branch develop | Dev1 | 1 | To Do |

### US-001: Framework Completo Acessível (5 pts)
| Tarefa | Responsável | Estimativa (horas) | Status |
|--------|-------------|-------------------|---------|
| Criar interface principal | Frontend | 8 | To Do |
| Implementar navegação | Frontend | 4 | To Do |
| Configurar routing | Frontend | 4 | To Do |
| Testes unitários | QA | 6 | To Do |
| Code review | Tech Lead | 2 | To Do |

### US-002: Ambiente Astro 6+ Configurado (8 pts)
| Tarefa | Responsável | Estimativa (horas) | Status |
|--------|-------------|-------------------|---------|
| Instalar Astro 6+ | DevOps | 2 | To Do |
| Configurar Tailwind 4+ | Frontend | 6 | To Do |
| Setup React 19 Islands | Frontend | 8 | To Do |
| Configurar TypeScript | Frontend | 4 | To Do |
| Testes de integração | QA | 8 | To Do |
| Documentação setup | Tech Writer | 4 | To Do |

## Identificação de Riscos

### Riscos Técnicos
| Risco | Probabilidade | Impacto | Plano de Mitigação |
|-------|----------------|---------|-------------------|
| Incompatibilidade Astro 6+ | Média | Alta | Testar em ambiente isolado primeiro |
| Performance baixa | Baixa | Média | Implementar benchmarks |
| Problemas de routing | Baixa | Alta | Documentar fallback |

### Riscos de Processo
| Risco | Probabilidade | Impacto | Plano de Mitigação |
|-------|----------------|---------|-------------------|
| Dependência externa | Baixa | Alta | Contato antecipado |
| Doença de membro chave | Baixa | Média | Cross-training |
| Mudança de requisito | Média | Média | Buffer de 20% |

## Métricas da Sprint

### Velocidade Esperada
- **Story Points:** [NÚMERO]
- **Histórias:** [NÚMERO]
- **Taxa de Entrega:** [%]

### KPIs a Monitorar
- Velocity (pontos por Sprint)
- Lead Time (tempo total)
- Cycle Time (tempo de desenvolvimento)
- Taxa de bugs pós-release
- Satisfação do PO

## Compromisso do Time

### Declaração de Compromisso
"Nós, como time, nos comprometemos a entregar as histórias selecionadas nesta Sprint, seguindo nosso Definition of Done, e a alcançar nossa meta: [META DA SPRINT]"

### Assinaturas
- Product Owner: __________________
- Scrum Master: ___________________
- Desenvolvedores: _________________

## Plano de Comunicação

### Daily Scrum
- **Horário:** [HORÁRIO]
- **Duração:** 15 minutos
- **Formato:** Presencial/Virtual

### Stakeholder Updates
- **Frequência:** 2x por semana
- **Formato:** Email resumo
- **Conteúdo:** Progresso, bloqueios, próximos passos

## Critérios de Sucesso

### Técnicos
- [ ] Todas as histórias atendem DoD
- [ ] Zero bugs críticos em produção
- [ ] Performance dentro dos limites
- [ ] Testes com cobertura >= 80%

### de Negócio
- [ ] PO validou todas as entregas
- [ ] Valor de negócio entregue
- [ ] Stakeholders satisfeitos
- [ ] Métricas de ROI positivas

### de Time
- [ ] Sem burnout
- [ ] Colaboração efetiva
- [ ] Aprendizado contínuo
- [ ] Melhoria de processo

## Backup Plan

### Se Capacity Reduzida em 20%
- [ ] Mover US-002 para próxima Sprint
- [ ] Focar em US-003 e US-001
- [ ] Reduz escopo não crítico

### Se Issue Crítica Bloqueia
- [ ] Identificar workaround
- [ ] Comunicar stakeholders
- [ ] Replanear se necessário

## Anexos

### Backlog Refinement Results
- Histórias detalhadas
- Estimativas atualizadas
- Dependências mapeadas

### Technical Architecture Decisions
- Stack escolhido
- Padrões definidos
- Decisões documentadas

## Próximos Passos

### Durante a Sprint
1. Executar Daily Scrum diariamente
2. Monitorar progresso no burndown
3. Gerenciar impedimentos rapidamente
4. Manter comunicação com stakeholders

### Ao Final da Sprint
1. Preparar Sprint Review
2. Coletar feedback
3. Realizar Retrospective
4. Planejar próxima Sprint

---
**Documento Atualizado:** [DATA]
**Próxima Revisão:** [DATA]
