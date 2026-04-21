---
tags: [moc, documentacao, indice, equipe, ia-gpt]
tipo: moc
status: processado
topico_principal: equipe-documentacao
---

# 🗺️ MOC: Equipe da Documentação

Mapa de conteúdo para os especialistas de documentação técnica e organização do conhecimento.

## Visão Geral

Esta equipe é responsável pela documentação técnica, arquitetura do grafo de conhecimento e organização do conhecimento do projeto.

## 📝 Especialistas de Documentação

| Agente | Função | Colaboração |
|--------|--------|-------------|
| [[ObsidianArchitectGPT]] | Arquitetura do Grafo de Conhecimento | Estrutura wikilinks, YAML frontmatter, MOCs |
| [[ReadmeGenGPT]] | Documentação Técnica e README.md | Cria READMEs profissionais para GitHub |
| [[RepoCreditsAdderGPT]] | Automação de Créditos em Repositórios | Adiciona headers de crédito nos arquivos |

## 📄 Documentação do Vault

- � **[[README]]** - Documentação completa e estrutura hierárquica do vault

## �🔗 Integração com Outras Equipes

Este time colabora com:
- [[Equipe_de_Desenvolvedores]] - Para documentação técnica do código
- [[Equipe_de_Gesão_de_Projetos]] - Para documentação de processos
- [[Scrum]] - Para documentação das cerimônias e artefatos

### Fluxo de Documentação

```
[[ObsidianArchitectGPT]] → Indexa e estrutura
         ↓
[[ReadmeGenGPT]] → Cria README profissional
         ↓
[[RepoCreditsAdderGPT]] → Adiciona créditos
```

## 📊 Lista Completa

```dataview
LIST FROM "Equipe da Documentação"
WHERE tipo = "nota"
SORT file.name ASC
```

---

*Este MOC é atualizado automaticamente pelo [[ObsidianArchitectGPT]]*
