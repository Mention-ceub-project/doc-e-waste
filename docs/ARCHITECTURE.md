# 🏗️ Arquitetura do Sistema E-Waste

## 📋 Visão Geral

O E-Waste é uma plataforma mobile para gestão de resíduos eletrônicos construída com arquitetura moderna e escalável, seguindo princípios de Clean Architecture e Domain-Driven Design.

## 🎯 Princípios Arquiteturais

### 1. Separação de Responsabilidades
- Frontend e Backend completamente desacoplados
- Comunicação via API RESTful
- Cada camada tem responsabilidade única e bem definida

### 2. Escalabilidade
- Arquitetura preparada para crescimento horizontal
- Cache distribuído com Redis
- Processamento assíncrono com Celery
- Containerização com Docker

### 3. Manutenibilidade
- Código modular e testável
- Documentação inline
- Padrões de código consistentes
- Versionamento semântico

### 4. Segurança
- Autenticação JWT
- HTTPS obrigatório em produção
- Validação de dados em todas as camadas
- Rate limiting e proteção contra ataques

## 🏛️ Arquitetura de Alto Nível

```
┌─────────────────────────────────────────────────────────────┐
│                     CAMADA DE APRESENTAÇÃO                   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │         React Native Mobile App (Android/iOS)        │  │
│  │                                                       │  │
│  │  • Screens (Telas)                                   │  │
│  │  • Components (Componentes Reutilizáveis)           │  │
│  │  • Navigation (Navegação)                           │  │
│  │  • State Management (Redux/Context)                 │  │
│  │  • Services (Integração com API)                    │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS/REST API
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    CAMADA DE APLICAÇÃO                       │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              Django REST Framework API                │  │
│  │                                                       │  │
│  │  • Views/ViewSets (Endpoints)                        │  │
│  │  • Serializers (Validação/Transformação)            │  │
│  │  • Permissions (Autorização)                        │  │
│  │  • Middleware (Interceptadores)                     │  │
│  │  • Authentication (JWT)                             │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    CAMADA DE DOMÍNIO                         │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                  Business Logic                       │  │
│  │                                                       │  │
│  │  • Models (Entidades de Domínio)                    │  │
│  │  • Services (Lógica de Negócio)                     │  │
│  │  • Validators (Regras de Validação)                 │  │
│  │  • Utils (Funções Auxiliares)                       │  │
│  │  • Algorithms (Cálculos Complexos)                  │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                  CAMADA DE INFRAESTRUTURA                    │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  PostgreSQL  │  │    Redis     │  │   Supabase   │     │
│  │   + PostGIS  │  │    Cache     │  │     BaaS     │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │    Celery    │  │  Google Maps │  │   Firebase   │     │
│  │  Task Queue  │  │     API      │  │     FCM      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

## 📱 Frontend - React Native

### Estrutura de Diretórios

```
frontend/
├── src/
│   ├── components/          # Componentes reutilizáveis
│   │   ├── common/         # Botões, inputs, cards
│   │   ├── map/            # Componentes de mapa
│   │   └── forms/          # Formulários
│   │
│   ├── screens/            # Telas da aplicação
│   │   ├── Home/
│   │   ├── Map/
│   │   ├── Profile/
│   │   ├── Disposal/
│   │   └── History/
│   │
│   ├── navigation/         # Configuração de navegação
│   │   ├── AppNavigator.js
│   │   ├── AuthNavigator.js
│   │   └── TabNavigator.js
│   │
│   ├── services/           # Integração com APIs
│   │   ├── api.js         # Cliente HTTP
│   │   ├── auth.js        # Autenticação
│   │   ├── location.js    # Geolocalização
│   │   └── maps.js        # Google Maps
│   │
│   ├── store/             # Gerenciamento de estado
│   │   ├── slices/        # Redux slices
│   │   ├── actions/       # Actions
│   │   └── reducers/      # Reducers
│   │
│   ├── hooks/             # Custom hooks
│   │   ├── useAuth.js
│   │   ├── useLocation.js
│   │   └── useApi.js
│   │
│   ├── utils/             # Funções auxiliares
│   │   ├── validators.js
│   │   ├── formatters.js
│   │   └── constants.js
│   │
│   ├── assets/            # Recursos estáticos
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   │
│   └── styles/            # Estilos globais
│       ├── colors.js
│       ├── typography.js
│       └── spacing.js
│
├── android/               # Configuração Android
├── ios/                   # Configuração iOS
└── __tests__/            # Testes
```

### Fluxo de Dados

```
User Action → Component → Service → API → Backend
                ↓
            State Update (Redux)
                ↓
            Component Re-render
```

### Principais Bibliotecas

- **React Native**: Framework mobile
- **React Navigation**: Navegação entre telas
- **Redux Toolkit**: Gerenciamento de estado
- **Axios**: Cliente HTTP
- **React Native Maps**: Integração com mapas
- **AsyncStorage**: Armazenamento local
- **React Native Paper**: Componentes UI

## 🔧 Backend - Django

### Estrutura de Diretórios

```
backend/
├── core/                   # Configurações do projeto
│   ├── settings/
│   │   ├── base.py        # Configurações base
│   │   ├── development.py # Desenvolvimento
│   │   ├── production.py  # Produção
│   │   └── testing.py     # Testes
│   ├── urls.py            # URLs principais
│   ├── wsgi.py            # WSGI config
│   └── celery.py          # Celery config
│
├── api/                   # Aplicação principal
│   ├── models/           # Modelos de dados
│   │   ├── user.py
│   │   ├── collection_point.py
│   │   ├── disposal.py
│   │   └── reward.py
│   │
│   ├── serializers/      # Serializers DRF
│   │   ├── user.py
│   │   ├── collection_point.py
│   │   └── disposal.py
│   │
│   ├── views/            # Views e ViewSets
│   │   ├── auth.py
│   │   ├── collection_point.py
│   │   ├── disposal.py
│   │   └── user.py
│   │
│   ├── services/         # Lógica de negócio
│   │   ├── distance_calculator.py
│   │   ├── impact_calculator.py
│   │   ├── reward_system.py
│   │   └── notification_service.py
│   │
│   ├── tasks/            # Tarefas Celery
│   │   ├── email_tasks.py
│   │   ├── notification_tasks.py
│   │   └── analytics_tasks.py
│   │
│   ├── permissions.py    # Permissões customizadas
│   ├── pagination.py     # Paginação
│   ├── filters.py        # Filtros
│   └── urls.py           # URLs da API
│
├── tests/                # Testes
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── scripts/              # Scripts utilitários
├── requirements.txt      # Dependências Python
└── Dockerfile           # Container Docker
```

### Camadas da Aplicação

#### 1. Models (Camada de Dados)
```python
# api/models/disposal.py
from django.contrib.gis.db import models
from django.contrib.auth import get_user_model

User = get_user_model()

class Disposal(models.Model):
    """Modelo para registro de descarte"""
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    collection_point = models.ForeignKey('CollectionPoint', on_delete=models.SET_NULL, null=True)
    weight_kg = models.DecimalField(max_digits=10, decimal_places=2)
    heavy_metal_kg = models.DecimalField(max_digits=10, decimal_places=2)
    points_earned = models.IntegerField(default=0)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        ordering = ['-created_at']
```

#### 2. Serializers (Validação e Transformação)
```python
# api/serializers/disposal.py
from rest_framework import serializers
from api.models import Disposal

class DisposalSerializer(serializers.ModelSerializer):
    user_name = serializers.CharField(source='user.get_full_name', read_only=True)
    
    class Meta:
        model = Disposal
        fields = ['id', 'user', 'user_name', 'weight_kg', 'heavy_metal_kg', 'points_earned', 'created_at']
        read_only_fields = ['points_earned', 'created_at']
    
    def validate_weight_kg(self, value):
        if value <= 0:
            raise serializers.ValidationError("Weight must be positive")
        return value
```

#### 3. Views (Endpoints)
```python
# api/views/disposal.py
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from api.models import Disposal
from api.serializers import DisposalSerializer
from api.services.reward_system import calculate_points

class DisposalViewSet(viewsets.ModelViewSet):
    queryset = Disposal.objects.all()
    serializer_class = DisposalSerializer
    
    def perform_create(self, serializer):
        disposal = serializer.save(user=self.request.user)
        disposal.points_earned = calculate_points(disposal.weight_kg, disposal.heavy_metal_kg)
        disposal.save()
```

#### 4. Services (Lógica de Negócio)
```python
# api/services/impact_calculator.py
from decimal import Decimal

class ImpactCalculator:
    """Calcula o impacto ambiental do descarte"""
    
    CO2_FACTOR = Decimal('2.5')  # kg CO2 por kg de eletrônico
    WATER_FACTOR = Decimal('100')  # litros por kg
    
    @staticmethod
    def calculate_co2_saved(weight_kg: Decimal) -> Decimal:
        return weight_kg * ImpactCalculator.CO2_FACTOR
    
    @staticmethod
    def calculate_water_saved(weight_kg: Decimal) -> Decimal:
        return weight_kg * ImpactCalculator.WATER_FACTOR
```

## 🗄️ Banco de Dados

### Modelo de Dados

```
┌─────────────────┐
│      User       │
├─────────────────┤
│ id (PK)         │
│ email           │
│ name            │
│ phone           │
│ total_points    │
│ created_at      │
└────────┬────────┘
         │
         │ 1:N
         │
┌────────▼────────┐
│    Disposal     │
├─────────────────┤
│ id (PK)         │
│ user_id (FK)    │
│ point_id (FK)   │
│ weight_kg       │
│ heavy_metal_kg  │
│ points_earned   │
│ created_at      │
└────────┬────────┘
         │
         │ N:1
         │
┌────────▼────────────┐
│  CollectionPoint    │
├─────────────────────┤
│ id (PK)             │
│ name                │
│ address             │
│ location (Point)    │
│ phone               │
│ opening_hours       │
│ accepts_types       │
│ is_active           │
└─────────────────────┘

┌─────────────────┐
│   Scheduling    │
├─────────────────┤
│ id (PK)         │
│ user_id (FK)    │
│ pickup_date     │
│ pickup_address  │
│ status          │
│ created_at      │
└─────────────────┘

┌─────────────────┐
│   Reward        │
├─────────────────┤
│ id (PK)         │
│ user_id (FK)    │
│ points_used     │
│ reward_type     │
│ redeemed_at     │
└─────────────────┘
```

### Índices e Otimizações

```sql
-- Índices espaciais para queries geográficas
CREATE INDEX idx_collection_point_location ON collection_point USING GIST (location);

-- Índices para queries frequentes
CREATE INDEX idx_disposal_user_created ON disposal (user_id, created_at DESC);
CREATE INDEX idx_disposal_created ON disposal (created_at DESC);

-- Índice para busca de texto
CREATE INDEX idx_collection_point_name ON collection_point USING GIN (to_tsvector('portuguese', name));
```

## 🔄 Fluxos de Dados Principais

### 1. Registro de Descarte

```
┌──────┐     ┌──────────┐     ┌─────────┐     ┌──────────┐
│ User │────▶│ Frontend │────▶│   API   │────▶│ Database │
└──────┘     └──────────┘     └─────────┘     └──────────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Calculate     │
                            │ Points &      │
                            │ Impact        │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Send          │
                            │ Notification  │
                            │ (Celery)      │
                            └───────────────┘
```

### 2. Busca de Pontos de Coleta

```
┌──────┐     ┌──────────┐     ┌─────────┐
│ User │────▶│ Frontend │────▶│   API   │
└──────┘     └──────────┘     └────┬────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Get User      │
                            │ Location      │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Query PostGIS │
                            │ (Nearby)      │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Calculate     │
                            │ Distances     │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Return        │
                            │ Sorted List   │
                            └───────────────┘
```

### 3. Agendamento de Coleta

```
┌──────┐     ┌──────────┐     ┌─────────┐     ┌──────────┐
│ User │────▶│ Frontend │────▶│   API   │────▶│ Database │
└──────┘     └──────────┘     └────┬────┘     └──────────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Validate      │
                            │ Availability  │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Create        │
                            │ Scheduling    │
                            └───────┬───────┘
                                    │
                                    ▼
                            ┌───────────────┐
                            │ Notify ONG    │
                            │ (Email/SMS)   │
                            └───────────────┘
```

## 🔐 Segurança

### Autenticação e Autorização

```
┌──────────────────────────────────────────────────────────┐
│                    Authentication Flow                    │
└──────────────────────────────────────────────────────────┘

1. Login Request
   POST /api/auth/login
   { "email": "user@example.com", "password": "***" }
   
2. Validate Credentials
   ↓
3. Generate JWT Tokens
   {
     "access": "eyJ0eXAiOiJKV1QiLCJhbGc...",
     "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..."
   }
   
4. Store Tokens (Frontend)
   AsyncStorage.setItem('access_token', token)
   
5. Authenticated Requests
   Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGc...
   
6. Token Refresh (when expired)
   POST /api/auth/refresh
   { "refresh": "eyJ0eXAiOiJKV1QiLCJhbGc..." }
```

### Proteções Implementadas

- **CORS**: Configurado para aceitar apenas origens confiáveis
- **Rate Limiting**: Limite de requisições por IP/usuário
- **SQL Injection**: Proteção via ORM Django
- **XSS**: Sanitização de inputs
- **CSRF**: Tokens CSRF para formulários
- **HTTPS**: Obrigatório em produção

## 📊 Monitoramento e Observabilidade

### Métricas Coletadas

- **Performance**: Tempo de resposta das APIs
- **Erros**: Taxa de erro por endpoint
- **Uso**: Requisições por minuto
- **Recursos**: CPU, memória, disco
- **Negócio**: Descartes por dia, usuários ativos

### Ferramentas

- **Sentry**: Rastreamento de erros
- **Prometheus**: Métricas de sistema
- **Grafana**: Dashboards de visualização
- **ELK Stack**: Logs centralizados

## 🚀 Deploy e Infraestrutura

### Ambientes

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│ Development │────▶│   Staging   │────▶│ Production  │
└─────────────┘     └─────────────┘     └─────────────┘
     Local            AWS/Azure           AWS/Azure
   Docker Compose     Kubernetes          Kubernetes
```

### Pipeline CI/CD

```
Git Push → GitHub Actions → Build → Test → Deploy
                              ↓       ↓       ↓
                           Docker  Unit    Staging
                           Image   Tests   
                                   ↓
                              Integration
                              Tests
                                   ↓
                              Production
                              (Manual Approval)
```

## 📚 Referências

- [Django Documentation](https://docs.djangoproject.com/)
- [React Native Documentation](https://reactnative.dev/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [PostGIS Documentation](https://postgis.net/documentation/)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

**Documentação mantida pela equipe E-Waste 💚**