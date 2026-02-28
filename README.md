# Claude Code - Sistema Agenti Specializzati

Sistema di agenti specializzati per sviluppo full-stack con React, Node.js/.NET e MySQL su server OVH.

## 🎯 Overview

Questo progetto fornisce un set completo di agenti Claude Code organizzati per workflow di sviluppo, dalla configurazione iniziale al deployment in produzione.

### Stack Tecnologico
- **Frontend**: React + TypeScript + Vite
- **Backend**: Node.js (Express) O ASP.NET Core
- **Database**: MySQL 8.0+ (con supporto server OVH remoti)
- **Hosting**: OVH VPS/Cloud
- **DevOps**: Docker, Docker Compose, NGINX, Let's Encrypt

## 📁 Nuova Struttura Organizzativa

Gli agenti sono ora organizzati per **workflow** invece che per categoria piatta:

```
agents/
├── setup/                    # 🏗️  Fase inizializzazione progetto
│   └── project-initializer.md
├── development/              # 💻 Fase sviluppo attivo
│   ├── frontend/react/
│   │   ├── component-creator.md
│   │   └── component-editor.md
│   ├── backend/
│   │   ├── dotnet/api-creator.md
│   │   └── node/api-creator.md
│   ├── database/
│   │   ├── mysql-manager.md
│   │   └── data-seeder.md
│   └── integration/
│       └── api-integration-agent.md
├── testing/                  # 🧪 Fase testing
│   └── test-engineer.md
├── deployment/               # 🚀 Fase deployment
│   ├── devops-agent.md
│   └── performance-optimizer.md
└── coordination/             # 🎯 Agenti trasversali
    ├── error-planner.md
    └── documentation-keeper.md
```

## 🚀 Quick Start

### 1. Setup Iniziale

```bash
# 1. Copia .clauderc nella root del tuo progetto
cp .clauderc /percorso/tuo/progetto/

# 2. Crea file .env con credenziali MySQL OVH
DB_HOST=xxx.xxx.xxx.xxx
DB_PORT=3306
DB_NAME=database_name
DB_USER=username
DB_PASSWORD=password

# 3. Pronto! Gli agenti sono configurati
```

### 2. Primo Progetto

```
User: Inizializza un nuovo progetto React con backend Node.js

Agent (project-initializer):
✅ Struttura progetto creata
✅ MySQL configurato per OVH
✅ package.json e tsconfig creati
✅ Documentazione base generata
```

## 📚 Agenti Disponibili

### 🏗️ SETUP PHASE

#### project-initializer
**Quando usarlo**: Inizio di ogni nuovo progetto

**Cosa fa**:
- Crea struttura completa cartelle (frontend/backend/database/tests/docs)
- Inizializza package.json / .csproj
- Configura connessione MySQL OVH
- Crea .env.example con variabili necessarie
- Genera README e .gitignore
- Setup TypeScript per frontend e backend

**Output**: Progetto pronto per sviluppo con MySQL OVH configurato

---

### 💻 DEVELOPMENT PHASE

#### Frontend: component-creator
**Quando usarlo**: Creazione nuovi componenti o pagine React

**Cosa fa**:
- Componenti React con TypeScript
- CSS Modules per styling
- Types e interfaces
- Props validation
- API integration (fetch con error handling)
- Routing (React Router)
- Accessibility (ARIA labels)
- Responsive design
- Test placeholder

**Esempio**:
```
User: Crea pagina dashboard utenti con tabella paginata

Agent:
✅ UserDashboard.tsx (component)
✅ UserDashboard.module.css (styling)
✅ types.ts (interfaces)
✅ Route /dashboard configurata
✅ API service per fetch users
✅ Paginazione client-side
✅ Test placeholder creato
```

#### Frontend: component-editor
**Quando usarlo**: Modifiche a componenti esistenti

**Cosa fa**:
- Analisi completa codice esistente
- Modifiche conservative (mantiene compatibilità)
- Refactoring sicuro
- Performance optimization (memo, useMemo, useCallback)
- Bug fixes
- Accessibility improvements

**Regole chiave**:
- Legge SEMPRE tutto il file prima di modificare
- Cerca dove il componente è usato
- Mantiene backward compatibility
- Non riscrive tutto inutilmente

#### Backend: node-api-creator
**Quando usarlo**: Backend con Node.js/Express

**Cosa fa**:
- Controllers Express
- Services (business logic)
- Repositories (data access)
- Routes e middleware
- Validazione (Zod/Joi)
- JWT authentication
- Error handling
- MySQL integration (Sequelize/TypeORM)
- Logging (Winston)

**Architettura**: Route → Controller → Service → Repository → MySQL

#### Backend: dotnet-api-creator
**Quando usarlo**: Backend con ASP.NET Core

**Cosa fa**:
- Controllers ASP.NET Core
- Services (business logic)
- Repositories (EF Core)
- DTOs (Data Transfer Objects)
- FluentValidation o Data Annotations
- JWT authentication
- Middleware custom
- MySQL integration (Entity Framework Core)
- Serilog logging

**Architettura**: Controller → Service → Repository → MySQL

#### Database: mysql-manager
**Quando usarlo**: Schema database, migrazioni, connessione OVH

**Cosa fa**:
- Configurazione connessione MySQL remota OVH
- Creazione/modifica tabelle
- Migrazioni versionabili
- Indici e ottimizzazioni
- Models/Entities (Sequelize o EF Core)
- Foreign keys e constraints
- Charset utf8mb4 (emoji support)
- Connection pooling

**Specifico OVH**:
- Connessione remota con timeout esteso
- Retry su failure
- SSL support (se necessario)
- Gestione credenziali da .env

#### Database: data-seeder
**Quando usarlo**: Dopo migrazioni, per testing/demo

**Cosa fa**:
- Genera dati realistici (Faker/Bogus)
- Popola tutte le tabelle
- Rispetta FK constraints
- Crea scenari test significativi
- Credenziali demo (admin@example.com / Admin123!)
- Script idempotenti (riutilizzabili)

#### Integration: api-integration-agent
**Quando usarlo**: Integrazione API terze parti

**Cosa fa**:
- Client per API esterne (Stripe, OAuth, SendGrid, etc.)
- Gestione autenticazione (API keys, OAuth 2.0, JWT)
- Rate limiting client-side
- Retry logic con exponential backoff
- Caching per API calls
- Webhook handlers
- Error handling specifico per API

**API comuni**:
- Payment: Stripe, PayPal
- Auth: Google OAuth, Facebook Login
- Email: SendGrid, Mailgun
- SMS: Twilio
- Storage: AWS S3, Cloudinary

---

### 🧪 TESTING PHASE

#### test-engineer
**Quando usarlo**: Dopo ogni feature o modifica

**Cosa fa**:
- Unit tests (Jest/xUnit)
- Integration tests (Supertest/WebApplicationFactory)
- E2E tests (Playwright/Cypress)
- Mock dipendenze (Moq)
- Coverage report (target > 80%)
- AAA pattern (Arrange, Act, Assert)

**Output**: Test completi con coverage report

---

### 🚀 DEPLOYMENT PHASE

#### devops-agent
**Quando usarlo**: Deployment, Docker, server setup

**Cosa fa**:
- Dockerfile per frontend (React)
- Dockerfile per backend (Node.js o .NET)
- docker-compose.yml completo
- NGINX reverse proxy
- SSL/TLS con Let's Encrypt
- CI/CD pipeline (GitHub Actions)
- Deploy su OVH VPS
- Firewall configuration
- Backup automatici MySQL
- Health checks

**Output**:
- App containerizzata
- HTTPS attivo
- Auto-deploy da GitHub
- Monitoring attivo

#### performance-optimizer
**Quando usarlo**: Performance issues, ottimizzazione

**Cosa fa**:

**Frontend**:
- Code splitting per routes
- Lazy loading componenti
- React.memo / useMemo / useCallback
- Bundle optimization (Vite)
- Image lazy loading e WebP
- Virtualization liste lunghe

**Backend**:
- Redis caching
- Response compression
- Connection pooling
- API response optimization

**Database**:
- Query optimization (EXPLAIN)
- Indici strategici
- Eager loading (no N+1)
- Pagination sempre

**Target**: Lighthouse > 90, API < 200ms, DB queries < 100ms

---

### 🎯 COORDINATION PHASE

#### error-planner
**Quando usarlo**: Errori, bug, test falliti

**Cosa fa**:
- Analizza stack trace
- Identifica root cause
- Classifica tipo errore
- Crea piano risoluzione step-by-step
- Assegna task agli agenti giusti
- Definisce priorità (P0-P3)

**Decision tree**:
- Frontend error → component-editor
- Backend error → api-creator (node o dotnet)
- Database error → mysql-manager
- Test failure → test-engineer

#### documentation-keeper
**Quando usarlo**: Automatico dopo modifiche significative

**Cosa fa**:
- Aggiorna README.md
- Mantiene API documentation (API.md)
- Documenta schema database (DATABASE.md)
- Aggiorna CHANGELOG.md
- Guide setup (SETUP.md)
- Architettura (ARCHITECTURE.md)

**Output**: Documentazione sempre sincronizzata con codice

---

## 🔄 Workflow Esempi

### Nuovo Progetto Completo
```
1. project-initializer
   ↓ Configura progetto React + Node.js + MySQL OVH

2. mysql-manager
   ↓ Crea schema database (Users, Products, Orders)

3. data-seeder
   ↓ Popola con dati demo

4. node-api-creator
   ↓ Crea API endpoints CRUD

5. component-creator
   ↓ Crea pagine React (Dashboard, Product List)

6. test-engineer
   ↓ Crea test per backend e frontend

7. devops-agent
   ↓ Setup Docker + CI/CD + Deploy OVH

8. documentation-keeper
   ↓ Genera documentazione completa
```

### Nuova Feature
```
User: "Voglio aggiungere un sistema di recensioni prodotti"

1. mysql-manager
   ↓ Crea tabella Reviews (userId, productId, rating, comment)

2. data-seeder
   ↓ Genera recensioni demo

3. node-api-creator (o dotnet-api-creator)
   ↓ API CRUD reviews + endpoint GET reviews-by-product

4. component-creator
   ↓ Componenti ReviewList, ReviewForm, StarRating

5. component-editor
   ↓ Aggiunge sezione recensioni a ProductDetail esistente

6. test-engineer
   ↓ Test API reviews + test componenti

7. documentation-keeper
   ↓ Aggiorna docs con nuova feature
```

### Bug Fix
```
User: "Gli utenti non possono fare login"

1. error-planner
   ↓ Analizza errore: NullReferenceException in AuthService
   ↓ Root cause: email validation fallisce su input null
   ↓ Piano:

2. node-api-creator (o dotnet-api-creator)
   ↓ Aggiunge null check in AuthService.login()

3. test-engineer
   ↓ Aggiunge test per input null

4. documentation-keeper
   ↓ Documenta fix in CHANGELOG
```

### Performance Optimization
```
User: "Il sito è lento"

1. performance-optimizer
   ↓ Analizza: Bundle 500KB, query DB > 2s, no caching
   ↓ Piano ottimizzazione:

2. performance-optimizer (frontend)
   ↓ Code splitting routes
   ↓ Lazy load componenti pesanti
   ↓ Ottimizza bundle → 150KB

3. performance-optimizer (backend)
   ↓ Implementa Redis caching
   ↓ Response compression

4. mysql-manager
   ↓ Aggiunge indici su colonne filtrate
   ↓ Query time: 2s → 80ms

5. test-engineer
   ↓ Test performance (load testing)

Risultato: Lighthouse 45 → 92, API 800ms → 150ms
```

## ⚙️ Configurazione

### .clauderc
Il file `.clauderc` contiene:
- Lista agenti organizzati per fase
- Stack tecnologico
- Configurazione database MySQL OVH
- Regole generali (code quality, security, performance)
- Workflow examples

### Environment Variables (.env)
```env
# Database OVH
DB_HOST=xxx.xxx.xxx.xxx
DB_PORT=3306
DB_NAME=database_name
DB_USER=username
DB_PASSWORD=password

# App
NODE_ENV=production
JWT_SECRET=your-secret-key-min-32-chars

# Frontend URL
FRONTEND_URL=https://tuodominio.com
```

## 🎯 Best Practices

### Code Quality
- TypeScript strict mode
- No `any` types
- Commenti in italiano
- Naming conventions consistenti

### Security
- Mai credenziali in codice (usa .env)
- Validazione input sempre
- SQL injection prevention (ORM)
- JWT per autenticazione
- XSS prevention

### Performance
- Pagination per liste > 20 items
- Indici su FK e colonne filtrate
- Caching strategico
- Code splitting
- Query optimization

### Database
- Charset utf8mb4 (emoji support)
- Soft delete preferito
- Audit fields (createdAt, updatedAt)
- Migrazioni versionabili
- Backup prima di modifiche

## 📊 Differenze con Versione Precedente

### Prima (❌ Problemi)
- 23 file agenti (14 duplicati!)
- Nomi agenti duplicati (02, 03, 04 usati più volte)
- Organizzazione piatta confusa
- Stack tecnologici misti senza separazione
- No supporto OVH specifico

### Ora (✅ Migliorato)
- 12 agenti unici e ben definiti
- Organizzazione per workflow chiara
- React + (Node.js O .NET) + MySQL
- Supporto completo OVH
- 3 nuovi agenti specializzati:
  - api-integration-agent
  - devops-agent
  - performance-optimizer

## 🆕 Cosa è Stato Aggiunto

1. **MySQL Manager con OVH**: Connessione remota, timeout estesi, retry logic
2. **API Integration Agent**: Stripe, OAuth, webhooks, caching
3. **DevOps Agent**: Docker, CI/CD, NGINX, SSL, deploy OVH
4. **Performance Optimizer**: Lighthouse, bundle optimization, query tuning
5. **Organizzazione Workflow**: Setup → Development → Testing → Deployment

## 🔧 Troubleshooting

### Gli agenti non seguono le regole?
- Verifica `.clauderc` nella root
- Controlla percorsi agenti corretti
- Riavvia Claude Code

### Connessione MySQL OVH fallisce?
- Verifica IP, porta, credenziali
- Controlla firewall (porta 3306 aperta)
- Verifica connessioni remote abilitate in MySQL

### Come uso un agente specifico?
```
# Nel prompt, menziona il workflow o l'agente:
"Usa project-initializer per nuovo progetto React"
"Come component-editor, aggiungi filtro a UserTable"
"Voglio deployare su OVH" → usa devops-agent
```

## 📖 Risorse

- [Claude Code Docs](https://docs.claude.com/en/docs/claude-code)
- [Examples](./EXAMPLES.md) - Esempi d'uso dettagliati
- [.clauderc.template](./.clauderc.template) - Template configurazione

## 🤝 Contributing

Vuoi aggiungere un nuovo agente?

1. Crea file in cartella appropriata workflow
2. Segui struttura agenti esistenti
3. Aggiungi a `.clauderc` sezione agents
4. Documenta in README
5. Aggiungi esempi in EXAMPLES.md

## 📝 License

MIT License - Usa e modifica liberamente per i tuoi progetti!

---

**Versione**: 2.0.0 (Riorganizzata per workflow)
**Data**: Novembre 2024
**Stack**: React + TypeScript + (Node.js | .NET) + MySQL + OVH
