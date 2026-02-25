# LOKYN

Ton compagnon de discipline quotidienne.

## Stack

- Vite + React 18 + TypeScript
- Tailwind CSS + shadcn-ui
- Supabase (auth + base de données)
- React Query (TanStack)
- PWA (vite-plugin-pwa)

## Développement local

```sh
# 1. Installer les dépendances
npm install

# 2. Copier les variables d'environnement
cp .env.example .env
# Renseigner VITE_SUPABASE_URL et VITE_SUPABASE_PUBLISHABLE_KEY

# 3. Lancer le serveur de développement
npm run dev
```

## Variables d'environnement requises

```
VITE_SUPABASE_PROJECT_ID=...
VITE_SUPABASE_URL=https://....supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=...
```

## Scripts

| Commande | Description |
|---|---|
| `npm run dev` | Serveur de développement (port 8080) |
| `npm run build` | Build de production |
| `npm run preview` | Prévisualisation du build |
| `npm test` | Tests unitaires |
