---
tags: [concepcao, alinhamento, produto, stakeholders]
tipo: nota
status: processado
topico_principal: scrum
---

## Protocolo de Execução para IA (Machine Instructions)

> **⚠️ EXECUTAR APÓS [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]]**
> Antes de iniciar [[Etapa_03_-_Compreendendo_a_Demanda]], verifique:
- [ ] Git está configurado e `PROJECT_STATUS.md` existe

Antes de iniciar este passo, verifique:
- [ ] Git está configurado e `PROJECT_STATUS.md` existe
- [ ] Repositório remoto está sincronizado
- [ ] Branch `develop` está ativa

### Ciclo de Execução Obrigatório:

1. **LOG DE INTENÇÃO**: Descreva o que será feito neste passo e seu impacto
2. **EXECUÇÃO**: Siga o checklist abaixo item por item
3. **DOCUMENTAÇÃO**: Atualize `PROJECT_STATUS.md` com progresso
4. **VERSIONAMENTO**: Commits atômicos no padrão Conventional Commits
5. **RELATÓRIO**: Informe status local vs remoto ao final

### Checklist de Pré-condição:
```bash
# Validar setup
git status  # Deve estar clean
git branch --show-current  # Deve ser 'develop' ou 'main'
ls PROJECT_STATUS.md  # Deve existir
```

---

### Objetivo da Etapa 02:
Estabelecer a **razão de ser do projeto** antes de qualquer coleta de demanda, visão ou backlog. É o alinhamento mínimo necessário para justificar o investimento em um projeto Ágil.

### O que deve ser feito (checklist da Etapa 02):

#### 1. Identificar o Problema ou Oportunidade Central
- Responda: **Qual dor ou necessidade real estamos endereçando?**
- Evite soluções nesse momento. Foque no problema.
- Exemplo: "Os vendedores perdem 2 horas por dia preenchendo relatórios manuais."

#### 2. Definir o Product Owner (Dono do Produto)
- Uma única pessoa com autoridade para decidir prioridades e aceitar entregas.
- Responsável por maximizar o valor do produto.
- **Pergunta chave:** Quem tem a visão de negócio e pode tomar decisões rápidas sobre o que fazer?

#### 3. Identificar os Primeiros Usuários ou Clientes
- Quem será o público-alvo inicial (early adopters)?
- Exemplo: "Gestores de vendas da região Sul."

#### 4. Estabelecer uma Métrica de Sucesso Inicial (OKR ou KPI de impacto)
- Defina **uma** métrica que indique se o projeto está valendo a pena.
- Exemplo: "Reduzir o tempo de fechamento de relatórios de vendas de 2h para 15min."

#### 5. Avaliar Viabilidade Mínima (Tempo, Orçamento, Pessoas)
- Responda rapidamente: Temos equipe? Orçamento? Prazo máximo?
- Se não tiver, anote como restrição.

#### 6. Decidir se o Framework Scrum é Apropriado
- Scrum funciona bem para produtos complexos, com requisitos incertos e times pequenos (3-9 pessoas).
- Se o projeto for simples e previsível, talvez Kanban ou outro método seja melhor.

---

### Produto (Entregável) da Etapa 02:

> **Documento de Concepção (1 página no máximo)** contendo:
> 1. Problema/oportunidade (uma frase)
> 2. Nome do Product Owner
> 3. Usuários-alvo iniciais
> 4. Uma métrica de sucesso
> 5. Restrições básicas (prazo, orçamento, pessoas)
> 6. Decisão: "Sim, usaremos Scrum" ou "Não, outro método"

---

### Por que a Etapa 02 é crítico?

Sem ele, você pode:
- Construir algo que ninguém quer (problema mal definido)
- Não ter um PO empoderado (decisões lentas)
- Medir as coisas erradas (sucesso sem métrica)
- Usar Scrum onde não cabe (dogmatismo)

---

### Exemplo prático da Etapa 02 (para um app de entregas):

> **Problema:** Pequenos restaurantes perdem vendas porque não conseguem gerenciar entregas próprias de forma eficiente.  
> **Product Owner:** Joana (sócia do marketplace de restaurantes).  
> **Usuários iniciais:** 5 restaurantes do bairro Jardins.  
> **Métrica:** Reduzir o tempo médio de entrega de 60 para 30 minutos.  
> **Restrições:** 3 meses, time de 4 devs, orçamento R$ 50 mil.  
> **Scrum?** Sim – incerteza sobre rotas, aceitação dos restaurantes, etc.

---

### Depois de concluir a Etapa 02, você está pronto para:

- **[[Etapa_03_-_Compreendendo_a_Demanda]]** - Compreender a demanda em detalhe (com stakeholders, objetivos completos, etc.)
- **[[Etapa_04_-_Definindo_a_Visão_do_Produto]]** - Definir a Visão do Produto (mais elaborada que a concepção)

---

### Resumo para você aplicar agora:

| Ação | Pergunta a responder |
|------|----------------------|
| 1 | Qual problema resolvemos? |
| 2 | Quem é o PO? |
| 3 | Quem são os usuários iniciais? |
| 4 | Qual a métrica de sucesso? |
| 5 | Quais as restrições básicas? |
| 6 | Scrum é adequado? |

---

## Links Relacionados (Obsidian Graph)

### Navegação
- [[Etapa_00_-_Índice_Central e Mapa de Navegação]] ← Ponto central
- [[Etapa_01_-_Setup_Técnico, Versionamento_e_Stack]] ← Etapa anterior
- [[Etapa_03_-_Compreendendo_a_Demanda]] ← Próxima etapa

### Framework Scrum
- [[Etapa_04_-_Definindo_a_Visão_do_Produto]]
- [[Etapa_05_-_Criando_User_Stories]]
- [[Etapa_06_-_Priorização_do_Backlog]]
- [[Etapa_07_-_Definition_of_Ready (DoR)]]
- [[Etapa_08_-_Definition_of_Done (DoD)]]
- [[Etapa_09_-_Sprint_Planning]]
- [[Etapa_10_-_Cerimônias_Scrum]]
- [[Etapa_11_-_Métricas_e_KPIs]]
- [[Etapa_12_-_Melhoria_Contínua (Kaizen)]]

### Técnico

---

tags: #scrum #etapa-02 #concepcao #alinhamento #product-owner
