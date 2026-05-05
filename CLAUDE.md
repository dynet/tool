# CLAUDE.md — Dynet Fiber Installation Management System

> Context voor het werken aan de Dynet applicatie.
> Lees dit voordat je begint met coderen.

---

## Wat is Dynet?

Dynet is een **fiber installatie management systeem** voor Nederlandse gemeenten en aannemers.
Het beheert gebouwindelingen, afspraakplanning, glasvezelinstallatie workflows en volgt projectvoortgang op meerdere organisatieniveaus.

**Hiërarchie:** Stad → Gebied → Wijk → Gebouw → Woning/Appartement

**Gebruikers:** Gemeenten, aannemers, technici (monteurs, schouwers, planners)

---

## Tech Stack

| Laag | Technologie |
|------|-------------|
| Frontend | React 18 (Hooks-based) |
| Routing | React Router v6 |
| HTTP | Axios (met interceptors) |
| State | React Context API |
| Drag & Drop | React Beautiful DND |
| Kalender | React Big Calendar |
| Styling | CSS-in-JS + inline styles |
| Backend | Node.js/Express op Render.com |
| Auth | httpOnly cookies (withCredentials) |
| Build | Create React App (webpack) |

**Backend URL:** `https://backend-p8or.onrender.com`
**Lokaal draaien:** `node /Users/rivaldomacandrew/Downloads/server.mjs` → http://localhost:3456/tool/

---

## Rollen (RBAC)

| Rol | Omschrijving | Toegang |
|-----|-------------|---------|
| `Admin` | Beheerder | Alles: gebruikersbeheer, statistieken, alle schermen |
| `TechnischePlanning` | Planner technische schouw | Afspraken plannen voor TS, kalender |
| `TechnischeSchouwer` | Technisch inspecteur | Eigen appartement-view, rapport/handtekening |
| `HASPlanning` | HAS planner | HAS afspraken plannen, kalender |
| `HASMonteur` | HAS installateur | Eigen appartement-view, rapport/handtekening |
| `Werkvoorbereider` | Werkvoorbereider | Gebouwlayout configureren |

Routing is rol-afhankelijk: hetzelfde `/apartment/:flatId` pad stuurt door naar een andere component per rol.

---

## Routes & Pagina's

```
/login                              → Inlogpagina (multi-stage animatie)
/                                   → Admin dashboard met statistieken
/city                               → Steden beheer en overzicht
/area/:areaId                       → Gebiedsbeheer voor een stad
/district/:areaId                   → Wijkbeheer met gebouwen
/building/:id                       → Gebouwdetails + woningenlijst
/building/layout/:id                → Gebouwlayout configuratie
/apartment/:flatId                  → Appartementdetails (rol-afhankelijk)
/admin-apartment/:flatId            → Admin-view appartement
/planning-apartment/:flatId         → TechnischePlanning-view
/ts-apartment/:flatId               → TechnischeSchouwer-view
/has-planning-apartment/:flatId     → HASPlanning-view
/hm-apartment/:flatId               → HASMonteur-view
/appointment-scheduler/:buildingId  → Technische planning afspraakplanner
/has-appointment-scheduler/:buildingId → HAS afspraakplanner
/admin-scheduling-selection/:buildingId → Admin kiest TP of HAS planning
/district-management/:areaId        → Wijk importeren/beheren
/calendar                           → Kalenderoverzicht (TP + HAS afspraken)
/users                              → Gebruikersbeheer (Admin only)
```

---

## API Endpoints

### Auth
```
POST   /auth                                          Inloggen (email, password)
GET    /refresh                                       Token vernieuwen (cookies)
```

### Gebruikers
```
GET    /api/users                                     Alle gebruikers
PUT    /api/users/:id                                 Gebruiker updaten (name, email, password, roles, color)
DELETE /api/users/:id                                 Gebruiker verwijderen
```

### Steden
```
GET    /api/city                                      Alle steden (met gebieden)
POST   /api/city                                      Nieuwe stad aanmaken
DELETE /api/city/:id                                  Stad verwijderen
```

### Gebieden
```
GET    /api/area/:areaId                              Gebieddetails (met wijken)
```

### Wijken
```
GET    /api/district/all                              Alle wijken
GET    /api/district/area/:areaId                    Wijken van een gebied
GET    /api/district/:districtId                     Wijk details (met gebouwen)
POST   /api/district/priority                        Wijk volgorde bijwerken
POST   /api/district/preview                         Excel-bestand preview
POST   /api/district/import-enhanced                 Wijk data importeren
POST   /api/district/check-conflicts                 Importconflicten controleren
```

### Gebouwen
```
GET    /api/building/:id                             Gebouw + woningen + layout
POST   /api/building/layout/:id                      Layout aanmaken
PUT    /api/building/layout/:id                      Layout bijwerken
POST   /api/building/block/:id                       Gebouw blokkeren (+ reden)
PUT    /api/building/unblock/:id                     Gebouw deblokkeren
```

### Appartementen
```
GET    /api/apartment/:flatId                        Appartement details
PUT    /api/apartment/:flatId/technische-planning    TP afspraak plannen
PUT    /api/apartment/:flatId/has-monteur            HAS afspraak plannen
GET    /api/apartment/appointments/all-technischeplanning?limit=500  Alle TP afspraken
GET    /api/apartment/appointments/all-hasmonteur?limit=500          Alle HAS afspraken
```

### Planning
```
POST   /api/schedule/:buildingId                     Installatieschema gebouw aanmaken
```

### Dashboard
```
GET    /api/dashboard/stats                          Statistieken
                                                     → totalCities, totalAreas, totalDistricts
                                                     → totalBuildings, totalFlats
                                                     → completedInstallations, pendingInstallations
                                                     → scheduledAppointments
```

---

## Data Modellen

### User
```typescript
{
  _id: string
  name: string
  email: string
  roles: Role[]           // 'Admin' | 'TechnischePlanning' | 'TechnischeSchouwer' | 'HASPlanning' | 'HASMonteur' | 'Werkvoorbereider'
  color: string           // hex kleurcode voor visuele identificatie
  createdAt: string
  updatedAt: string
}
```

### City → Area → District → Building → Apartment (hiërarchie)
```typescript
City    { _id, name, areas[] }
Area    { _id, name, cityId, districts[] }
District { _id, name, areaId, priority, buildings[] }
Building {
  _id, address, postalCode, city, district
  flats: Apartment[]
  fileUrl: string
  isBlocked: boolean
  blockReason: string
  layout: BuildingLayout
}
```

### Apartment (meest complex model)
```typescript
{
  _id: string
  adres: string
  huisNummer: string
  toevoeging: string          // A, B, etc.
  complexNaam: string
  postcode: string
  // Bewoner
  phone: string
  email: string
  // Glasvezel status
  fcStatusHas: string         // "2" = voltooid
  ipVezel: string
  ODF: string
  AP: string
  DP: string
  laswerk: string
  civilStatus: string
  // Technische Planning
  technischePlanning: {
    appointment: Appointment
    signature: string         // fileUrl
    report: string            // fileUrl
  }
  // HAS Monteur
  hasMonteur: {
    appointment: Appointment
    signature: string
    report: string
    type: 'HAS' | 'Storing' | 'Complaint'
    complaintDetails?: string
  }
  technischeSchouwerName: string
  hasMonteurName: string
}
```

### Appointment
```typescript
{
  date: string              // ISO date
  startTime: string         // HH:mm
  endTime: string           // HH:mm (moet na startTime zijn)
  weekNumber: number        // auto-berekend (ISO 8601)
  type: 'HAS' | 'Storing' | 'Complaint'
  complaintDetails?: string
}
```

### BuildingLayout
```typescript
{
  blockType: 'leftWing' | 'rightWing' | 'noStairs' | 'leftWingApart' |
             'rightWingApart' | 'leftWingNoBG' | 'rightWingNoBG' |
             'leftWingFlat' | 'rightWingFlat' | 'doubleNoBGsWing' |
             'doubleNoLeftBGWing' | 'doubleNoRightBGWing'
  floors: {
    flatId: string
    cableNumber: string     // CN
    cableLength: string     // CL
    completed: boolean
  }[]
}
```

---

## Gebouwtype logica

Gebouwtypes worden bepaald op basis van verdiepingen en woningcount:
- **Laag bouw** — weinig verdiepingen
- **Duplex** — duplex structuur
- **Hoog bouw** — hoogbouw (HB-prefix: `HB-{postcode}{count}{adres}`)

Verdieping parsing: `BG`, `H`, `GF`, `G`, `00`, cijfers `1–9`, letters `A–Z`

---

## Afspraak Scheduling Logica

### Technische Planning flow
1. Planner opent gebouw → `/appointment-scheduler/:buildingId`
2. Selecteert datum, start- en eindtijd, technische schouwer
3. Systeem detecteert tijdconflicten (409 response)
4. Bulk scheduling via `Promise.allSettled()` — deelsucces wordt getoond

### HAS Monteur flow
1. Planner opent gebouw → `/has-appointment-scheduler/:buildingId`
2. Kiest type: HAS / Storing / Complaint
3. Bij Complaint: klachtdetails verplicht
4. Zelfde conflict-detectie en bulk-logica

**Validatieregels:**
- Eindtijd moet na begintijd liggen
- Verleden datums geven waarschuwing (niet geblokkeerd)
- Geblokkeerde gebouwen (`isBlocked: true`) kunnen niet worden ingepland

---

## Wijk Import

- Bestandsformaten: `.xlsx`, `.xls`, `.csv`
- Max bestandsgrootte: 50MB
- Preview vóór import (conflict check)
- Conflicten: duplicate gebouwen worden gedetecteerd
- Modi: **Create** (nieuw) of **Update** (bestaand bijwerken)
- Statistieken na import: totalBuildings, totalFlats, buildingsWithMultipleFlats

---

## Authenticatie

- Login via `POST /auth` met `email` + `password`
- Sessie via **httpOnly cookies** (`withCredentials: true`)
- Token refresh via `GET /refresh` bij 403 response
- Bij 401 → automatisch uitloggen
- Rollen worden opgeslagen in `localStorage` als `roles` JSON

---

## UI Design Tokens

### Kleuren
```css
--primary:     #667eea, #3498db
--accent:      #764ba2
--success:     #27ae60, #2ecc71
--error:       #dc2626, #e83e8c
--text:        #374151, #6b7280, #9ca3af
--border:      #e5e7eb
--background:  #f9fafb
```

### Spacing
```
xs: 0.25rem  |  sm: 0.5rem  |  md: 1rem
lg: 1.5rem   |  xl: 2rem    |  2xl: 3rem
```

### Typografie
```
xs: 0.75rem  →  4xl: 2.25rem
```

### Breakpoints
```
sm: 640px  |  md: 768px  |  lg: 1024px  |  xl: 1280px
```

### Shadows & Borders
```css
box-shadow: 0 4px 6px rgba(0,0,0,0.05);
box-shadow: 0 8px 25px rgba(102,126,234,0.3);
border-radius: 4px | 8px | 10px | 16px
transition: 0.2s | 0.3s ease
```

### Z-index hiërarchie
```
dropdown: 1000  |  sticky: 1020  |  modal: 1050  |  tooltip: 1070
```

---

## UI Componenten

- `Button` — variants: primary, secondary, danger; sizes: small, medium, large
- `Input` — met validatie, iconen, error/helper tekst
- `Card` — header, content, footer, actions
- `Modal` — configureerbare grootte, escape/overlay sluiten
- `ConfirmDialog` — dual-action met loading state
- `AlertDialog` — single action
- `LoadingSpinner` — animated SVG circle
- `BounceLoader` — visuele feedback animatie
- Breadcrumb navigatie
- Kalender (React Big Calendar, maand/week/dag view)
- Drag & drop wijk-volgorde (React Beautiful DND)
- Gevirtualiseerde lijsten voor grote datasets

---

## Foutafhandeling & Status Codes

| Code | Betekenis | Actie |
|------|-----------|-------|
| 401 | Unauthorized | Automatisch uitloggen |
| 403 | Forbidden | Token refresh proberen |
| 409 | Conflict | Scheduling conflict tonen |
| 429 | Rate limit | "Wacht even" melding |
| 500+ | Server error | Retry optie tonen |

---

## Business Rules

1. **Voltooiing:** Appartement is voltooid als `signature` én `report` aanwezig zijn
2. **fcStatusHas `"2"`** = glasvezel voltooid
3. **Geblokkeerde gebouwen** kunnen niet ingepland worden
4. **Weeknummer** wordt automatisch berekend via ISO 8601
5. **Gebruikerskleur** wordt gecacht voor consistente kalenderweergave
6. **Wijk prioriteit** is drag & drop instelbaar
7. **Appartement adres** = straat + nummer + toevoeging [+ complexnaam]

---

## Lokale Ontwikkelomgeving

```bash
# Start de proxy server (lost CORS op + serveert static files)
node /Users/rivaldomacandrew/Downloads/server.mjs

# Open in browser
open http://localhost:3456/tool/

# Stop de server
kill $(lsof -ti:3456)
```

**Let op:** De JS bundles hebben de backend URL hardcoded als `http://localhost:3456` (gepatcht van `https://backend-p8or.onrender.com`). Bij een nieuwe build van de broncode moet dit opnieuw worden ingesteld.

---

## Projectstructuur (build output)

```
tool/
├── index.html
├── dynetLogo.png
├── build-version.txt          # 2026-02-24T22:17:45.291Z
├── asset-manifest.json
└── static/
    ├── js/
    │   ├── main.*.js          # Entry point, router, auth context
    │   ├── 206.*.chunk.js     # Login / auth flow
    │   ├── 572.*.chunk.js     # Gebruikersbeheer
    │   ├── 406.*.chunk.js     # District import
    │   ├── 407.*.chunk.js     # District management
    │   ├── 352.*.chunk.js     # Building details
    │   ├── 554.*.chunk.js     # Apartment detail (admin)
    │   ├── 778.*.chunk.js     # Appointment scheduler (TP)
    │   ├── 42.*.chunk.js      # Appointment scheduler (HAS)
    │   ├── 845.*.chunk.js     # Kalender
    │   ├── 870.*.chunk.js     # Building floor classificatie helpers
    │   ├── 918.*.chunk.js     # Building layout configuratie
    │   ├── 735.*.chunk.js     # UI component library
    │   └── ...                # Overige chunks (dashboard, area, city, etc.)
    └── css/
        └── main.*.css         # Alle stijlen
```

---

*Gegenereerd op: 2026-05-05 — Dynet Fiber Installation Management*
