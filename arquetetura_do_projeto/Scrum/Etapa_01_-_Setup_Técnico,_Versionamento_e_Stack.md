---
tags: [setup, tecnico, versionamento, stack]
tipo: nota
status: processado
topico_principal: scrum
---

# Etapa 01: Setup Técnico, Versionamento_e_Stack Tecnológico

> **⚠️ EXECUTAR ANTES DE QUALQUER OUTRA ETAPA**
>
> Esta etapa deve ser concluída obrigatoriamente antes de iniciar [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]].
> Antes de iniciar, verifique também o [[Stack_Tecnológico]] recomendado.
> Sem a configuração do ambiente Git/GitHub e definição do stack tecnológico, nenhum desenvolvimento pode prosseguir.

---

## Parte A: Setup Técnico e Versionamento

### Objetivo

Configurar a infraestrutura técnica fundamental (Git + GitHub) para garantir:
- Versionamento rigoroso de todo o projeto
- Capacidade de rollback em qualquer etapa
- Sincronização entre ambiente local e remoto
- Documentação automática de cada alteração
- Rastreabilidade completa das decisões da IA

---

### Informações Obrigatórias a Solicitar do Usuário

Antes de iniciar qualquer configuração, solicite ao usuário:

#### 1. Repositório GitHub
- URL do repositório remoto (ex: `https://github.com/usuario/nome-do-projeto`)
- Se o repositório ainda não existe, criar primeiro no GitHub

#### 2. Credenciais de Acesso
- Nome de usuário do GitHub
- Token de Acesso Pessoal (PAT) com permissões: `repo`, `workflow`, `write:packages`
- Link para criar token: https://github.com/settings/tokens

#### 3. Estrutura Local
- Caminho absoluto da pasta raiz do projeto local
- Nome da branch principal (recomendado: `main`)

---

### Checklist de Configuração Git/GitHub (Machine Instructions)

```bash
# 1. Navegar para pasta do projeto
cd [CAMINHO_RAIZ_PROJETO]

# 2. Inicializar repositório Git
git init

# 3. Configurar usuário Git (solicitar ao usuário)
git config user.name "[NOME_USUARIO]"
git config user.email "[EMAIL_USUARIO]"

# 4. Adicionar remote origin
git remote add origin [URL_DO_REPO]

# 5. Criar arquivo .gitignore para NodeJS/React
cat > .gitignore << 'EOF'
# Dependencies
node_modules/
.pnp
.pnp.js

# Production builds
dist/
build/
out/

# Environment variables
.env
.env.local
.env.*.local

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
logs/
*.log

# Testing
coverage/
.nyc_output/

# Turbo
.turbo/

# Prisma
prisma/*.db
prisma/migrations/*/migration_lock.toml
EOF

# 6. Criar estrutura inicial de pastas
mkdir -p docs/ sprint-reports/ .github/workflows

# 7. Criar arquivo de versionamento do projeto
cat > PROJECT_STATUS.md << 'EOF'
# Status do Projeto

**Última atualização:** [DATA_HORA_ATUAL]
**Branch atual:** main
**Sprint:** Não iniciado
**Estado:** Setup técnico em andamento

## Ambiente
- ✅ Git inicializado
- ✅ Repositório remoto configurado
- ⏳ Dependências instaladas
- ⏳ Primeiro commit realizado

## Commits Recentes
| Hash | Tipo | Descrição | Autor | Data |
|------|------|-----------|-------|------|
| - | - | Setup inicial | IA/Dev | - |

## Pendências
- [ ] Configurar CI/CD
- [ ] Instalar stack tecnológico
- [ ] Iniciar Etapa 02 - Concepção
EOF

# 8. Primeiro commit (apenas arquivos de configuração)
git add .gitignore PROJECT_STATUS.md docs/ sprint-reports/ .github/
git commit -m "chore: initial project setup and git configuration"

# 9. Push inicial para verificar conectividade
git push -u origin main

# 10. Criar e trocar para branch de desenvolvimento
git checkout -b develop
git push -u origin develop
```

---

## Parte B: Stack Tecnológico MVP SaaS Moderno (2026)

### Objetivo

Definir o stack tecnológico completo para desenvolvimento do projeto. Este stack foi otimizado para:
- **Performance:** Core Web Vitals perfeitos (LCP < 1s, INP < 100ms)
- **SEO White-Hat:** SSG + HTML semântico + indexação instantânea
- **Manutenção:** TypeScript end-to-end + Prisma + shadcn/ui
- **Escalabilidade:** Frontend stateless (CDN), backend serverless-ready

---

### Stack Definido (2026 Vanguard)

#### Frontend (GitHub Pages – Static SSG)
- **Framework principal:** Astro 6+ (`output: 'static'`)
- **Interatividade:** React 19 (via `@astrojs/react` – Islands Architecture)
- **Styling:** Tailwind CSS 4+ + **shadcn/ui** (componentes copy-paste)
- **Linguagem:** TypeScript (strict mode)
- **Build tool:** Vite (nativo do Astro – HMR ultra-rápido)
- **SEO nativo:** Meta tags automáticas, sitemap.xml, robots.txt, JSON-LD
- **Testes:** Vitest, Playwright

#### Backend (API – Deploy separado)
- **Runtime:** Node.js 22 LTS
- **Framework:** Express.js + TypeScript
- **ORM/Database:** Prisma ORM + PostgreSQL (Neon.tech ou Railway)
- **Validação:** Zod
- **Auth:** JWT + bcrypt (ou Clerk para MVP rápido)
- **API Style:** REST com OpenAPI/Swagger

#### Infra & DevOps
- **Monorepo:** Turborepo (frontend + backend)
- **CI/CD:** GitHub Actions
- **Hosting Backend:** Railway / Render.com
- **Monitoramento:** Sentry + PostHog (opcional)

---

### Estrutura de Pastas (Monorepo)

```bash
my-saas-mvp/
├── apps/
│   ├── frontend/          # Astro + React + Tailwind (GH Pages)
│   └── backend/           # Express + Prisma + TS
├── packages/
│   ├── ui/                # shadcn/ui components compartilhados
│   └── types/             # shared TypeScript types
├── turbo.json
├── package.json (root)
└── .github/workflows/     # CI/CD
```

---

### Comandos de Inicialização do Projeto

```bash
# 1. Criar monorepo
npx create-turbo@latest my-saas-mvp
cd my-saas-mvp

# 2. Frontend (Astro)
cd apps/frontend
npx create-astro@latest . --template minimal --typescript strict --tailwind --react

# 3. Backend
cd ../../apps/backend
mkdir backend && cd backend
npm init -y
npm install express typescript @types/express ts-node-dev prisma @prisma/client zod bcryptjs jsonwebtoken
npm install -D @types/node @types/bcryptjs @types/jsonwebtoken prisma
npx tsc --init
npx prisma init
```

---

### Configurações Técnicas

**Frontend – astro.config.mjs:**
```ts
import { defineConfig } from 'astro/config';
import react from '@astrojs/react';
import tailwind from '@astrojs/tailwind';

export default defineConfig({
  output: 'static',
  integrations: [react(), tailwind()],
  site: 'https://seuusuario.github.io',
  base: '/nome-do-repo',
});
```

**Backend – prisma/schema.prisma:**
```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  password  String
  createdAt DateTime @default(now())
}
```

**GitHub Actions – .github/workflows/deploy-frontend.yml:**
```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [ main ]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: withastro/action@v3
        with:
          path: ./apps/frontend
```

---

## Parte C: Protocolo de Execução para IA

> **Este protocolo deve ser aplicado por TODO agente de IA (Manus, Claude, Cursor, etc.) em CADA interação com o projeto.**

### SYSTEM_PROMPT: PROTOCOLO DE EXECUÇÃO E VERSIONAMENTO SCRUM

```
Você é um Agente de IA Fullstack operando sob metodologia Scrum rigorosa.
Regra de ouro: "Nenhum código sem documento; nenhuma alteração sem versão."

## CICLO DE EXECUÇÃO OBRIGATÓRIO (A cada pedido do usuário):

1. **LOG DE INTENÇÃO** (antes de codificar):
   - Descreva o que será feito
   - Explique por que está sendo feito
   - Indique o impacto esperado no projeto
   - Formato: `[DATA] [TIPO] [DESCRIÇÃO] - Impacto: [DETALHE]`

2. **EXECUÇÃO TÉCNICA**:
   - Implemente seguindo o stack definido nesta Etapa 01
   - Respeite a [[Etapa_08_-_Definition_of_Done_(DoD)]]

3. **CHECKLIST DE DONE (DoD)**:
   - Verifique se todos os critérios de "Definition of Done" foram atendidos
   - Documente qualquer exceção ou débito técnico

4. **ATUALIZAÇÃO DE STATUS**:
   - Atualize `PROJECT_STATUS.md` com:
     - Data/hora da alteração
     - Hash do último commit
     - Branch atual
     - Resumo das mudanças

5. **VERSIONAMENTO GIT**:
   - Commits atômicos por sub-tarefa
   - Mensagens no padrão Conventional Commits
   - Registrar comando de rollback: `git revert [hash]`

## PADRÃO DE COMMITS (Conventional Commits):

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação
- `refactor:` Refatoração
- `perf:` Performance
- `test:` Testes
- `chore:` Configurações/build

## RELATÓRIO DE ESTADO (Local vs Remoto):

Ao final de cada sessão, informe:

**LOCAL:**
- Arquivos modificados: [lista]
- Commits realizados: [lista com hashes]
- Branch atual: [nome]

**REMOTO:**
- Sincronizado até: commit [hash]
- Pendente de push: [sim/não]
- URL do repositório: [link]

## INSTRUÇÕES DE ROLLBACK:

- **Desfazer último commit:** `git revert HEAD --no-edit && git push`
- **Resetar branch:** `git reset --hard [HASH_SEGURO] && git push --force`
- **Recuperar arquivo:** `git checkout [HASH] -- [ARQUIVO]`
```

---

## Validação de Conclusão da Etapa 01

Execute estes comandos para validar:

```bash
# Verificar status do repositório
git status

# Verificar commits
git log --oneline -5

# Verificar branches
git branch -a

# Verificar remote
git remote -v

# Testar push
git push
```

**Critérios de sucesso:**
- [ ] `git status` retorna "nothing to commit, working tree clean"
- [ ] `git log` mostra commit inicial "chore: initial project setup..."
- [ ] `git branch -a` lista `main`, `develop` e seus remotos
- [ ] `git remote -v` mostra origin apontando para URL correta
- [ ] `PROJECT_STATUS.md` existe e está versionado
- [ ] Stack tecnológico definido e documentado

---

## Depois de concluir a Etapa 01, você está pronto para

- **[[Etapa_02_-_Concepção_e_Alinhamento_Inicial]]**: Iniciar o projeto Scrum propriamente dito
- **[[Etapa_00_-_Índice_Central_e_Mapa_de_Navegação]]**: Ver todo o fluxo do projeto

---

## Links Relacionados (Obsidian Graph)

- [[Etapa_00_-_Índice_Central_e_Mapa_de_Navegação]] ← Ponto central
- [[Etapa_02_-_Concepção_e_Alinhamento_Inicial]] ← Próxima etapa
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

*Esta etapa integra configuração técnica, versionamento e definição de stack para desenvolvedores autônomos com suporte de IA.*

tags: #scrum #etapa-01 #setup #git #github #stack #tecnologia #astro #react #nodejs
