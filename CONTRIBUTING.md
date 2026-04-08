# 🤝 Guia de Contribuição - E-Waste

Obrigado por considerar contribuir com o projeto E-Waste! Este documento fornece diretrizes para garantir um processo de desenvolvimento colaborativo e eficiente.

## 📋 Índice

- [Código de Conduta](#código-de-conduta)
- [Como Contribuir](#como-contribuir)
- [Estratégia de Branches](#estratégia-de-branches)
- [Padrões de Código](#padrões-de-código)
- [Convenção de Commits](#convenção-de-commits)
- [Pull Requests](#pull-requests)
- [Revisão de Código](#revisão-de-código)

## 📜 Código de Conduta

### Nossos Compromissos

- Respeitar todos os membros da equipe
- Aceitar críticas construtivas
- Focar no que é melhor para o projeto
- Demonstrar empatia com outros colaboradores

### Comportamentos Inaceitáveis

- Uso de linguagem ou imagens sexualizadas
- Comentários insultuosos ou depreciativos
- Assédio público ou privado
- Publicação de informações privadas sem permissão

## 🚀 Como Contribuir

### 1. Configuração do Ambiente

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/e-waste.git
cd e-waste

# Configure o ambiente de desenvolvimento
# Veja README.md para instruções detalhadas
```

### 2. Escolha uma Tarefa

- Verifique as [Issues](https://github.com/seu-usuario/e-waste/issues) abertas
- Procure por labels: `good first issue`, `help wanted`, `bug`, `enhancement`
- Comente na issue que deseja trabalhar para evitar duplicação

### 3. Crie uma Branch

```bash
# Atualize a branch develop
git checkout develop
git pull origin develop

# Crie sua branch seguindo a convenção
git checkout -b feature/nome-da-feature
# ou
git checkout -b bugfix/nome-do-bug
```

### 4. Desenvolva

- Escreva código limpo e bem documentado
- Adicione testes quando aplicável
- Siga os padrões de código da equipe
- Faça commits frequentes e descritivos

### 5. Teste

```bash
# Backend
cd backend
python manage.py test

# Frontend
cd frontend
npm test
npm run lint
```

### 6. Submeta um Pull Request

- Push sua branch para o repositório
- Abra um Pull Request para `develop`
- Preencha o template de PR completamente
- Aguarde a revisão da equipe

## 🌳 Estratégia de Branches

Seguimos uma versão adaptada do **Git Flow**:

### Branches Principais

#### `main`
- **Propósito**: Código em produção
- **Proteção**: ✅ Protegida
- **Merge**: Apenas via Pull Request de `release/*` ou `hotfix/*`
- **Deploy**: Automático para produção

#### `develop`
- **Propósito**: Branch de integração para desenvolvimento
- **Proteção**: ✅ Protegida
- **Merge**: Apenas via Pull Request de `feature/*` ou `bugfix/*`
- **Deploy**: Automático para ambiente de staging

### Branches de Suporte

#### `feature/*`
- **Propósito**: Desenvolvimento de novas funcionalidades
- **Origem**: `develop`
- **Destino**: `develop`
- **Nomenclatura**: `feature/descricao-curta`
- **Exemplos**:
  - `feature/mapa-pontos-coleta`
  - `feature/sistema-pontuacao`
  - `feature/agendamento-coleta`

#### `bugfix/*`
- **Propósito**: Correção de bugs em desenvolvimento
- **Origem**: `develop`
- **Destino**: `develop`
- **Nomenclatura**: `bugfix/descricao-do-bug`
- **Exemplos**:
  - `bugfix/calculo-distancia`
  - `bugfix/autenticacao-jwt`

#### `release/*`
- **Propósito**: Preparação para nova versão
- **Origem**: `develop`
- **Destino**: `main` e `develop`
- **Nomenclatura**: `release/v1.0.0`
- **Atividades**:
  - Ajustes finais
  - Atualização de versão
  - Documentação de release notes

#### `hotfix/*`
- **Propósito**: Correções urgentes em produção
- **Origem**: `main`
- **Destino**: `main` e `develop`
- **Nomenclatura**: `hotfix/descricao-urgente`
- **Exemplos**:
  - `hotfix/falha-autenticacao`
  - `hotfix/crash-mapa`

### Workflow Completo

```bash
# 1. Nova Feature
git checkout develop
git pull origin develop
git checkout -b feature/minha-feature

# Desenvolva...
git add .
git commit -m "feat: adicionar funcionalidade X"
git push origin feature/minha-feature

# Abra PR para develop

# 2. Release
git checkout develop
git pull origin develop
git checkout -b release/v1.0.0

# Ajustes finais...
git commit -m "chore: preparar release v1.0.0"
git push origin release/v1.0.0

# Abra PR para main E develop

# 3. Hotfix
git checkout main
git pull origin main
git checkout -b hotfix/correcao-critica

# Corrija...
git commit -m "fix: corrigir bug crítico"
git push origin hotfix/correcao-critica

# Abra PR para main E develop
```

## 💻 Padrões de Código

### Frontend (React Native)

#### Estrutura de Componentes

```javascript
// src/components/MapView/index.js
import React, { useState, useEffect } from 'react';
import { View, Text, StyleSheet } from 'react-native';
import PropTypes from 'prop-types';

/**
 * Componente de visualização de mapa
 * @param {Object} props - Propriedades do componente
 * @param {Array} props.markers - Lista de marcadores
 */
const MapView = ({ markers }) => {
  const [selectedMarker, setSelectedMarker] = useState(null);

  useEffect(() => {
    // Lógica de inicialização
  }, []);

  return (
    <View style={styles.container}>
      {/* Conteúdo */}
    </View>
  );
};

MapView.propTypes = {
  markers: PropTypes.array.isRequired,
};

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
});

export default MapView;
```

#### Convenções

- **Componentes**: PascalCase (`MapView`, `UserProfile`)
- **Arquivos**: PascalCase para componentes (`MapView.js`)
- **Funções**: camelCase (`handlePress`, `fetchData`)
- **Constantes**: UPPER_SNAKE_CASE (`API_BASE_URL`)
- **Hooks customizados**: Prefixo `use` (`useLocation`, `useAuth`)

#### ESLint

```bash
# Verificar código
npm run lint

# Corrigir automaticamente
npm run lint:fix
```

### Backend (Django/Python)

#### Estrutura de Views

```python
# api/views/collection_point.py
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from django.contrib.gis.measure import D
from django.contrib.gis.geos import Point

from api.models import CollectionPoint
from api.serializers import CollectionPointSerializer


class CollectionPointViewSet(viewsets.ModelViewSet):
    """
    ViewSet para gerenciar pontos de coleta.
    
    Endpoints:
    - GET /api/collection-points/ - Listar todos
    - POST /api/collection-points/ - Criar novo
    - GET /api/collection-points/{id}/ - Detalhes
    - PUT /api/collection-points/{id}/ - Atualizar
    - DELETE /api/collection-points/{id}/ - Remover
    - GET /api/collection-points/nearby/ - Pontos próximos
    """
    
    queryset = CollectionPoint.objects.all()
    serializer_class = CollectionPointSerializer
    
    @action(detail=False, methods=['get'])
    def nearby(self, request):
        """
        Retorna pontos de coleta próximos à localização fornecida.
        
        Query params:
        - lat: Latitude
        - lng: Longitude
        - radius: Raio em km (padrão: 5)
        """
        lat = request.query_params.get('lat')
        lng = request.query_params.get('lng')
        radius = float(request.query_params.get('radius', 5))
        
        if not lat or not lng:
            return Response(
                {'error': 'Latitude e longitude são obrigatórios'},
                status=status.HTTP_400_BAD_REQUEST
            )
        
        user_location = Point(float(lng), float(lat), srid=4326)
        nearby_points = CollectionPoint.objects.filter(
            location__distance_lte=(user_location, D(km=radius))
        ).distance(user_location).order_by('distance')
        
        serializer = self.get_serializer(nearby_points, many=True)
        return Response(serializer.data)
```

#### Convenções

- **Classes**: PascalCase (`CollectionPoint`, `UserProfile`)
- **Funções/Métodos**: snake_case (`calculate_distance`, `get_nearby_points`)
- **Constantes**: UPPER_SNAKE_CASE (`MAX_DISTANCE`, `DEFAULT_RADIUS`)
- **Variáveis privadas**: Prefixo `_` (`_internal_method`)

#### PEP 8

```bash
# Verificar código
flake8 .

# Formatar código
black .

# Ordenar imports
isort .
```

### Banco de Dados

#### Nomenclatura de Tabelas e Campos

- **Tabelas**: snake_case, plural (`collection_points`, `user_profiles`)
- **Campos**: snake_case (`created_at`, `user_id`)
- **Chaves estrangeiras**: Sufixo `_id` (`user_id`, `point_id`)

#### Migrations

```bash
# Criar migration
python manage.py makemigrations

# Aplicar migrations
python manage.py migrate

# Nomear migrations descritivamente
python manage.py makemigrations --name add_toxicity_field_to_waste
```

## 📝 Convenção de Commits

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/).

### Formato

```
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé opcional]
```

### Tipos

- **feat**: Nova funcionalidade
- **fix**: Correção de bug
- **docs**: Documentação
- **style**: Formatação (não afeta lógica)
- **refactor**: Refatoração de código
- **perf**: Melhoria de performance
- **test**: Adição ou correção de testes
- **chore**: Tarefas de manutenção
- **ci**: Mudanças em CI/CD
- **build**: Mudanças no sistema de build

### Exemplos

```bash
# Feature simples
feat: adicionar tela de registro de descarte

# Feature com escopo
feat(frontend): implementar mapa de pontos de coleta

# Bug fix
fix: corrigir cálculo de distância no algoritmo Haversine

# Breaking change
feat!: alterar estrutura da API de pontos de coleta

BREAKING CHANGE: O endpoint /api/points agora retorna coordenadas em formato GeoJSON
```

### Regras

- Use o imperativo ("adicionar" não "adicionado")
- Primeira linha com no máximo 72 caracteres
- Corpo do commit opcional para explicações detalhadas
- Referencie issues quando aplicável: `Closes #123`

## 🔍 Pull Requests

### Template de PR

Ao abrir um Pull Request, preencha o template:

```markdown
## Descrição
Breve descrição das mudanças realizadas.

## Tipo de Mudança
- [ ] Bug fix
- [ ] Nova feature
- [ ] Breaking change
- [ ] Documentação

## Como Testar
1. Passo 1
2. Passo 2
3. Resultado esperado

## Checklist
- [ ] Código segue os padrões do projeto
- [ ] Testes adicionados/atualizados
- [ ] Documentação atualizada
- [ ] Sem warnings de lint
- [ ] Build passa localmente

## Screenshots (se aplicável)
[Adicione screenshots]

## Issues Relacionadas
Closes #123
```

### Processo de Review

1. **Automated Checks**: CI/CD deve passar
2. **Code Review**: Pelo menos 1 aprovação necessária
3. **Testing**: Testar localmente se necessário
4. **Merge**: Squash and merge para manter histórico limpo

### Critérios de Aprovação

- ✅ Código limpo e legível
- ✅ Testes passando
- ✅ Documentação atualizada
- ✅ Sem conflitos com branch base
- ✅ Segue padrões do projeto

## 👀 Revisão de Código

### O que Revisar

#### Funcionalidade
- O código faz o que deveria fazer?
- Casos extremos foram considerados?
- Há validação de entrada adequada?

#### Qualidade
- Código é legível e compreensível?
- Há duplicação desnecessária?
- Nomes de variáveis são descritivos?

#### Performance
- Há operações custosas desnecessárias?
- Queries de banco são otimizadas?
- Há possíveis memory leaks?

#### Segurança
- Dados sensíveis estão protegidos?
- Há validação de autenticação/autorização?
- Inputs são sanitizados?

### Como Dar Feedback

#### ✅ Bom Feedback

```
Sugestão: Podemos usar `useMemo` aqui para evitar recálculos desnecessários:

```javascript
const sortedPoints = useMemo(
  () => points.sort((a, b) => a.distance - b.distance),
  [points]
);
```

Isso melhoraria a performance quando a lista é grande.
```

#### ❌ Feedback Inadequado

```
Esse código está ruim, refaça.
```

### Respondendo a Feedback

- Seja receptivo a sugestões
- Faça perguntas se não entender
- Explique suas decisões quando necessário
- Agradeça pelo feedback

## 🐛 Reportando Bugs

Use o template de issue para bugs:

```markdown
**Descrição do Bug**
Descrição clara do problema.

**Passos para Reproduzir**
1. Vá para '...'
2. Clique em '...'
3. Veja o erro

**Comportamento Esperado**
O que deveria acontecer.

**Screenshots**
Se aplicável.

**Ambiente**
- OS: [ex: Android 12]
- Versão do App: [ex: 1.0.0]
- Dispositivo: [ex: Samsung Galaxy S21]
```

## 💡 Sugerindo Features

Use o template de issue para features:

```markdown
**Problema a Resolver**
Qual problema esta feature resolve?

**Solução Proposta**
Como você imagina que funcione?

**Alternativas Consideradas**
Outras abordagens que você pensou?

**Contexto Adicional**
Qualquer outra informação relevante.
```

## 📚 Recursos Adicionais

- [Documentação React Native](https://reactnative.dev/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)

## 🙋 Dúvidas?

- Abra uma [Discussion](https://github.com/seu-usuario/e-waste/discussions)
- Entre em contato com a equipe
- Consulte a documentação no diretório `/docs`

---

**Obrigado por contribuir com o E-Waste! 💚**