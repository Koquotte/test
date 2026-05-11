# Portfolio Tracker — Sprint 2

SaaS de suivi de portefeuille pour investisseurs sérieux. Stack Next.js 14 + Supabase + Tailwind, déployable gratuitement sur Vercel.

## Ce qui est inclus

### Sprint 1
- **Auth complète** : signup, login, logout, sessions persistantes via cookies, protection des routes par middleware
- **Schéma BDD** avec RLS (Row Level Security) : chaque utilisateur ne voit QUE ses propres données
- **Seed automatique** : à la création d'un compte, un portefeuille fictif de démonstration est inséré
- **Dashboard** : KPI (valeur, total versé, +/- value latente, XIRR), camembert d'allocation, top 5 positions
- **Transactions** : CRUD complet, 6 types (Achat, Vente, Dividende, Dépôt, Retrait, Frais), 5 comptes (PEA, CTO, AV, Livret, Autre)
- **Positions** : calcul automatique des holdings avec PRU pondéré
- **Backtest** : 5 allocations prédéfinies, simulation DCA + rebalancement, métriques pro (CAGR, max drawdown, vol, Sharpe), comparaison vs MSCI World
- **Cours** : édition manuelle des prix par ticker
- **Paramètres** : édition de l'allocation cible

### Sprint 2 (nouveau)
- **Multi-portefeuilles** : un utilisateur peut désormais avoir N portefeuilles (perso, conjoint, enfants, fonds tactique...). Sélecteur dans la sidebar, page de gestion complète (créer, renommer, supprimer, définir par défaut).
- **Page Allocation dédiée** : visualisation réelle vs cible avec barres et recommandation Renforcer / Alléger / OK.
- **Import CSV broker** :
  - Format générique (date, account, type, ticker, qty, price, fees, amount, notes)
  - Trade Republic (Date, Type, Value, Note, ISIN, Shares)
  - BoursoBank / Boursorama (Date, Libellé, Montant, Devise, Type)
  - Saxo Banque
  - Parser robuste : auto-détection du séparateur (virgule, point-virgule, tab), gestion des dates FR (jj/mm/aaaa) et US/ISO, des décimales virgule ou point, des guillemets et virgules dans les notes.
  - Aperçu avant import + validation par ligne avec rapport d'erreurs.
  - Bulk insert par lots de 100 lignes.
- **Export CSV** : export complet des transactions du portefeuille actif, ré-importable.

### Prévu pour les sprints suivants
- **Sprint 3** : abonnements Stripe (Free / Pro / À vie), page pricing, gating des features Pro
- **Sprint 4** : cours en temps réel via API, intégration newsletter (beehiiv/Resend), landing page marketing, SEO

## Installation locale

### 1. Prérequis
- Node.js 18+ et npm
- Un compte Supabase gratuit (https://supabase.com)

### 2. Configuration Supabase
1. Crée un nouveau projet sur https://supabase.com
2. Dans **Project Settings → API**, copie :
   - `Project URL` → `NEXT_PUBLIC_SUPABASE_URL`
   - `anon public` key → `NEXT_PUBLIC_SUPABASE_ANON_KEY`
3. Dans **SQL Editor**, exécute **dans l'ordre** :
   - `supabase/migrations/20260510000001_initial_schema.sql` (schéma initial)
   - `supabase/migrations/20260510000002_multi_portfolio.sql` (multi-portefeuilles + import)
4. (Optionnel) Dans **Authentication → Providers**, désactive "Confirm email" pour les tests locaux

### 3. Lancement local
```bash
cp .env.example .env.local
# Édite .env.local avec tes vraies clés Supabase

npm install
npm run dev
```
Ouvre http://localhost:3000

### 4. Premier test
1. Va sur `/signup`, crée un compte avec email + mot de passe
2. Tu es redirigé vers `/app` avec un portefeuille "Principal" pré-rempli (35 500 € versés, 8 positions)
3. Crée un deuxième portefeuille via la sidebar → "Gérer les portefeuilles"
4. Switche entre les portefeuilles dans la sidebar
5. Essaie l'import CSV (page Import / Export, format générique)

## Format CSV générique (pour tes propres imports)

```csv
date,account,type,ticker,qty,price,fees,amount,notes
2024-01-15,PEA,Dépôt,,0,0,0,10000,Versement initial
2024-01-20,PEA,Achat,CW8,12,480.50,5,0,
2024-06-12,CTO,Dividende,AAPL,0,0,0,2.50,Div. trimestriel
2025-04-22,CTO,Vente,AAPL,3,192.40,1,0,Allègement
```
Le séparateur peut être `,` ou `;`. Les dates peuvent être `aaaa-mm-jj` ou `jj/mm/aaaa`. Les décimales peuvent être `.` ou `,`.

## Déploiement production (Vercel)

```bash
git init && git add . && git commit -m "Sprint 2"
git remote add origin git@github.com:ton-user/portfolio-tracker.git
git push -u origin main
```
Sur vercel.com, importe le repo GitHub. Ajoute les 2 variables d'environnement. Dans Supabase, configure le Site URL et les Redirect URLs avec ton domaine Vercel.

## Architecture

```
src/
├── app/
│   ├── (app)/                    # Routes protégées
│   │   ├── layout.tsx            # Sidebar + check auth + portfolios
│   │   ├── page.tsx              # Dashboard
│   │   ├── transactions/         # CRUD transactions
│   │   ├── positions/            # Vue positions
│   │   ├── allocation/           # NEW: allocation vs cible
│   │   ├── backtest/             # Module backtest
│   │   ├── cours/                # Édition prix
│   │   ├── import/               # NEW: import/export CSV
│   │   ├── portfolios/           # NEW: gestion multi-portfolios
│   │   └── settings/             # Allocation cible
│   ├── login/, signup/           # Auth pages
│   ├── auth/callback/            # OAuth callback
│   ├── page.tsx                  # Landing marketing
│   └── layout.tsx                # Root layout
├── components/
│   ├── Sidebar.tsx               # Nav + portfolio selector
│   ├── PortfolioSelector.tsx     # NEW: dropdown switcher
│   ├── KpiCard.tsx
│   └── Badges.tsx
├── lib/
│   ├── calc/                     # Logique métier (positions, XIRR, backtest)
│   ├── supabase/                 # Clients
│   ├── actions.ts                # Server actions (CRUD + import)
│   ├── csv.ts                    # NEW: parsers brokers + export
│   ├── portfolio.ts              # NEW: helper portfolio actif
│   ├── fetchData.ts              # Server-side data fetching
│   ├── format.ts                 # Formatters
│   └── types.ts
└── middleware.ts

supabase/migrations/              # 2 migrations à exécuter
```

## Sécurité

- **RLS** activée sur toutes les tables (portfolios, transactions, tickers, target_allocation)
- **Server Components** par défaut
- **Server Actions** pour toutes les mutations
- **Cookies httpOnly** pour les sessions Supabase
- Le cookie `active_portfolio_id` est non-sensible (juste un UUID — l'autorisation est vérifiée côté serveur via RLS)

## Réglementation

Outil de suivi pédagogique. Aucune recommandation personnalisée, aucune exécution d'ordres, aucun rapprochement broker automatique. Pas de besoin de statut CIF/PSI.

## Licence

Code propriétaire. Tous droits réservés.
