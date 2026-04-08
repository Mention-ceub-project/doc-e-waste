# 🚀 Guia de Configuração do Ambiente - E-Waste

Este guia fornece instruções detalhadas para configurar o ambiente de desenvolvimento do projeto E-Waste.

## 📋 Índice

- [Pré-requisitos](#pré-requisitos)
- [Configuração Rápida com Docker](#configuração-rápida-com-docker)
- [Configuração Manual](#configuração-manual)
- [Configuração do Frontend](#configuração-do-frontend)
- [Configuração do Backend](#configuração-do-backend)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Troubleshooting](#troubleshooting)

## 🔧 Pré-requisitos

### Ferramentas Necessárias

#### Para Todos os Desenvolvedores
- **Git** 2.30+
- **Docker** 20.10+ e **Docker Compose** 2.0+
- **Node.js** 18+ e **npm** 9+
- **Python** 3.11+
- **VS Code** (recomendado) ou outro editor

#### Para Desenvolvimento Android
- **Android Studio** Arctic Fox ou superior
- **JDK** 17
- **Android SDK** (API Level 33+)
- Emulador Android ou dispositivo físico

#### Para Desenvolvimento iOS (macOS apenas)
- **Xcode** 14+
- **CocoaPods** 1.11+
- Simulador iOS ou dispositivo físico

### Verificar Instalações

```bash
# Verificar versões
git --version
docker --version
docker-compose --version
node --version
npm --version
python --version
java -version
```

## 🐳 Configuração Rápida com Docker

A forma mais rápida de começar é usando Docker Compose.

### 1. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/e-waste.git
cd e-waste
```

### 2. Configure as Variáveis de Ambiente

```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite o arquivo .env com suas credenciais
nano .env  # ou use seu editor preferido
```

**Variáveis Essenciais para Começar:**
```env
DEBUG=True
SECRET_KEY=your-secret-key-here
GOOGLE_MAPS_API_KEY=your-google-maps-api-key
POSTGRES_PASSWORD=ewaste_password
REDIS_PASSWORD=redis_password
```

### 3. Inicie os Serviços

```bash
# Construir e iniciar todos os serviços
docker-compose up -d

# Verificar status dos containers
docker-compose ps

# Ver logs
docker-compose logs -f
```

### 4. Execute as Migrações

```bash
# Executar migrações do banco de dados
docker-compose exec backend python manage.py migrate

# Criar superusuário
docker-compose exec backend python manage.py createsuperuser

# Carregar dados iniciais (opcional)
docker-compose exec backend python manage.py loaddata initial_data.json
```

### 5. Acesse a Aplicação

- **Backend API**: http://localhost:8000
- **Admin Django**: http://localhost:8000/admin
- **API Docs**: http://localhost:8000/api/docs
- **Flower (Celery)**: http://localhost:5555
- **Frontend**: Configure separadamente (veja seção abaixo)

### Comandos Úteis do Docker

```bash
# Parar todos os serviços
docker-compose stop

# Parar e remover containers
docker-compose down

# Remover volumes (CUIDADO: apaga dados do banco)
docker-compose down -v

# Reconstruir imagens
docker-compose build

# Ver logs de um serviço específico
docker-compose logs -f backend

# Executar comandos no container
docker-compose exec backend python manage.py shell

# Acessar bash do container
docker-compose exec backend bash
```

## 🔨 Configuração Manual

Se preferir não usar Docker, siga estas instruções.

### Backend (Django)

#### 1. Instale o PostgreSQL e PostGIS

**Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib postgis
```

**macOS:**
```bash
brew install postgresql postgis
brew services start postgresql
```

**Windows:**
- Baixe e instale o [PostgreSQL](https://www.postgresql.org/download/windows/)
- Instale a extensão PostGIS

#### 2. Crie o Banco de Dados

```bash
# Acesse o PostgreSQL
sudo -u postgres psql

# Crie o banco e usuário
CREATE DATABASE ewaste_db;
CREATE USER ewaste_user WITH PASSWORD 'ewaste_password';
ALTER ROLE ewaste_user SET client_encoding TO 'utf8';
ALTER ROLE ewaste_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE ewaste_user SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE ewaste_db TO ewaste_user;

# Habilite PostGIS
\c ewaste_db
CREATE EXTENSION postgis;
\q
```

#### 3. Instale o Redis

**Ubuntu/Debian:**
```bash
sudo apt-get install redis-server
sudo systemctl start redis
```

**macOS:**
```bash
brew install redis
brew services start redis
```

**Windows:**
- Baixe do [Redis for Windows](https://github.com/microsoftarchive/redis/releases)

#### 4. Configure o Ambiente Python

```bash
cd backend

# Crie ambiente virtual
python -m venv venv

# Ative o ambiente virtual
# Linux/macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate

# Instale dependências
pip install --upgrade pip
pip install -r requirements.txt
```

#### 5. Configure Variáveis de Ambiente

```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite com suas configurações
nano .env
```

#### 6. Execute Migrações e Inicie o Servidor

```bash
# Executar migrações
python manage.py migrate

# Criar superusuário
python manage.py createsuperuser

# Coletar arquivos estáticos
python manage.py collectstatic --noinput

# Iniciar servidor de desenvolvimento
python manage.py runserver
```

#### 7. Inicie Workers do Celery (Terminal Separado)

```bash
# Ative o ambiente virtual
source venv/bin/activate

# Worker
celery -A core worker --loglevel=info

# Beat (em outro terminal)
celery -A core beat --loglevel=info

# Flower (monitoramento)
celery -A core flower
```

### Frontend (React Native)

#### 1. Instale Dependências

```bash
cd frontend

# Instalar dependências do Node
npm install

# iOS apenas (macOS)
cd ios
pod install
cd ..
```

#### 2. Configure Variáveis de Ambiente

```bash
# Copie o arquivo de exemplo
cp .env.example .env

# Edite com suas configurações
nano .env
```

**Variáveis Essenciais:**
```env
API_BASE_URL=http://localhost:8000/api
GOOGLE_MAPS_API_KEY=your-google-maps-api-key
```

#### 3. Configure o Android Studio

1. Abra o Android Studio
2. Vá em **Tools > SDK Manager**
3. Instale:
   - Android SDK Platform 33
   - Android SDK Build-Tools
   - Android Emulator
   - Android SDK Platform-Tools

4. Configure variáveis de ambiente:

**Linux/macOS (~/.bashrc ou ~/.zshrc):**
```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

**Windows (Variáveis de Ambiente do Sistema):**
```
ANDROID_HOME=C:\Users\SeuUsuario\AppData\Local\Android\Sdk
Path=%Path%;%ANDROID_HOME%\platform-tools
```

#### 4. Inicie o Metro Bundler

```bash
# Limpar cache (se necessário)
npm start -- --reset-cache

# Iniciar normalmente
npm start
```

#### 5. Execute o App

**Android:**
```bash
# Iniciar emulador (ou conecte dispositivo físico)
emulator -avd Pixel_5_API_33

# Em outro terminal, execute o app
npm run android
```

**iOS (macOS apenas):**
```bash
npm run ios
```

## 🔑 Variáveis de Ambiente

### Obter Google Maps API Key

1. Acesse [Google Cloud Console](https://console.cloud.google.com/)
2. Crie um novo projeto ou selecione existente
3. Habilite as APIs:
   - Maps SDK for Android
   - Maps SDK for iOS
   - Geocoding API
   - Places API
4. Vá em **Credentials** > **Create Credentials** > **API Key**
5. Restrinja a chave para seu app (recomendado)

### Configurar Supabase

1. Acesse [Supabase](https://supabase.com/)
2. Crie um novo projeto
3. Copie a URL e as chaves do projeto
4. Configure no `.env`:
```env
SUPABASE_URL=https://seu-projeto.supabase.co
SUPABASE_KEY=sua-chave-anon
```

### Configurar Firebase (Push Notifications)

1. Acesse [Firebase Console](https://console.firebase.google.com/)
2. Crie um novo projeto
3. Adicione app Android/iOS
4. Baixe `google-services.json` (Android) e `GoogleService-Info.plist` (iOS)
5. Coloque os arquivos nos diretórios corretos:
   - Android: `frontend/android/app/google-services.json`
   - iOS: `frontend/ios/GoogleService-Info.plist`

## 🐛 Troubleshooting

### Problemas Comuns

#### 1. Erro de Conexão com o Banco de Dados

**Sintoma:** `django.db.utils.OperationalError: could not connect to server`

**Solução:**
```bash
# Verifique se o PostgreSQL está rodando
sudo systemctl status postgresql

# Reinicie se necessário
sudo systemctl restart postgresql

# Verifique as credenciais no .env
```

#### 2. Erro de Importação do PostGIS

**Sintoma:** `django.core.exceptions.ImproperlyConfigured: Could not find the GDAL library`

**Solução Ubuntu/Debian:**
```bash
sudo apt-get install gdal-bin libgdal-dev
pip install GDAL==$(gdal-config --version)
```

**Solução macOS:**
```bash
brew install gdal
pip install GDAL==$(gdal-config --version)
```

#### 3. Metro Bundler não Inicia

**Sintoma:** `Error: ENOSPC: System limit for number of file watchers reached`

**Solução Linux:**
```bash
echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

#### 4. Erro de Build do Android

**Sintoma:** `Execution failed for task ':app:processDebugResources'`

**Solução:**
```bash
cd frontend/android
./gradlew clean
cd ..
npm run android
```

#### 5. Porta Já em Uso

**Sintoma:** `Error: listen EADDRINUSE: address already in use :::8000`

**Solução:**
```bash
# Encontrar processo usando a porta
lsof -i :8000  # Linux/macOS
netstat -ano | findstr :8000  # Windows

# Matar o processo
kill -9 <PID>  # Linux/macOS
taskkill /PID <PID> /F  # Windows
```

#### 6. Problemas com Dependências do Node

**Solução:**
```bash
cd frontend
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

#### 7. Erro de Permissão no Docker

**Sintoma:** `permission denied while trying to connect to the Docker daemon socket`

**Solução Linux:**
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### Logs e Debugging

#### Backend
```bash
# Ver logs do Django
tail -f backend/logs/django.log

# Modo debug no shell
python manage.py shell_plus --print-sql

# Ver queries SQL
python manage.py debugsqlshell
```

#### Frontend
```bash
# Logs do React Native
npx react-native log-android  # Android
npx react-native log-ios      # iOS

# Debug no Chrome
# Shake o dispositivo > Debug > Debug JS Remotely
```

#### Docker
```bash
# Logs de todos os serviços
docker-compose logs -f

# Logs de um serviço específico
docker-compose logs -f backend

# Inspecionar container
docker inspect ewaste-backend
```

## 📚 Próximos Passos

Após configurar o ambiente:

1. Leia o [CONTRIBUTING.md](../CONTRIBUTING.md) para entender o workflow
2. Explore a [documentação da API](API.md)
3. Veja os [exemplos de código](../examples/)
4. Configure seu editor com as extensões recomendadas

## 🆘 Precisa de Ajuda?

- Abra uma [Issue](https://github.com/seu-usuario/e-waste/issues)
- Entre em contato com a equipe
- Consulte a [documentação completa](../docs/)

---

**Boa codificação! 💚**