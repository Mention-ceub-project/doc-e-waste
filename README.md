# 🌱 E-Waste - Plataforma de Gestão de Resíduos Eletrônicos

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React Native](https://img.shields.io/badge/React%20Native-0.72-blue.svg)](https://reactnative.dev/)
[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.2-green.svg)](https://www.djangoproject.com/)

## 📋 Sobre o Projeto

Plataforma mobile (Android) para gestão inteligente de resíduos eletrônicos no Distrito Federal, desenvolvida como Projeto Integrador. A solução conecta usuários a pontos de coleta de ONGs parceiras, promovendo o descarte consciente através de gamificação e análise de impacto ambiental.

### 🎯 Funcionalidades Principais

- **🗺️ Geolocalização**: Mapa interativo com pontos de coleta via Google Maps API
- **📦 Logística On-demand**: Agendamento de coletas para itens volumosos
- **🎮 Gamificação**: Sistema de pontuação baseado em peso e toxicidade dos resíduos
- **📊 Data Intelligence**: Painel de impacto ambiental personalizado
- **📱 Notificações**: Alertas de coletas e atualizações de pontos

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────┐
│   FRONTEND: React Native (Mobile)      │
│   - Visualização de Mapa                │
│   - Registro de Descarte                │
│   - Dashboard de Impacto                │
└──────────────┬──────────────────────────┘
               │ REST API (JSON)
┌──────────────▼──────────────────────────┐
│   BACKEND: Django REST Framework        │
│   - API RESTful                         │
│   - Lógica de Negócios                  │
│   - Cálculo de Distâncias               │
└──────────────┬──────────────────────────┘
               │ SQL Queries
┌──────────────▼──────────────────────────┐
│   DATABASE: PostgreSQL (Supabase)       │
│   - Usuários & Autenticação             │
│   - Pontos de Coleta                    │
│   - Histórico de Descartes              │
└─────────────────────────────────────────┘
```

## 👥 Equipe

| Nome | Papel | Responsabilidades |
|------|-------|-------------------|
| **Daniel** | Líder & Cloud Specialist | Infraestrutura, CI/CD, Deploy |
| **Dayane** | Fullstack Developer | User Stories, Integração Front-Back |
| **Pedro Henrique** | React Developer | UI/UX, Protótipos, Frontend |
| **Medeiros** | Data Scientist | Modelagem de Dados, Analytics |
| **Bryan** | Backend Developer | API, Lógica de Negócios, Algoritmos |

## 🚀 Roadmap do Semestre

### 1️⃣ Fase 1: Concepção e Design (Março - Abril)
- [x] Reuniões com ONG parceira
- [x] Definição de requisitos e SLAs
- [x] User Stories e Backlog
- [x] Protótipo de alta fidelidade (Figma)
- [x] Modelagem do banco de dados

### 2️⃣ Fase 2: Desenvolvimento MVP (Maio - Junho)
- [ ] Frontend React Native
- [ ] Integração Google Maps
- [ ] API Backend (Django)
- [ ] Banco de dados PostgreSQL
- [ ] Algoritmo de cálculo de distância

### 3️⃣ Fase 3: Inteligência e Infraestrutura (Agosto - Outubro)
- [ ] Módulo de agendamento
- [ ] Dashboard para ONG
- [ ] Sistema de recompensas
- [ ] Autenticação JWT
- [ ] Monitoramento e escalabilidade

### 4️⃣ Fase 4: Deploy e Encerramento (Novembro - Dezembro)
- [ ] Testes de carga
- [ ] Deploy em produção
- [ ] Documentação técnica
- [ ] Apresentação de resultados

## 🛠️ Tecnologias

### Frontend
- React Native 0.72+
- React Navigation
- Google Maps SDK
- Axios
- AsyncStorage

### Backend
- Python 3.11+
- Django 4.2+
- Django REST Framework
- PostgreSQL
- Supabase (BaaS)

### DevOps & Cloud
- Docker & Docker Compose
- GitHub Actions (CI/CD)
- AWS/Azure/GCP
- Nginx

## 📦 Estrutura do Projeto

```
e-waste/
├── frontend/               # Aplicativo React Native
│   ├── src/
│   │   ├── components/    # Componentes reutilizáveis
│   │   ├── screens/       # Telas do app
│   │   ├── services/      # Integração com API
│   │   ├── utils/         # Funções auxiliares
│   │   └── assets/        # Imagens, ícones, fontes
│   ├── android/           # Configuração Android
│   ├── ios/               # Configuração iOS
│   └── package.json
│
├── backend/               # API Django
│   ├── api/              # Aplicação principal
│   │   ├── models/       # Modelos de dados
│   │   ├── views/        # Views e ViewSets
│   │   ├── serializers/  # Serializers DRF
│   │   └── urls.py       # Rotas da API
│   ├── core/             # Configurações do projeto
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/                  # Documentação
│   ├── architecture.md
│   ├── api-reference.md
│   └── deployment.md
│
├── .github/
│   └── workflows/        # GitHub Actions
│       ├── ci-frontend.yml
│       ├── ci-backend.yml
│       └── release.yml
│
├── docker-compose.yml
├── .gitignore
├── README.md
└── CONTRIBUTING.md
```

## 🚦 Começando

### Pré-requisitos

- Node.js 18+ e npm/yarn
- Python 3.11+
- Docker e Docker Compose
- Android Studio (para desenvolvimento Android)
- Conta Google Cloud (para Maps API)

### Instalação

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/e-waste.git
cd e-waste
```

2. **Configure as variáveis de ambiente**
```bash
# Backend
cp backend/.env.example backend/.env
# Edite backend/.env com suas credenciais

# Frontend
cp frontend/.env.example frontend/.env
# Adicione sua Google Maps API Key
```

3. **Inicie com Docker Compose**
```bash
docker-compose up -d
```

4. **Ou execute localmente**

**Backend:**
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**Frontend:**
```bash
cd frontend
npm install
npm run android  # ou npm run ios
```

## 🔀 Estratégia de Branches

Seguimos o **Git Flow** adaptado:

- `main` - Código em produção (protegida)
- `develop` - Branch de desenvolvimento principal (protegida)
- `feature/*` - Novas funcionalidades (ex: `feature/mapa-coleta`)
- `bugfix/*` - Correções de bugs
- `release/*` - Preparação para release
- `hotfix/*` - Correções urgentes em produção

### Workflow de Desenvolvimento

```bash
# Criar nova feature
git checkout develop
git pull origin develop
git checkout -b feature/nome-da-feature

# Após desenvolvimento
git add .
git commit -m "feat: descrição da feature"
git push origin feature/nome-da-feature

# Abrir Pull Request para develop
```

## 📝 Convenção de Commits

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - Nova funcionalidade
- `fix:` - Correção de bug
- `docs:` - Documentação
- `style:` - Formatação de código
- `refactor:` - Refatoração
- `test:` - Testes
- `chore:` - Tarefas de manutenção

**Exemplos:**
```bash
feat: adicionar tela de registro de descarte
fix: corrigir cálculo de distância no mapa
docs: atualizar README com instruções de deploy
```

## 🧪 Testes

```bash
# Backend
cd backend
python manage.py test

# Frontend
cd frontend
npm test
```

## 📊 Métricas de Impacto

O sistema calcula automaticamente:

- **CO₂ evitado**: Baseado no peso de metais pesados reciclados
- **Água preservada**: Litros economizados por kg de eletrônicos
- **Energia economizada**: kWh não consumidos na produção
- **Pontuação do usuário**: Gamificação baseada em toxicidade

## 🤝 Contribuindo

Leia nosso [CONTRIBUTING.md](CONTRIBUTING.md) para detalhes sobre nosso código de conduta e processo de submissão de pull requests.

## 📄 Licença

Este projeto está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 📞 Contato

- **Email**: daniel.guimaraess@senoreceub.com
- **LinkedIn**: [Daniel](https://www.linkedin.com/in/daniel-silva-devops/)

## 🙏 Agradecimentos

- ONG parceira pela colaboração
- Universidade pelo suporte ao Projeto Integrador
- Comunidade open-source pelas ferramentas utilizadas

---

**Desenvolvido com 💚 pela equipe E-Waste**