# Come Usare gli Agenti Claude Code

## Setup Iniziale

### 1. Copia i file nel nuovo progetto

```bash
# Nel tuo nuovo progetto, copia:
cp -r /path/to/claude-code-rules/agents ./
cp -r /path/to/claude-code-rules/.claude ./
```

### 2. Verifica la struttura

Il tuo progetto dovrebbe avere:
```
nuovo-progetto/
├── .claude/
│   └── claudesrc           # Configurazione agenti
├── agents/                 # Tutti gli agenti
│   ├── setup/
│   ├── development/
│   ├── testing/
│   ├── deployment/
│   └── coordination/
└── [i tuoi file progetto]
```

---

## Configurazione Database MySQL

**IMPORTANTE**: Tutti gli agenti sono pre-configurati con queste credenziali MySQL di default:

```env
DB_HOST=193.70.84.182
DB_PORT=3306
DB_NAME=nomeprogetto        # Sostituito automaticamente con il nome del tuo progetto
DB_USER=offertajob
DB_PASSWORD=Maestrale2004!
DB_CHARSET=utf8mb4
```

**Connection String completa**:
```
server=193.70.84.182;port=3306;database=nomeprogetto;user=offertajob;password=Maestrale2004!;
```

Non devi configurare nulla manualmente - gli agenti useranno automaticamente queste credenziali!

---

## Workflow Completo per Nuovo Progetto

### Step 1: Inizializzazione Progetto

```
Usa l'agente project-initializer per creare un nuovo progetto chiamato "myapp" con React e Node.js
```

**Cosa fa**:
- ✅ Crea struttura cartelle frontend/backend
- ✅ Configura package.json con yarn
- ✅ Crea .env.example con credenziali MySQL
- ✅ Inizializza git
- ✅ Crea documentazione base

**Output**: `DB_NAME=myapp` automaticamente configurato!

---

### Step 2: Creazione Schema Database

```
Usa l'agente mysql-manager per creare tabelle:
- users (id, email, password, nome, cognome, ruolo)
- products (id, nome, descrizione, prezzo, immagine)
- orders (id, user_id, total, status, created_at)
```

**Cosa fa**:
- ✅ Si connette a 193.70.84.182 con credenziali preconfigurate
- ✅ Crea database "myapp" se non esiste
- ✅ Crea tabelle con relazioni
- ✅ Genera migrazioni
- ✅ Crea models backend

---

### Step 3: Popolamento Dati Demo

```
Usa l'agente data-seeder per popolare il database con:
- 2 utenti admin
- 10 utenti normali
- 50 prodotti
- 20 ordini
```

**Cosa fa**:
- ✅ Genera dati realistici con Faker
- ✅ Password hashate
- ✅ Relazioni consistenti
- ✅ Aggiorna README con credenziali admin

---

### Step 4: Creazione API Backend

#### Per Node.js:
```
Usa l'agente api-creator-node per creare API:
- Autenticazione (login, register)
- CRUD users
- CRUD products
- CRUD orders
```

#### Per .NET:
```
Usa l'agente api-creator-dotnet per creare API:
- Autenticazione JWT
- CRUD users, products, orders
```

**Cosa fa**:
- ✅ Controllers + Services + Routes
- ✅ Validazione input
- ✅ Error handling
- ✅ Middleware autenticazione

---

### Step 5: Integrazione Frontend-Backend

```
Usa l'agente api-integration-agent per integrare frontend con API
```

**Cosa fa**:
- ✅ Services Axios
- ✅ Interceptors per JWT
- ✅ Error handling
- ✅ Loading states

---

### Step 6: Componenti React

```
Usa l'agente component-creator per creare:
- LoginPage
- Dashboard con tabelle
- ProductList con filtri
- UserProfile
```

**Cosa fa**:
- ✅ Componenti React + TypeScript
- ✅ Styling con Tailwind/CSS Modules
- ✅ Routing
- ✅ State management

---

### Step 7: Testing

```
Usa l'agente test-engineer per creare test completi
```

**Cosa fa**:
- ✅ Unit tests
- ✅ Integration tests
- ✅ E2E tests
- ✅ Coverage report

---

### Step 8: Build Mobile (Opzionale)

```
Usa l'agente mobile-app-builder per creare app Android e iOS
```

**Cosa fa**:
- ✅ Configura React Native
- ✅ Build APK/AAB per Android
- ✅ Build IPA per iOS
- ✅ Signing configuration

---

### Step 9: Deployment

```
Usa l'agente devops-agent per configurare deployment
```

**Cosa fa**:
- ✅ CI/CD con GitHub Actions
- ✅ Deploy frontend su Vercel/Netlify
- ✅ Deploy backend su VPS/Railway
- ✅ Monitoring e logging

---

### Step 10: Ottimizzazione

```
Usa l'agente performance-optimizer per ottimizzare performance
```

**Cosa fa**:
- ✅ Bundle size optimization
- ✅ Query SQL optimization
- ✅ Caching con Redis
- ✅ Lazy loading

---

## Agenti di Supporto

### Durante lo sviluppo:

**Modificare componenti esistenti**:
```
Usa l'agente component-editor per aggiungere wishlist button a ProductCard
```

**Risolvere errori**:
```
Usa l'agente error-planner per analizzare l'errore di autenticazione
```

**Aggiornare documentazione**:
```
Usa l'agente documentation-keeper per documentare le nuove API
```

---

## Comandi Rapidi

### Inizializzazione completa automatica:

```
Crea un nuovo progetto e-commerce "myshop":

1. Usa project-initializer per "myshop" con React + Node.js
2. Usa mysql-manager per tabelle: users, products, categories, orders
3. Usa data-seeder per dati demo
4. Usa api-creator-node per API complete
5. Usa api-integration-agent per integrare frontend
6. Usa component-creator per HomePage, ProductDetail, Cart, Admin
7. Usa test-engineer per test completi
8. Usa devops-agent per deploy
```

---

## Trigger Automatici

Gli agenti si attivano automaticamente con queste frasi:

- `inizializza progetto` → project-initializer
- `crea database` → mysql-manager
- `popola database` → data-seeder
- `crea api node` → api-creator-node
- `crea api dotnet` → api-creator-dotnet
- `integra api` → api-integration-agent
- `crea componente` → component-creator
- `modifica componente` → component-editor
- `crea test` → test-engineer
- `build mobile` → mobile-app-builder
- `deploy` → devops-agent
- `ottimizza` → performance-optimizer
- `errore` o `bug` → error-planner
- `documenta` → documentation-keeper

---

## Best Practices

1. **Segui l'ordine**: Inizializza → DB → Seed → API → Integration → UI → Test → Deploy

2. **Un agente alla volta**: Completa ogni step prima di passare al successivo

3. **Usa sempre yarn**: Tutti gli agenti usano `yarn`, mai `npm`

4. **Verifica dopo ogni step**: Testa che tutto funzioni

5. **Git commits**: Fai commit dopo ogni agente completato

6. **Database automatico**: Non devi configurare credenziali MySQL, sono già impostate!

---

## Esempio Completo

```bash
# 1. Copia agenti nel nuovo progetto
cp -r /path/to/claude-code-rules/agents ./
cp -r /path/to/claude-code-rules/.claude ./

# 2. Avvia Claude Code nel progetto
cd nuovo-progetto

# 3. Comando a Claude:
"Crea un progetto gestionale 'restaurant-manager' con:
1. project-initializer per setup iniziale (React + Node.js)
2. mysql-manager per tabelle: users, tables, orders, menu_items
3. data-seeder con dati demo
4. api-creator-node per tutte le API
5. api-integration-agent per collegare frontend
6. component-creator per Dashboard, Orders, Menu
7. test-engineer per test completi"

# Claude eseguirà tutti gli step automaticamente!
```

---

## Risoluzione Problemi

### Gli agenti non vengono trovati

**Soluzione**:
```bash
# Verifica che la struttura sia corretta
ls -la .claude/
ls -la agents/

# Il file claudesrc deve essere in .claude/claudesrc
cat .claude/claudesrc
```

### Errore connessione database

**Verifica**:
- IP: 193.70.84.182
- Porta: 3306
- User: offertajob
- Password: Maestrale2004!
- Database nome uguale al nome progetto

**Test connessione**:
```bash
mysql -h 193.70.84.182 -P 3306 -u offertajob -p'Maestrale2004!' -e "SHOW DATABASES;"
```

### Agente non si attiva

**Usa trigger esplicito**:
```
# Invece di: "crea un progetto"
# Usa: "Usa l'agente project-initializer per creare un progetto"
```

---

## Supporto

Se hai problemi:
1. Verifica la struttura cartelle (agents/ e .claude/)
2. Controlla che claudesrc sia configurato correttamente
3. Usa trigger espliciti: "Usa l'agente [nome-agente]"
4. Testa connessione MySQL con credenziali fornite

---

## Credenziali MySQL di Default

**Server**: 193.70.84.182
**Porta**: 3306
**User**: offertajob
**Password**: Maestrale2004!
**Database**: [nome-progetto]
**Charset**: utf8mb4

Queste credenziali sono già configurate in tutti gli agenti - non serve fare nulla!
