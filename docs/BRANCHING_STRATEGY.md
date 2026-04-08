# 🌳 Estratégia de Branching - E-Waste

## 📋 Visão Geral

O projeto E-Waste utiliza uma estratégia de branching baseada no **Git Flow**, adaptada para as necessidades da equipe e do projeto. Esta estratégia garante um fluxo de trabalho organizado, facilita a colaboração e mantém a qualidade do código.

## 🎯 Objetivos

- **Isolamento**: Cada feature/bugfix desenvolvida em branch separada
- **Estabilidade**: Branch `main` sempre estável e pronta para produção
- **Integração Contínua**: Branch `develop` para integração constante
- **Rastreabilidade**: Histórico claro de mudanças
- **Colaboração**: Facilitar trabalho em equipe

## 🌿 Estrutura de Branches

### Branches Permanentes

#### 1. `main` (Produção)
- **Propósito**: Código em produção
- **Proteção**: ✅ Protegida (requer PR + aprovação)
- **Deploy**: Automático para produção
- **Merge de**: `release/*` ou `hotfix/*`
- **Nunca**: Fazer commit direto

```bash
# Visualizar branch main
git checkout main
git pull origin main
```

#### 2. `develop` (Desenvolvimento)
- **Propósito**: Integração de features em desenvolvimento
- **Proteção**: ✅ Protegida (requer PR + aprovação)
- **Deploy**: Automático para staging
- **Merge de**: `feature/*`, `bugfix/*`
- **Nunca**: Fazer commit direto

```bash
# Visualizar branch develop
git checkout develop
git pull origin develop
```

### Branches Temporárias

#### 3. `feature/*` (Novas Funcionalidades)

**Nomenclatura**: `feature/descricao-curta-kebab-case`

**Exemplos**:
- `feature/mapa-pontos-coleta`
- `feature/sistema-pontuacao`
- `feature/agendamento-coleta`
- `feature/dashboard-usuario`

**Ciclo de Vida**:
```bash
# 1. Criar feature branch
git checkout develop
git pull origin develop
git checkout -b feature/mapa-pontos-coleta

# 2. Desenvolver
git add .
git commit -m "feat: adicionar visualização de mapa"
git commit -m "feat: implementar filtro de pontos"

# 3. Push para remoto
git push origin feature/mapa-pontos-coleta

# 4. Abrir Pull Request para develop
# (via GitHub interface)

# 5. Após merge, deletar branch
git checkout develop
git pull origin develop
git branch -d feature/mapa-pontos-coleta
git push origin --delete feature/mapa-pontos-coleta
```

**Responsáveis**:
- **Pedro**: Features de frontend
- **Dayane**: Features fullstack
- **Bryan**: Features de backend
- **Medeiros**: Features de analytics

#### 4. `bugfix/*` (Correção de Bugs)

**Nomenclatura**: `bugfix/descricao-do-bug`

**Exemplos**:
- `bugfix/calculo-distancia-incorreto`
- `bugfix/crash-ao-carregar-mapa`
- `bugfix/autenticacao-jwt-expirando`

**Ciclo de Vida**:
```bash
# 1. Criar bugfix branch
git checkout develop
git pull origin develop
git checkout -b bugfix/calculo-distancia-incorreto

# 2. Corrigir bug
git add .
git commit -m "fix: corrigir fórmula de Haversine"

# 3. Adicionar testes
git commit -m "test: adicionar testes para cálculo de distância"

# 4. Push e PR
git push origin bugfix/calculo-distancia-incorreto
# Abrir PR para develop
```

#### 5. `release/*` (Preparação para Release)

**Nomenclatura**: `release/v{major}.{minor}.{patch}`

**Exemplos**:
- `release/v1.0.0`
- `release/v1.1.0`
- `release/v2.0.0`

**Ciclo de Vida**:
```bash
# 1. Criar release branch (Daniel)
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# 2. Ajustes finais
# - Atualizar versões
# - Atualizar CHANGELOG
# - Testes finais
git commit -m "chore: preparar release v1.0.0"

# 3. Merge para main
git checkout main
git merge --no-ff release/v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin main --tags

# 4. Merge de volta para develop
git checkout develop
git merge --no-ff release/v1.0.0
git push origin develop

# 5. Deletar branch
git branch -d release/v1.0.0
git push origin --delete release/v1.0.0
```

**Responsável**: Daniel (Líder)

#### 6. `hotfix/*` (Correções Urgentes em Produção)

**Nomenclatura**: `hotfix/descricao-urgente`

**Exemplos**:
- `hotfix/falha-critica-autenticacao`
- `hotfix/crash-app-android`
- `hotfix/vazamento-dados`

**Ciclo de Vida**:
```bash
# 1. Criar hotfix branch (a partir de main!)
git checkout main
git pull origin main
git checkout -b hotfix/falha-critica-autenticacao

# 2. Corrigir problema
git add .
git commit -m "fix: corrigir validação de token JWT"

# 3. Merge para main
git checkout main
git merge --no-ff hotfix/falha-critica-autenticacao
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git push origin main --tags

# 4. Merge para develop
git checkout develop
git merge --no-ff hotfix/falha-critica-autenticacao
git push origin develop

# 5. Deletar branch
git branch -d hotfix/falha-critica-autenticacao
git push origin --delete hotfix/falha-critica-autenticacao
```

**Responsável**: Daniel (Líder) ou desenvolvedor designado

## 📊 Fluxo Visual

```
main     ──●────────────────●────────────●──────▶
           │                │            │
           │            v1.0.0        v1.0.1
           │                │            │
           │                │      ┌─────┴─────┐
           │                │      │  hotfix/  │
           │                │      └─────┬─────┘
           │                │            │
develop  ──●──┬──┬──┬──┬───●────────────●──────▶
              │  │  │  │   │
              │  │  │  │   └──────┐
              │  │  │  │   release/v1.0.0
              │  │  │  │
         ┌────┘  │  │  └────┐
    feature/A    │  │  feature/C
                 │  │
            bugfix/B │
                    │
               feature/D
```

## 👥 Responsabilidades por Membro

### Daniel (Líder & Cloud Specialist)
- Gerenciar branches `main` e `develop`
- Criar e gerenciar `release/*`
- Gerenciar `hotfix/*` críticos
- Revisar PRs importantes
- Configurar proteções de branches

### Dayane (Fullstack Developer)
- Features fullstack (`feature/*`)
- Integração frontend-backend
- Revisar PRs de features
- Bugfixes gerais

### Pedro Henrique (React Developer)
- Features de frontend (`feature/*`)
- Bugfixes de UI/UX
- Revisar PRs de frontend

### Bryan (Backend Developer)
- Features de backend (`feature/*`)
- Bugfixes de API
- Revisar PRs de backend

### Medeiros (Data Scientist)
- Features de analytics (`feature/*`)
- Algoritmos e cálculos
- Revisar PRs de dados

## 🔒 Proteções de Branches

### Configuração no GitHub

#### Branch `main`
```yaml
Proteções:
  - Require pull request reviews (1 aprovação mínima)
  - Require status checks to pass (CI/CD)
  - Require branches to be up to date
  - Include administrators: No
  - Restrict who can push: Daniel
  - Allow force pushes: No
  - Allow deletions: No
```

#### Branch `develop`
```yaml
Proteções:
  - Require pull request reviews (1 aprovação mínima)
  - Require status checks to pass (CI/CD)
  - Require branches to be up to date
  - Include administrators: No
  - Allow force pushes: No
  - Allow deletions: No
```

### Configurar Proteções

```bash
# Via GitHub CLI
gh api repos/:owner/:repo/branches/main/protection \
  --method PUT \
  --field required_status_checks='{"strict":true,"contexts":["ci/backend","ci/frontend"]}' \
  --field enforce_admins=false \
  --field required_pull_request_reviews='{"required_approving_review_count":1}' \
  --field restrictions=null
```

## 📝 Convenções de Nomenclatura

### Branches

| Tipo | Formato | Exemplo |
|------|---------|---------|
| Feature | `feature/descricao-kebab-case` | `feature/mapa-coleta` |
| Bugfix | `bugfix/descricao-do-bug` | `bugfix/crash-mapa` |
| Release | `release/vX.Y.Z` | `release/v1.0.0` |
| Hotfix | `hotfix/descricao-urgente` | `hotfix/falha-auth` |

### Commits

Seguir [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé opcional]
```

**Tipos**:
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Documentação
- `style`: Formatação
- `refactor`: Refatoração
- `test`: Testes
- `chore`: Manutenção

**Exemplos**:
```bash
feat(frontend): adicionar tela de mapa
fix(backend): corrigir cálculo de distância
docs: atualizar README com instruções
refactor(api): simplificar serializer de usuário
test(services): adicionar testes para ImpactCalculator
```

## 🔄 Workflows Comuns

### Workflow 1: Desenvolver Nova Feature

```bash
# 1. Atualizar develop
git checkout develop
git pull origin develop

# 2. Criar feature branch
git checkout -b feature/nova-funcionalidade

# 3. Desenvolver (commits frequentes)
git add .
git commit -m "feat: implementar parte 1"
git commit -m "feat: implementar parte 2"
git commit -m "test: adicionar testes"

# 4. Manter atualizado com develop
git fetch origin
git rebase origin/develop

# 5. Push
git push origin feature/nova-funcionalidade

# 6. Abrir PR no GitHub
# 7. Aguardar review e aprovação
# 8. Merge (squash and merge recomendado)
# 9. Deletar branch
```

### Workflow 2: Corrigir Bug

```bash
# 1. Criar bugfix branch
git checkout develop
git pull origin develop
git checkout -b bugfix/nome-do-bug

# 2. Corrigir e testar
git add .
git commit -m "fix: corrigir problema X"
git commit -m "test: adicionar teste de regressão"

# 3. Push e PR
git push origin bugfix/nome-do-bug
# Abrir PR para develop
```

### Workflow 3: Preparar Release

```bash
# 1. Criar release branch (Daniel)
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# 2. Atualizar versões
# - frontend/package.json
# - backend/version.py
# - android/app/build.gradle

# 3. Atualizar CHANGELOG
git add .
git commit -m "chore: preparar release v1.0.0"

# 4. Testes finais
npm test
python manage.py test

# 5. Merge para main
git checkout main
git merge --no-ff release/v1.0.0
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin main --tags

# 6. Merge para develop
git checkout develop
git merge --no-ff release/v1.0.0
git push origin develop

# 7. Deletar branch
git branch -d release/v1.0.0
```

### Workflow 4: Hotfix Urgente

```bash
# 1. Criar hotfix (a partir de main!)
git checkout main
git pull origin main
git checkout -b hotfix/problema-critico

# 2. Corrigir rapidamente
git add .
git commit -m "fix: corrigir problema crítico"

# 3. Merge para main
git checkout main
git merge --no-ff hotfix/problema-critico
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git push origin main --tags

# 4. Merge para develop
git checkout develop
git merge --no-ff hotfix/problema-critico
git push origin develop

# 5. Deletar branch
git branch -d hotfix/problema-critico
```

## 🚫 Práticas a Evitar

❌ **NÃO fazer commit direto em `main` ou `develop`**
```bash
# ERRADO
git checkout main
git commit -m "fix: correção rápida"  # ❌
```

❌ **NÃO fazer force push em branches compartilhadas**
```bash
# ERRADO
git push --force origin develop  # ❌
```

❌ **NÃO manter branches antigas**
```bash
# Deletar branches após merge
git branch -d feature/antiga
git push origin --delete feature/antiga
```

❌ **NÃO usar nomes genéricos**
```bash
# ERRADO
git checkout -b fix  # ❌
git checkout -b temp  # ❌
git checkout -b test  # ❌

# CORRETO
git checkout -b bugfix/corrigir-calculo-distancia  # ✅
```

## ✅ Boas Práticas

✅ **Commits pequenos e frequentes**
```bash
git commit -m "feat: adicionar componente de mapa"
git commit -m "feat: adicionar marcadores no mapa"
git commit -m "style: ajustar espaçamento do mapa"
```

✅ **Manter branch atualizada**
```bash
# Regularmente
git fetch origin
git rebase origin/develop
```

✅ **Testar antes de fazer PR**
```bash
npm test
npm run lint
```

✅ **Descrever bem os PRs**
```markdown
## Descrição
Implementa visualização de mapa com pontos de coleta

## Mudanças
- Adiciona componente MapView
- Integra Google Maps API
- Implementa filtro de pontos

## Testes
- [x] Testes unitários
- [x] Testes de integração
- [x] Testado em Android
```

## 📚 Recursos

- [Git Flow Original](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

## 🆘 Ajuda

Dúvidas sobre branching? Entre em contato:
- **Daniel** (Líder): Para questões de release e hotfix
- **Equipe**: Para questões de features e bugfixes

---

**Estratégia mantida pela equipe E-Waste 💚**