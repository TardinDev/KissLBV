# KissLBV

**L'appli de rencontre de Libreville.** Swipes authentiques, matchs vérifiés,
chat temps réel. React Native · Expo 54 · Supabase · TypeScript.

![Dark first, 2026 design](./assets/images/icon.png)

---

## Démarrage rapide

```bash
# 1. Dépendances
bun install            # ou pnpm / npm / yarn

# 2. Variables d'environnement
cp .env.example .env   # puis remplir EXPO_PUBLIC_SUPABASE_*

# 3. Base de données (Supabase local)
npx supabase start
npx supabase db reset   # applique les migrations + seed

# 4. Générer les types TypeScript
bun run db:gen-types

# 5. Lancer l'app
bun run start           # Expo Dev Client
bun run ios             # simulator iOS
bun run android         # émulateur Android
```

## Scripts

| Commande              | Description                                    |
| --------------------- | ---------------------------------------------- |
| `bun run start`       | Serveur de dev Expo                            |
| `bun run typecheck`   | `tsc --noEmit` strict                          |
| `bun run lint`        | ESLint + Prettier                              |
| `bun run format`      | Auto-format                                    |
| `bun run db:push`     | Applique les migrations locales sur le remote  |
| `bun run db:reset`    | Réinitialise la DB locale                      |
| `bun run db:gen-types`| Types TS depuis la DB locale                   |
| `bun run build:ios`   | EAS build iOS (profil production)              |
| `bun run build:android` | EAS build Android (AAB)                      |
| `bun run submit:ios`  | Soumission App Store                           |
| `bun run submit:android` | Soumission Play Store                       |

## Structure

Voir [`CLAUDE.md`](./CLAUDE.md) — documentation complète de l'archi,
conventions, build et sécurité.

## Stack

- Expo SDK 54 / RN 0.81 / React 19 / New Architecture
- expo-router v5 (file-based routing)
- NativeWind 4 + Tailwind CSS
- Zustand 5 + TanStack Query 5
- react-native-reanimated 4 + gesture-handler 2
- Supabase (Auth + Postgres 15 + PostGIS + Realtime + Storage)
- EAS Build / Submit / Update

## Licence

Propriétaire © 2026 KissLBV — Libreville, Gabon. Tous droits réservés.
# KissLBV
