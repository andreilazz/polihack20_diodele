# Skill-Swap

> **Notă (WIP / Draft):** Această documentație reflectă **versiunea inițială** a proiectului și poate suferi modificări pe parcursul hackathonului.

---

## 1. Despre proiect

**Skill-Swap** este o platformă de schimb de cunoștințe (**Studii & Hobby**) bazată pe **Credite** (model Time-Banking, fără bani reali):

- **Unitate de schimb:** `1 Credit = 30 min` de mentorat/sesiune.
- **Bonus de pornire:** **2 Credite** acordate automat la înregistrare.
- **Sistem Escrow:** Creditele sunt blocate temporar la rezervare și eliberate doar după confirmarea finalizării sesiunii.
- **Verificare dovezi:** Utilizatorii încarcă dovezi de competență salvate pe profil pentru credibilitate.
- **Rank-uri & Study Squads:** Sistem de progres bazat pe XP și sesiuni de grup cu împărțirea costului (**Split-Credit**).

---

## 2. Navigare & Ecrane

*Direcție actuală: **5 tab-uri** într-un Bottom Navigation Bar (mobile-first).*

- **Caută:**
  - Salut personalizat + sold curent de credite.
  - Card de căutare cu 4 câmpuri: **Categorie** (Studii / Hobby), **Materie / Skill** (cu autocomplete), **Când & Mod** (Online / Fizic) și **Participanți** (1:1 vs. Grup Split-Credit).
  - Listă de mentori ordonați după Rank și Rating.
- **Publică:**
  - Flux ghidat pas-cu-pas: **Intenție** (*Predau* / *Cer Ajutor*) → **Nișă** → **Încărcare dovadă** (salvată pe profil) → **Detalii & publicare**.
- **Sesiunile tale:**
  - Tab-uri: `Viitoare` / `Încheiate` / `Anulate`.
  - Card de statistici (credite economisite, sesiuni finalizate).
  - Sistem Escrow cu `Confirmă Finalizarea` / scanare QR și evaluare **1–5 stele**.
- **Mesaje:**
  - Inbox anti-spam activat exclusiv pe rezervări sau cereri acceptate.
  - Acces rapid la link-uri **Online** sau locație **Fizic** și chat de grup pentru **Study Squads**.
- **Profil:**
  - Portofel credite.
  - Sistem **XP / Rank**:
    - `Novice` — multiplicator `1x`
    - `Peer Mentor` — prioritate în listări + insignă
    - `Teaching Assistant` — multiplicator `1.25x` + sesiuni de grup
    - `Grandmaster` — multiplicator `1.5x` + până la 4 elevi simultan
  - Secțiunea **Study Squad**: link de invitație și gestionare **Split-Credit**.

---

## 3. Flux principal (End-to-End)

```text
Înregistrare (2 Credite)
  → Căutare mentor / skill
  → Rezervare (blocare în Escrow + activare Chat)
  → Confirmare finalizare (eliberare Credite + XP / Rank)
  → Reinvestire credite în sesiuni noi
```

---

## 4. Direcție UI/UX & Paletă 60-30-10

- **Zero-Friction:** Interfață extrem de clară și intuitivă, accesibilă oricui din prima utilizare.
- **Regulă cromatică:** Fără alb pur (`#FFFFFF`) și fără negru pur (`#000000`).
- **60% Fundal (Neutre calde):**
  - Light Mode: `#F9F8F6` / `#F4F6F8`
  - Dark Mode: `#141821`
- **30% Culoare primară:** Albastru-petrol (**Teal**), **Indigo blând** sau **Verde salvie**.
- **10% Culoare de accent:** **Amber** (chihlimbar), **Coral** sau **Portocaliu cald** (exclusiv pentru CTA-uri, notificări, credite și gamificare).

---

## 5. Stack tehnic (În curs de stabilire)

- **Frontend:** TypeScript *(stack-ul UI urmează să fie ales)*.
- **Bază de date:** SQL manual.
