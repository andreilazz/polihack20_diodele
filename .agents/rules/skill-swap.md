# Reguli Proiect — Skill-Swap (Frontend & DB)

## 1. Context & Flexibilitate
- Proiectul **Skill-Swap** (schimb de cunoștințe Studii & Hobby bazat pe Credite, Escrow, verificare dovezi, Rank-uri și Study Squads) este în versiune inițială (**Draft**) — fluxurile, ecranele și regulile de business se pot modifica pe parcursul hackathonului.
- **Sursă de adevăr:** Promptul curent al utilizatorului are întotdeauna prioritate față de `README.md` sau codul anterior.
- **Modularitate:** Scrie componente decuplate și ușor de modificat/înlocuit. Nu bloca arhitectura în presupuneri rigide.
- Limba interfeței (UI copy, butoane, etichete, erori): **Română**, clară și directă, fără termeni tehnici.

## 2. Design System & UX (Zero-Friction, intuitiv pentru oricine)
- **Accesibilitate maximă:** Interfața trebuie să fie suficient de simplă încât să o poată folosi oricine din prima (inclusiv un copil). Maxim o acțiune principală (CTA) clară per ecran, pași ghidați, zero pereți de text, iconițe explicite (`lucide-react`).
- **Layout:** Mobile-first, cu navigare rapidă (direcție actuală: Bottom Navigation Bar cu tab-uri principale, dar adaptabilă la modificări ulterioare).
- **Suprascriere `shadcn`:** Elimină aspectul rigid/SaaS alb-negru al `shadcn`. Aplică forme calde și tactile:
  - Carduri/containere: `rounded-2xl` sau `rounded-3xl`, spațiere generoasă.
  - Butoane/chip-uri/badge-uri: `rounded-full` sau `rounded-2xl`, înălțime minimă `48px` pe mobil, feedback vizual clar la click (`active:scale-[0.98]`).
  - Tipografie: font geometric prietenos (ex. `Plus Jakarta Sans` sau `Nunito`), contrast bun și ierarhie clară.
- **Paletă 60-30-10 (interzis `#FFFFFF` pur și `#000000` pur):**
  - **60% Fundal (Neutre calde):** Dark Mode `#141821` (suprafețe `#1C2230`, borduri `#2A3244`); Light Mode `#F9F8F6` sau `#F4F6F8` (suprafețe `#FDFCFB`).
  - **30% Culoare primară (Încredere & claritate):** Albastru-petrol (Teal, ex. `#14B8A6` / `#0D9488`), Indigo blând sau Verde salvie pentru navigație activă, status verificat și progres.
  - **10% Culoare de accent (Acțiune & recompensă):** Chihlimbar (`#F59E0B`), Portocaliu cald (`#F97316`) sau Coral (`#FB7185`) exclusiv pentru butoane principale, notificări, credite și gamificare.
- **Fără clișee AI:** Interzis gradienți neon mov-albastru, efecte glow exagerate sau texte generice.

## 3. Coordonare Skill-uri & Cod (TypeScript)
- `caveman`: Răspunsuri ultra-scurte (doar acțiuni, cod, comenzi, erori).
- `frontend-design` + `shadcn`: Componente curate, responsive, stilizate prin variabile CSS semantice pentru paleta 60-30-10.
- `vercel-react-best-practices`: Fără re-render-uri inutile, fără waterfall-uri de fetch, tipare stricte TypeScript (`tsconfig.json`).
- **Bază de date:** Tabelele și interogările SQL se fac manual (fără Supabase și fără ORM-uri necerute). Nu genera conexiuni sau scheme fără cerere explicită.

## 4. Economie de Tokenuri & Limite Repo
- **Nu citi și nu indexa:** `node_modules/`, `package-lock.json`, `dist/`, `build/`, `.git/`.
- Citește și modifică strict fișierele necesare task-ului curent.
- Înainte de a instala pachete în `package.json`, anunță scurt pachetul și scopul lui.
- Nu modifica fișiere de backend dacă nu se cere explicit.
