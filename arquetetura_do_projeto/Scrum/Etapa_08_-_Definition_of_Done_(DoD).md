---
tags: [dod, definition-done, criterios, qualidade]
tipo: nota
status: processado
topico_principal: scrum
---

### Objetivo da Etapa 08:

Esta etapa deve ser executada após [[Etapa_07_-_Definition_of_Ready (DoR)]] e antes de [[Etapa_09_-_Sprint_Planning]].
Estabelecer uma **lista de critérios objetivos e obrigatórios** que uma User Story (ou tarefa) deve atender para ser considerada **completamente finalizada**. O DoD responde à pergunta: **"O que significa 'feito' para o nosso time?"**

> **Diferença fundamental (reforço):**  
> - **Pronto (DoR – Etapa 07)** = a história está madura para **entrar** na Sprint.  
> - **Feito (DoD – Etapa 08)** = a história está **completamente terminada** (codificada, testada, integrada, documentada, em produção – ou pronto para entregar).

---

### O que deve ser feito (checklist da Etapa 08):

#### 1. Entender o Propósito da DoD
- Garantir qualidade consistente em todas as entregas.
- Evitar débito técnico e retrabalho.
- Dar transparência ao Product Owner e stakeholders sobre o que realmente está pronto.
- Servir como checklist antes de mover uma história para "Concluída".

#### 2. Definir Critérios Básicos da DoD (mínimo recomendado)
Os critérios devem ser **verificáveis** (sim/não), **automáticos sempre que possível** e **acordados por todo o time** (devs, QA, PO, Scrum Master).

| Critério | Pergunta de verificação |
|----------|--------------------------|
| **Código implementado** | Todo o código necessário foi escrito e commitado? |
| **Code review realizado** | Pelo menos outro membro do time revisou e aprovou? |
| **Testes unitários passando** | Todos os testes unitários foram escritos e estão verdes (cobertura mínima definida)? |
| **Testes de integração passando** | Se aplicável, os testes de integração foram executados e passaram? |
| **Testes de aceite automatizados ou manuais executados** | Os critérios de aceite da história foram validados (QA ou automação)? |
| **Documentação atualizada** | Documentação de usuário, API ou interna foi atualizada conforme necessário? |
| **Sem débito técnico crítico** | Não foram introduzidas dívidas técnicas que impeçam manutenção futura (ou estão documentadas e aceitas). |
| **Integrado ao branch principal** | O código foi mergeado à branch de integração contínua (ex: main/develop). |
| **Deploy em ambiente de staging/teste** | A história está disponível em ambiente que o PO possa validar. |
| **PO validou (UAT)** | O Product Owner (ou representante) testou e aceitou a história conforme critérios de aceite. |

#### 3. Adaptar o DoD ao Contexto do Projeto
- **Projeto com compliance** (ex: saúde, finanças): adicionar "validação de segurança" e "rastreabilidade".
- **Projeto de infraestrutura**: adicionar "monitoramento configurado" e "rollback testado".
- **MVP rápido**: pode reduzir para "código + testes + PO aceitou" (mas documente os trade-offs).
- **Time com DevOps maduro**: "deploy em produção automaticamente via pipeline".

#### 4. Diferenciar DoD da Sprint vs DoD do Produto
- **DoD da história**: critérios que se aplicam a cada história individualmente.
- **DoD da Sprint**: critérios que se aplicam ao incremento completo (ex: "todas as histórias da Sprint têm DoD atendido" + "regressão executada").
- Recomenda-se começar com o DoD da história e evoluir para o da Sprint.

#### 5. Documentar e Tornar o DoD Visível
- Coloque no mesmo local que o DoR (quadro, wiki, ferramenta ágil).
- Use uma checklist que o time marca antes de mover a história para "Done".

#### 6. Aplicar o DoD Durante o Desenvolvimento
- O desenvolvedor ou QA verifica cada item antes de pedir validação do PO.
- A história só é movida para "Concluída" no quadro quando **todos** os critérios são atendidos.

#### 7. Revisar o DoD na Retrospectiva (a cada 2-3 Sprints)
- Pergunte: "Nosso DoD está garantindo qualidade? O que falta? O que é excesso?"
- Ajuste conforme o time aprende (ex: adicionar "teste de performance" se houver falhas).

---

### Critérios para você saber que a Etapa 08 está bem feito:

- [ ] O time tem uma **lista explícita** de critérios DoD (mínimo 5 itens, ideal 7-10).
- [ ] Os critérios são **objetivos** e **verificáveis** (sim/não, não "mais ou menos").
- [ ] Todo mundo (PO, time, Scrum Master) concorda e segue a DoD.
- [ ] Nenhuma história é considerada "Feita" sem atender a todos os critérios.
- [ ] O DoD é aplicado consistentemente (evidência no quadro/histórico).
- [ ] O time revisa e melhora o DoD periodicamente.

---

### Erros comuns na Etapa 08:

- ❌ **DoD muito vago** (ex: "funciona corretamente" ou "código limpo").
- ❌ **DoD inexistente** (cada um decide o que é "feito" – caos).
- ❌ **DoD irrealista** (ex: "100% de cobertura de testes" sem ferramentas para isso).
- ❌ **Ignorar o DoD** por pressão de prazo (gera débito técnico).
- ❌ **Confundir DoD com critérios de aceite** (critérios de aceite são específicos da história; DoD é global).
- ❌ **PO não participa** (a validação do PO é parte crítica do DoD).

---

### Exemplo prático de DoD (para um time de software):

**Definition of Done – Nossa história só está FEITA quando:**

1. [ ] Código implementado e commitado na branch `develop`.
2. [ ] Code review aprovado por pelo menos 1 colega.
3. [ ] Testes unitários escritos e passando (cobertura mínima 80% nas novas linhas).
4. [ ] Testes de integração (se aplicável) executados e passando.
5. [ ] Critérios de aceite validados pelo QA (testes manuais ou automatizados).
6. [ ] Sem bugs críticos conhecidos (severidade 1 ou 2).
7. [ ] Documentação técnica atualizada (README, swagger, etc.).
8. [ ] Product Owner validou a história em ambiente de staging (UAT).
9. [ ] Deploy para produção realizado (ou pronto para o release da Sprint).
10. [ ] Monitoramento e logs configurados (se aplicável).

---

### Relação com os outros passos:

- **Etapa 05** (User Stories): os critérios de aceite alimentam o DoD (mas DoD é mais amplo).
- **Etapa 07** (DoR): DoR é condição de entrada; DoD é condição de saída.
- **Etapa 09** (Planejamento de Sprint): o time se compromete a entregar histórias atendendo ao DoD.
- **Etapa 10** (Cerimônias): na Sprint Review, só apresentamos histórias que atendem ao DoD.
- **Etapa 11** (Métricas): podemos medir % de histórias que atendem ao DoD no fim da Sprint.
- **Etapa 12** (Melhoria Contínua): a DoD é um dos principais itens de discussão na retrospectiva.

---

### Produto (entregável) da Etapa 08:

> **Documento "Definition of Done (DoD)"** contendo:
> - Lista de critérios (5 a 10 itens)
> - Data da última versão
> - Responsável por verificar cada critério (ex: dev verifica testes, PO valida)
> - Exceções permitidas (ex: documentação pode ser feita na Sprint seguinte, se justificado)
> - Local visível (quadro, wiki, ferramenta)

---

### Resumo para você aplicar agora:

| Ação | Descrição |
|------|-----------|
| 1 | Reúna o time completo (devs, QA, PO, SM). |
| 2 | Liste os problemas de qualidade que já tiveram (bugs em produção, retrabalho, etc.). |
| 3 | Proponha critérios que evitariam esses problemas. |
| 4 | Defina de 5 a 10 critérios objetivos (use a tabela acima como base). |
| 5 | Documente e torne o DoD visível. |
| 6 | Nas próximas Sprints, só mova histórias para "Done" após todos os critérios. |
| 7 | Na retrospectiva, pergunte: "O DoD precisa de ajustes? Estamos cumprindo?" |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central e Mapa de Navegação]] ← Ponto central
- [[Etapa_07_-_Definition_of_Ready (DoR)]] ← Etapa anterior
- [[Etapa_09_-_Sprint_Planning]] ← Próxima etapa

### Framework Scrum
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]
- [[Etapa_03_-_Compreendendo_a_Demanda]]
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_06_-_Priorização_do_Backlog]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua (Kaizen)]]

### Técnico
- [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]

---

tags: #scrum #etapa-08 #dod #definition-of-done #feito
