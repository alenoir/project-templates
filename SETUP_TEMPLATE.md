# Template : Init Projet Next.js + GitHub + Neon + Vercel

## Pre-requis

- [ ] Node.js >= 18
- [ ] pnpm (ou npm/yarn)
- [ ] `gh` CLI authentifie (`gh auth login`)
- [ ] `vercel` CLI authentifie (`vercel login`)
- [ ] `neonctl` CLI authentifie (`neonctl auth`) — install : `npm i -g neonctl`
- [ ] Compte Neon (https://neon.tech)
- [ ] Compte Vercel (https://vercel.com)

---

## Etape 1 — Scaffold Next.js

```bash
pnpm create next-app@latest . \
  --typescript \
  --tailwind \
  --eslint \
  --app \
  --src-dir \
  --import-alias "@/*" \
  --use-pnpm
```

## Etape 2 — Git + GitHub

```bash
# Init (si pas deja fait)
git init

# Premier commit
git add -A
git commit -m "chore: scaffold Next.js project"

# Creer le repo GitHub et pusher
gh repo create <nom-du-projet> --public --source=. --push
```

## Etape 3 — Base de donnees Neon

```bash
# Installer neonctl si besoin
npm i -g neonctl

# Creer un projet Neon
neonctl projects create --name <nom-du-projet>

# Recuperer la connection string
neonctl connection-string --project-id <project-id>
```

### Configurer l'ORM (Drizzle)

```bash
pnpm add drizzle-orm @neondatabase/serverless
pnpm add -D drizzle-kit
```

Creer `drizzle.config.ts` :

```ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

Creer `src/db/index.ts` :

```ts
import { neon } from "@neondatabase/serverless";
import { drizzle } from "drizzle-orm/neon-http";

const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle(sql);
```

Creer `src/db/schema.ts` :

```ts
import { pgTable, serial, text, timestamp } from "drizzle-orm/pg-core";

// Exemple de table
export const example = pgTable("example", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  createdAt: timestamp("created_at").defaultNow(),
});
```

```bash
# Generer et appliquer la migration
pnpm drizzle-kit generate
pnpm drizzle-kit push
```

## Etape 4 — Variables d'environnement

Creer `.env.local` :

```env
DATABASE_URL=postgresql://...@ep-xxx.region.aws.neon.tech/neondb?sslmode=require
```

Verifier que `.env.local` est dans `.gitignore`.

Creer `.env.example` (sans les vraies valeurs) :

```env
DATABASE_URL=postgresql://user:password@host/database?sslmode=require
```

## Etape 5 — Deploiement Vercel

```bash
# Lier le projet
vercel link

# Ajouter les variables d'environnement
vercel env add DATABASE_URL

# Premier deploiement
vercel --prod
```

Ou directement via le dashboard Vercel :
1. Importer le repo GitHub
2. Ajouter `DATABASE_URL` dans Settings > Environment Variables
3. Deploy

## Etape 6 — CI/CD automatique

Une fois le repo GitHub lie a Vercel :
- Chaque `push` sur `main` → deploy en production
- Chaque PR → deploy de preview

## Etape 7 — Commit final

```bash
git add -A
git commit -m "chore: setup Neon + Drizzle + Vercel"
git push
```

---

## Structure finale attendue

```
.
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   └── db/
│       ├── index.ts
│       └── schema.ts
├── drizzle/
│   └── 0000_*.sql
├── drizzle.config.ts
├── .env.local          (git-ignored)
├── .env.example
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── pnpm-lock.yaml
```

---

## Commandes utiles

| Action | Commande |
|---|---|
| Dev local | `pnpm dev` |
| Build | `pnpm build` |
| Migration Drizzle | `pnpm drizzle-kit push` |
| Generer migration | `pnpm drizzle-kit generate` |
| Studio Drizzle (UI) | `pnpm drizzle-kit studio` |
| Deploy preview | `vercel` |
| Deploy prod | `vercel --prod` |
| Status Neon | `neonctl projects list` |
