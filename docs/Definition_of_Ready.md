# Definition of Ready (DoR) - Engenharia de Conteúdo 2026

## Definição
**DoR = Pronto para ENTRAR na Sprint**

Uma User Story só entra em uma Sprint se atender a TODOS os critérios abaixo.

## Critérios Obrigatórios

### 1. Formato Padrão
- [ ] Segue formato "Como [persona/usuário], eu quero [ação/funcionalidade], para que [benefício/valor]"
- [ ] Título claro e descritivo
- [ ] ID único (US-XXX)

### 2. Critérios de Aceite
- [ ] Mínimo 2 critérios de aceite em formato Gherkin (Dado-Quando-Então)
- [ ] Critérios são objetivos e mensuráveis
- [ ] Critérios podem ser validados por QA
- [ ] Não há ambiguidade na definição

### 3. Estimativa
- [ ] Time atribuiu story points (usando Planning Poker)
- [ ] Consenso alcançado sobre estimativa
- [ ] Tamanho adequado (máximo 8 pontos)
- [ ] Esforço é compreensível para todo o time

### 4. Dependências
- [ ] Nenhuma dependência externa bloqueia a história
- [ ] Dependências internas estão identificadas
- [ ] Pré-requisitos técnicos estão claros
- [ ] Recursos necessários estão disponíveis

### 5. Priorização
- [ ] PO confirmou priorização (Must/Should/Could)
- [ ] História está posicionada corretamente no backlog
- [ ] ROI é justificado e compreendido
- [ ] Alinhamento com visão do produto

### 6. Design e Pré-requisitos
- [ ] Protótipo de alta fidelidade aprovado (se aplicável)
- [ ] UX/UI design está finalizado
- [ ] Regras de negócio estão documentadas
- [ ] Requisitos técnicos estão claros

### 7. Testabilidade
- [ ] QA consegue criar cenários de teste
- [ ] Critérios de aceite são testáveis
- [ ] Ambiente de teste está disponível
- [ ] Dados de teste podem ser criados

### 8. Conhecimento Compartilhado
- [ ] Time entende o "porquê" da história
- [ ] PO explicou valor de negócio
- [ ] Desenvolvedores entendem requisitos técnicos
- [ ] Não há perguntas sem resposta

## Checklist de Verificação

### Antes do Sprint Planning
```
[ ] Story está no backlog com priorização definida
[ ] PO validou importância e valor
[ ] Tech Lead revisou viabilidade técnica
[ ] QA validou testabilidade
[ ] Estimativa foi realizada em Planning Poker
[ ] Dependências foram mapeadas
```

### Durante o Sprint Planning
```
[ ] Time discutiu a história em detalhes
[ ] Dúvidas foram esclarecidas
[ ] Tarefas foram decompostas (2-8 horas)
[ ] Capacidade do time foi considerada
[ ] Compromisso foi obtido do time
```

## Exemplo Prático

### User Story: US-001 - Framework Completo
**Status:** READY [x]

#### Formato Padrão
- [x] "Como gerente de projeto, quero acessar o framework completo para iniciar novos projetos rapidamente"

#### Critérios de Aceite
- [x] 3 critérios em Gherkin definidos
- [x] "Dado acesso ao framework, encontro todas as 13 etapas"
- [x] "Dado clique em iniciar, setup é executado automaticamente"
- [x] "Dado setup concluído, recebo confirmação"

#### Estimativa
- [x] 5 story points atribuídos
- [x] Consenso alcançado

#### Dependências
- [x] Nenhuma dependência externa
- [x] Pré-requisitos técnicos claros

#### Priorização
- [x] PO confirmou como "Must"
- [x] ROI de 2.0 justificado

#### Design
- [x] Wireframe aprovado
- [x] Fluxo de usuário definido

#### Testabilidade
- [x] QA pode criar testes automatizados
- [x] Ambiente de teste disponível

#### Conhecimento
- [x] Time entende valor e implementação
- [x] PO explicou benefícios

## Processo de Validação

### 1. Product Owner
- Valida valor de negócio
- Confirma priorização
- Aprova critérios de aceite

### 2. Tech Lead
- Valida viabilidade técnica
- Identifica dependências
- Confirma stack necessário

### 3. QA/Tester
- Valida testabilidade
- Revisa critérios de aceite
- Identifica cenários de teste

### 4. Desenvolvedores
- Validam compreensão
- Estimam esforço
- Identificam riscos técnicos

## Situações Especiais

### Histórias "Spikes"
- [ ] Objetivo claro de aprendizado
- [ ] Tempo máximo definido
- [ ] Critérios de sucesso estabelecidos
- [ ] Resultado esperado documentado

### Histórias "Bugs"
- [ ] Reprodução clara e consistente
- [ ] Impacto avaliado
- [ ] Prioridade de negócio definida
- [ ] Solução proposta (se conhecida)

### Histórias "Technical Debt"
- [ ] Impacto atual documentado
- [ ] Benefício esperado claro
- [ ] Risco de não fazer avaliado
- [ ] Priorização justificada

## Métricas de DoR

### Indicadores de Qualidade
- % de histórias que atendem DoR no Planning
- Tempo médio para tornar uma história "Ready"
- Número de histórias rejeitadas no Planning
- Feedback do time sobre clareza das histórias

### Metas
- 95% das histórias selecionadas atendem DoR
- Tempo máximo para Ready: 2 dias úteis
- Zero histórias rejeitadas por falta de clareza
- Satisfação do time > 8/10

## Revisão e Melhoria

- Revisar DoR a cada Retrospective
- Ajustar critérios baseado em feedback
- Treinar time em boas práticas
- Documentar lições aprendidas

## Próximos Passos
1. Validar DoR com Product Owner e time
2. Implementar checklist em ferramenta de gestão
3. Treinar equipe em critérios DoR
4. Monitorar métricas de qualidade
