# Functioneel Ontwerp
# Dynet — Glasvezel Installatie Management Systeem

**Versie:** 1.0
**Datum:** 5 mei 2026
**Status:** Definitief

---

## Inhoudsopgave

1. Inleiding
2. Doelgroep & Gebruikers
3. Hoofdfuncties op hoofdlijnen
4. Gebruikersrollen
5. Schermen & Functionaliteit
6. Processen
7. Begrippen & Definities

---

## 1. Inleiding

### Wat is Dynet?

Dynet is een digitaal systeem waarmee glasvezelinstallaties in gebouwen worden gepland, uitgevoerd en bijgehouden. Het systeem verbindt planners, technici en monteurs met elkaar en geeft iedereen precies de informatie die hij of zij nodig heeft om het werk te doen.

### Waarom bestaat Dynet?

Bij de uitrol van glasvezel in een gemeente zijn veel partijen betrokken: planners die afspraken maken, technici die de bedrading inspecteren, monteurs die de aansluiting installeren en leidinggevenden die de voortgang bewaken. Zonder een centraal systeem raken afspraken kwijt, wordt dubbel werk gedaan en is er geen overzicht.

Dynet lost dit op door één centrale plek te zijn waar iedereen zijn werk bijhoudt.

### Wat levert het op?

- Minder miscommunicatie tussen teams
- Altijd actueel overzicht van de voortgang per wijk en gebouw
- Digitale handtekeningen en rapporten — geen papierwerk meer
- Minder gemiste of dubbel geplande afspraken

---

## 2. Doelgroep & Gebruikers

Dynet wordt gebruikt door medewerkers van de aannemer en/of gemeente die betrokken zijn bij de glasvezeluitrol. Er zijn zes typen gebruikers, elk met een eigen taak.

---

## 3. Hoofdfuncties op hoofdlijnen

| Functie | Wat doet het? |
|--------|---------------|
| Locatiebeheer | Steden, gebieden, wijken en gebouwen beheren |
| Afspraakplanning | Afspraken inplannen voor technische schouw en installatie |
| Voortgangsbewaking | Per gebouw en woning zien hoe ver de installatie is |
| Rapportage | Handtekeningen en rapporten uploaden na een bezoek |
| Kalender | Overzicht van alle geplande afspraken |
| Gebruikersbeheer | Medewerkers aanmaken, wijzigen en verwijderen |
| Import | Wijkdata in bulk inladen vanuit een Excel-bestand |

---

## 4. Gebruikersrollen

Er zijn zes rollen in Dynet. Elke rol ziet alleen wat relevant is voor zijn of haar werk.

---

### 4.1 Beheerder (Admin)

**Wie:** Projectleider of systeembeheerder

**Wat kan deze persoon?**
- Alles in het systeem zien en beheren
- Nieuwe gebruikers aanmaken en verwijderen
- Steden, gebieden en wijken aanmaken
- Statistieken en voortgang van het hele project inzien
- Zowel de Technische Planning als de HAS Planning opstarten voor een gebouw

---

### 4.2 Technische Planner (TechnischePlanning)

**Wie:** Planner verantwoordelijk voor de technische schouw

**Wat kan deze persoon?**
- Afspraken inplannen voor de technische inspectie van woningen
- Per gebouw een schema opstellen met datum, tijdstip en schouwer
- Kalender bekijken met alle geplande technische afspraken
- Conflicten zien als een tijdslot al bezet is

---

### 4.3 Technische Schouwer (TechnischeSchouwer)

**Wie:** Technisch inspecteur die woningen bezoekt

**Wat kan deze persoon?**
- Zijn eigen geplande afspraken zien
- Per woning de details bekijken
- Na het bezoek een rapport uploaden en digitaal ondertekenen

---

### 4.4 HAS Planner (HASPlanning)

**Wie:** Planner verantwoordelijk voor de daadwerkelijke glasvezelinstallatie

**Wat kan deze persoon?**
- Afspraken inplannen voor de HAS-installatie bij woningen
- Onderscheid maken tussen drie afspraaktypen: installatie, storing of klacht
- Bij een klacht: klachtomschrijving toevoegen
- Kalender bekijken met alle HAS-afspraken

---

### 4.5 HAS Monteur (HASMonteur)

**Wie:** Monteur die de glasvezel aansluit in de woning

**Wat kan deze persoon?**
- Zijn eigen geplande afspraken zien
- Per woning de technische details bekijken
- Na het bezoek een rapport uploaden en digitaal ondertekenen

---

### 4.6 Werkvoorbereider (Werkvoorbereider)

**Wie:** Medewerker die gebouwen technisch voorbereidt

**Wat kan deze persoon?**
- De plattegrond (layout) van een gebouw configureren
- Per verdieping kabelnummers en kabellengte invoeren
- Een installatieschema voor het gebouw aanmaken

---

## 5. Schermen & Functionaliteit

### 5.1 Inlogscherm

De gebruiker logt in met e-mailadres en wachtwoord. Na succesvolle login wordt hij automatisch doorgestuurd naar het scherm dat bij zijn rol hoort. De sessie blijft actief totdat de gebruiker uitlogt.

---

### 5.2 Dashboard (alleen Admin)

Het eerste scherm na inloggen voor de beheerder. Toont een samenvatting van het hele project:

- Aantal steden, gebieden, wijken en gebouwen
- Totaal aantal woningen
- Voltooide installaties
- Openstaande installaties
- Geplande afspraken

---

### 5.3 Locatiebeheer

De locaties zijn opgebouwd in een vaste volgorde:

```
Stad
 └── Gebied
      └── Wijk
           └── Gebouw
                └── Woning
```

**Stad:** De beheerder kan steden aanmaken en verwijderen.

**Gebied:** Per stad worden gebieden aangemaakt.

**Wijk:** Per gebied worden wijken aangemaakt. De volgorde van wijken kan worden aangepast door ze te slepen. Wijkdata kan ook in bulk worden geïmporteerd via een Excel-bestand.

**Gebouw:** Binnen een wijk worden gebouwen getoond. Per gebouw is zichtbaar:
- Adres en postcode
- Aantal woningen
- Voortgang van de installatie (visueel per verdieping)
- Of het gebouw geblokkeerd is

Een gebouw kan worden **geblokkeerd** met een reden (bijv. toegang geweigerd). Geblokkeerde gebouwen kunnen niet ingepland worden totdat ze zijn gedeblokkeerd.

Filteropties per gebouw:
- Met of zonder bestand
- Laag bouw / Hoogbouw / Duplex
- Met afspraak / Zonder afspraak
- Klaar / Nog niet klaar / Geblokkeerd

---

### 5.4 Woningdetails

Per woning is het volgende zichtbaar (afhankelijk van de rol):

**Algemene informatie**
- Adres, huisnummer, toevoeging, postcode, complexnaam
- Contactgegevens bewoner (telefoon, e-mail)

**Technische velden (voor technici)**
- IP Vezel, ODF, AP, DP, Laswerk, Civiel status
- Glasvezelstatus (voltooid / niet voltooid)

**Technische schouw**
- Ingeplande afspraak (datum, tijdstip)
- Naam van de schouwer
- Geüpload rapport
- Digitale handtekening

**HAS installatie**
- Ingeplande afspraak (datum, tijdstip, type)
- Naam van de monteur
- Geüpload rapport
- Digitale handtekening

Een woning is **voltooid** zodra zowel het rapport als de handtekening aanwezig zijn.

---

### 5.5 Afspraken Inplannen

Er zijn twee aparte planningsstromen:

#### Technische Planning

De planner opent een gebouw en plant per woning een afspraak in:
- Datum
- Begintijd en eindtijd
- Welke schouwer

Het systeem controleert automatisch op **tijdconflicten**: als een schouwer op dat tijdstip al ergens anders gepland staat, wordt dat gemeld.

Afspraken kunnen voor het hele gebouw tegelijk worden ingepland (bulk).

#### HAS Planning

Werkt hetzelfde als de technische planning, maar dan voor de HAS-monteur. Extra keuze bij het aanmaken van een afspraak:

| Type | Wanneer |
|------|---------|
| HAS Installatie | Standaard eerste installatie |
| Storing | Terugkomst bij technisch probleem |
| Klacht | Bewoner heeft een klacht — klachtomschrijving verplicht |

---

### 5.6 Kalender

Overzicht van alle geplande afspraken in een kalenderweergave (maand, week of dag). Elke medewerker heeft een eigen kleur zodat direct zichtbaar is wie wat doet. De kalender is te filteren op persoon.

---

### 5.7 Gebouwlayout (Werkvoorbereider)

De werkvoorbereider stelt de plattegrond van een gebouw in:
- Kiest het type gebouwblok (bijv. linkervleugel, rechtervleugel, duplex, enz.)
- Vult per verdieping in welke woning erbij hoort
- Voert het kabelnummer en de kabellengte in
- Maakt het installatieschema aan

Dit schema wordt gebruikt om de voortgang per verdieping visueel te tonen.

---

### 5.8 Wijk Importeren

Wijkdata kan worden geïmporteerd vanuit een Excel-bestand (.xlsx, .xls of .csv):

1. Bestand uploaden (max. 50 MB)
2. Systeem toont een **preview**: hoeveel gebouwen en woningen worden geïmporteerd
3. Systeem controleert op **conflicten**: zijn er al gebouwen met hetzelfde adres?
4. Keuze: nieuw aanmaken of bestaande gegevens bijwerken
5. Import uitvoeren — voortgang wordt getoond

Na import is direct zichtbaar hoeveel gebouwen en woningen zijn toegevoegd.

---

### 5.9 Gebruikersbeheer (alleen Admin)

De beheerder kan:
- Nieuwe gebruikers aanmaken met naam, e-mail, wachtwoord en rol(len)
- Een kleur toekennen aan een gebruiker (zichtbaar in de kalender)
- Gebruikers zoeken en filteren op rol
- Gebruikersgegevens wijzigen
- Gebruikers verwijderen

---

## 6. Processen

### 6.1 Volledige installatieflow per woning

```
1. Wijk wordt geïmporteerd (Admin / Excel)
        ↓
2. Gebouwlayout wordt ingesteld (Werkvoorbereider)
        ↓
3. Technische schouw wordt ingepland (Technische Planner)
        ↓
4. Schouwer bezoekt woning, uploadt rapport + handtekening (Technische Schouwer)
        ↓
5. HAS installatie wordt ingepland (HAS Planner)
        ↓
6. Monteur bezoekt woning, uploadt rapport + handtekening (HAS Monteur)
        ↓
7. Woning staat als VOLTOOID in het systeem ✓
```

---

### 6.2 Afspraak plannen (stap voor stap)

1. Planner opent een gebouw
2. Kiest de planningsflow (Technisch of HAS)
3. Selecteert datum, begin- en eindtijd
4. Kiest de medewerker die op bezoek gaat
5. Systeem controleert op conflicten
6. Bij conflict: melding tonen, planner past tijdstip aan
7. Afspraak opslaan — direct zichtbaar in kalender en woningdetails

---

### 6.3 Rapport indienen na bezoek

1. Medewerker logt in en opent zijn afspraak
2. Bekijkt de woningdetails
3. Uploadt het rapport (foto of PDF)
4. Zet digitale handtekening
5. Woning wordt als behandeld gemarkeerd

---

## 7. Begrippen & Definities

| Begriff | Betekenis |
|---------|-----------|
| **Stad** | Hoogste locatieniveau, bijv. Amsterdam |
| **Gebied** | Onderdeel van een stad, bijv. Noord |
| **Wijk** | Onderdeel van een gebied, bijv. Buiksloot |
| **Gebouw** | Een adres met één of meerdere woningen |
| **Woning / Appartement** | Individuele woonaansluiting die glasvezel krijgt |
| **Laag bouw** | Gebouw met weinig verdiepingen |
| **Hoogbouw (HB)** | Gebouw met veel verdiepingen |
| **Duplex** | Gebouw met duplexstructuur |
| **Technische schouw** | Inspectie vóór de installatie |
| **HAS installatie** | Daadwerkelijke glasvezelaansluiting in de woning |
| **Storing** | Terugkomstbezoek bij een technisch probleem |
| **Klacht** | Terugkomstbezoek op verzoek van de bewoner |
| **Handtekening** | Digitale bevestiging dat het werk is gedaan |
| **Rapport** | Verslag van het bezoek (foto of document) |
| **Geblokkeerd gebouw** | Gebouw dat niet ingepland kan worden (bijv. geen toegang) |
| **Voltooid** | Woning heeft rapport én handtekening van beide workflows |
| **Layout** | Plattegrond van een gebouw met verdiepingen en kabels |
| **Import** | Bulkupload van wijkdata via Excel |
| **Conflict** | Twee afspraken overlappen in tijd voor dezelfde medewerker |
| **fcStatusHas** | Technisch veld: geeft aan of glasvezel fysiek is voltooid |
| **ODF / AP / DP** | Technische aansluitpunten in het glasvezelnetwerk |

---

*Dynet — Glasvezel Installatie Management Systeem*
*Functioneel Ontwerp v1.0 — 5 mei 2026*
