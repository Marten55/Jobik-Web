# Jobík — verejná statická stránka

Statický Next.js web (`output: export`) verejnej časti Jobíka — **O aplikácii + registrácia** —
nasadzovaný na **GitHub Pages**. Toto je samostatný **verejný** repo len s webom;
backend a platená appka žijú v samostatnom **súkromnom** repe (`Marten55/Jobik`).

## Stránky
- `/` — „O aplikácii": ako to funguje, balíky (Start/Profi/Premium), registračný formulár

Registračný formulár POSTuje na verejný endpoint backendu (názov cesty je historický, bezplatné demo sa už neponúka):
`POST {NEXT_PUBLIC_API_BASE}/api/demo-request`.

## Env premenné (build-time, nastavené vo workflowe)
| Premenná | Účel | Hodnota |
|---|---|---|
| `NEXT_PUBLIC_API_BASE` | backend appky (kam ide formulár) | `https://api.admtechnics.sk` |
| `NEXT_PUBLIC_APP_URL` | platená appka (odkazy „Prihlásiť sa") | `https://jobik.admtechnics.sk` |
| `NEXT_PUBLIC_BASE_PATH` | podcesta na Pages | *(prázdne — beží na vlastnej doméne `registracia.admtechnics.sk`)* |

## Lokálne
```bash
npm install
npm run dev        # http://localhost:3000
npm run build      # statický export do out/
```

## Deploy
Automaticky cez GitHub Actions (`.github/workflows/pages.yml`) pri každom push na `master`.
Výstup `out/` sa nasadí na GitHub Pages → **`https://registracia.admtechnics.sk`**
(vlastná doména cez `public/CNAME`).

### Manuálne kroky (jednorazovo)
1. **DNS (Websupport, admtechnics.sk):** CNAME `registracia` → `marten55.github.io`.
2. **Backend (Render):** do `FRONTEND_ORIGINS` (CORS) pridať `https://registracia.admtechnics.sk`,
   inak formulár hlási „Failed to fetch".
