# Skill Swap

Scheletul unei aplicații de schimb de cunoștințe pentru studii și hobby-uri, cu sesiuni rezervate pe bază de credite. Proiectul folosește Next.js App Router, TypeScript și CSS.

## Pornire locală

Ai nevoie de Node.js 20.9 sau mai nou și npm. Instalează dependențele cu `npm ci`.

După ce echipa de frontend adaugă `src/app/layout.tsx` și pagina principală `src/app/page.tsx`, pornește serverul de dezvoltare.

```bash
npm run dev
```

Deschide `http://localhost:3000`. Folosește `npm run typecheck` pentru verificarea tipurilor și `npm run build` pentru build-ul de producție.

## Structură

```text
src/
├── app/                        # Pagini, layouturi și stiluri
├── components/                 # Componente comune de frontend
└── server/
    └── README.md               # Modulele de date și logica serverului
```

## Ecrane planificate

| Rută | Ecran | Funcționalități prevăzute |
| --- | --- | --- |
| `/` | Caută | Filtre pentru studii și hobby-uri, rezultate cu mentori și rezervare |
| `/publica` | Publică | Oferte de predare, cereri de ajutor și dovezi de competență |
| `/sesiuni` | Sesiunile tale | Sesiuni viitoare, încheiate și anulate, confirmări și evaluări |
| `/mesaje` | Mesaje | Conversații individuale și de grup după rezervare sau acceptarea unei cereri |
| `/profil` | Profil | Portofel de credite, rang, dovezi și grupuri de studiu |

Componentele specifice unui ecran pot sta lângă pagina lui. Componentele refolosite între ecrane intră în `src/components/`, iar accesul la date și regulile aplicației intră în `src/server/`.
