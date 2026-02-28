# Setup Corretto per Usare gli Agenti

## ⚠️ IMPORTANTE: Claude Code NON usa file di configurazione

Claude Code **non legge** file come `.clauderc` o `claudesrc` per caricare agenti automaticamente.

Gli agenti vanno **caricati manualmente** usando il **Prompt Caching**.

---

## ✅ Soluzione: Usa il Sistema Prompt

### Metodo 1: Carica l'agente direttamente (CONSIGLIATO)

Invece di dire:
```
❌ "Usa l'agente project-initializer per creare un progetto"
```

Devi fare così:
```
✅ "Leggi il file agents/setup/project-initializer.md e segui le istruzioni per creare un nuovo progetto chiamato 'myapp' con React e Node.js"
```

Claude Code leggerà il file markdown dell'agente e seguirà le istruzioni.

---

### Metodo 2: Prompt di Sistema con Tutti gli Agenti

Crea un file che Claude Code può leggere all'inizio della sessione:

#### 1. Crea `CLAUDE-PROMPT.md` nella root del progetto:

```bash
# Nel tuo nuovo progetto
cp /path/to/claude-code-rules/agents ./
```

#### 2. All'inizio di OGNI sessione Claude Code, invia questo messaggio:

```
Leggi il file agents/setup/project-initializer.md

Questo file contiene le istruzioni per inizializzare un nuovo progetto.
Ora crea un nuovo progetto chiamato "myapp" con React e Node.js.

Usa queste credenziali MySQL di default:
- DB_HOST=193.70.84.182
- DB_PORT=3306
- DB_USER=offertajob
- DB_PASSWORD=Maestrale2004!
- DB_NAME=myapp
```

---

## 📋 Workflow Corretto Step-by-Step

### Step 1: Inizializzazione

```
Leggi agents/setup/project-initializer.md e crea un nuovo progetto "myshop" con React e Node.js.

Database MySQL:
- Host: 193.70.84.182
- User: offertajob
- Password: Maestrale2004!
- Database: myshop
```

### Step 2: Schema Database

```
Leggi agents/development/database/mysql-manager.md e crea lo schema database con queste tabelle:

- users (id, email, password, name, role)
- products (id, name, description, price, image)
- orders (id, user_id, total, status, created_at)

Usa le credenziali MySQL configurate prima.
```

### Step 3: Seed Database

```
Leggi agents/development/database/data-seeder.md e popola il database con:
- 2 admin users
- 10 regular users
- 50 products
- 20 orders
```

### Step 4: API Backend

```
Leggi agents/development/backend/node/api-creator.md e crea API per:
- Autenticazione (login, register)
- CRUD users
- CRUD products
- CRUD orders
```

### Step 5: Integrazione Frontend

```
Leggi agents/development/integration/api-integration-agent.md e integra il frontend con le API backend usando Axios
```

### Step 6: Componenti React

```
Leggi agents/development/frontend/react/component-creator.md e crea:
- LoginPage
- Dashboard
- ProductList
- ProductDetail
```

---

## 🚀 Comando Unico per Setup Completo

Puoi anche chiedere tutto in una volta:

```
Crea un progetto e-commerce completo "myshop":

1. Leggi agents/setup/project-initializer.md
   - Crea progetto React + Node.js + MySQL
   - Database: myshop su 193.70.84.182 (user: offertajob, pwd: Maestrale2004!)

2. Leggi agents/development/database/mysql-manager.md
   - Crea tabelle: users, products, categories, orders, order_items

3. Leggi agents/development/database/data-seeder.md
   - Popola con dati demo

4. Leggi agents/development/backend/node/api-creator.md
   - Crea tutte le API CRUD + autenticazione

5. Leggi agents/development/integration/api-integration-agent.md
   - Integra frontend con backend

6. Leggi agents/development/frontend/react/component-creator.md
   - Crea componenti: HomePage, ProductList, ProductDetail, Cart, Admin Dashboard

Esegui tutti gli step in sequenza.
```

---

## 📁 Struttura File Necessaria

Nel tuo nuovo progetto, copia SOLO la cartella `agents/`:

```
nuovo-progetto/
├── agents/                          ← Copia questa
│   ├── setup/
│   │   └── project-initializer.md
│   ├── development/
│   │   ├── frontend/
│   │   ├── backend/
│   │   ├── database/
│   │   └── mobile/
│   ├── testing/
│   ├── deployment/
│   └── coordination/
└── [resto del progetto...]
```

NON serve copiare `.claude/` o `.clauderc` - Claude Code non li usa!

---

## 💡 Tips

### 1. Path Relativi
Claude Code usa path relativi dalla directory corrente:
```
✅ agents/setup/project-initializer.md
❌ ./agents/setup/project-initializer.md
❌ /full/path/agents/setup/project-initializer.md
```

### 2. Verifica Prima
Prima di chiedere di usare un agente, verifica che esista:
```
ls agents/setup/project-initializer.md
```

### 3. Leggi l'Agente per Capire Cosa Fa
```
Mostrami il contenuto di agents/setup/project-initializer.md
```

### 4. Credenziali MySQL Sempre Esplicite
Includi sempre le credenziali nel prompt:
```
Usa queste credenziali MySQL:
- Host: 193.70.84.182
- User: offertajob
- Password: Maestrale2004!
- Database: [nome-progetto]
```

---

## 🔧 Troubleshooting

### "File not found"
```bash
# Verifica che il file esista
ls -la agents/setup/project-initializer.md

# Se non esiste, copia la cartella agents
cp -r /path/to/claude-code-rules/agents ./
```

### "Agent non trovato"
Claude Code non ha un sistema di agenti integrato. Devi sempre dire:
```
Leggi [path-file-agente] e segui le istruzioni
```

### "Database connection failed"
Testa la connessione MySQL:
```bash
mysql -h 193.70.84.182 -P 3306 -u offertajob -p'Maestrale2004!' -e "SHOW DATABASES;"
```

---

## 📝 Template Prompt Universale

Salva questo come `PROMPT-TEMPLATE.txt`:

```
Leggi agents/[categoria]/[nome-agente].md e esegui le istruzioni.

Database MySQL (usa sempre queste credenziali):
- Host: 193.70.84.182
- Port: 3306
- User: offertajob
- Password: Maestrale2004!
- Database: [nome-progetto]

[Istruzioni specifiche per l'agente...]
```

Poi sostituisci:
- `[categoria]`: setup, development, testing, deployment, coordination
- `[nome-agente]`: nome del file
- `[nome-progetto]`: nome del tuo progetto

---

## 🎯 Esempio Reale Completo

```
Ciao! Voglio creare un nuovo progetto.

Step 1 - Setup:
Leggi agents/setup/project-initializer.md
Crea un progetto "restaurant-manager" con React e Node.js
Database: restaurant-manager su 193.70.84.182 (user: offertajob, pwd: Maestrale2004!)

Step 2 - Database:
Leggi agents/development/database/mysql-manager.md
Crea tabelle: users, tables, reservations, menu_items, orders

Step 3 - Seed:
Leggi agents/development/database/data-seeder.md
Popola con: 2 admin, 5 waiter, 10 tables, 30 menu items, 20 reservations

Step 4 - API:
Leggi agents/development/backend/node/api-creator.md
Crea API per: auth, users, tables, reservations, menu, orders

Step 5 - Frontend:
Leggi agents/development/integration/api-integration-agent.md
Integra API con frontend

Step 6 - Components:
Leggi agents/development/frontend/react/component-creator.md
Crea: LoginPage, Dashboard, ReservationList, MenuManager, OrderTracker

Esegui in sequenza, fermati se ci sono errori.
```

---

## ✅ Checklist Finale

Quando copi gli agenti in un nuovo progetto:

- [ ] Copia cartella `agents/` nella root del nuovo progetto
- [ ] Verifica: `ls agents/`
- [ ] Verifica: `ls agents/setup/project-initializer.md`
- [ ] Usa sempre: `Leggi agents/[path] e segui le istruzioni`
- [ ] Includi sempre credenziali MySQL nel prompt
- [ ] Non aspettarti che `.clauderc` venga letto automaticamente

---

## 📚 Lista Completa Agenti Disponibili

```
agents/setup/project-initializer.md
agents/development/frontend/react/component-creator.md
agents/development/frontend/react/component-editor.md
agents/development/backend/node/api-creator.md
agents/development/backend/dotnet/api-creator.md
agents/development/database/mysql-manager.md
agents/development/database/data-seeder.md
agents/development/integration/api-integration-agent.md
agents/development/mobile/mobile-app-builder.md
agents/testing/test-engineer.md
agents/deployment/devops-agent.md
agents/deployment/performance-optimizer.md
agents/coordination/error-planner.md
agents/coordination/documentation-keeper.md
```

Per usarli:
```
Leggi agents/[path-sopra] e [quello che vuoi fare]
```

---

🎉 **Ora sei pronto!** Copia `agents/` nel tuo progetto e usa i prompt sopra!
