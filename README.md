# Psykisk Helse – Mobilveileder & Mestringsstøtte



<img width="640" height="360" alt="image_acfae5f0-0700-4d77-9644-44cac1afc6ae" src="https://github.com/user-attachments/assets/808915ff-1b3c-4b3c-bd16-eec604de47e8" />



En responsiv, selvforsynt mobilwebapplikasjon utviklet på norsk for å gi strukturert, oversiktlig og tilgjengelig informasjon om vanlige psykiske helseutfordringer, symptomer, mestringsstrategier, beskyttelsesfaktorer og norske hjelpeinstanser.

> **Viktig merknad:** Innholdet i denne applikasjonen er kun ment for informasjons-, opplysnings- og strukturformål. Den erstatter ikke profesjonell medisinsk eller psykologisk vurdering, rådgivning eller behandling.

---

## Oversikt og arkitektur

Applikasjonen er bygget med **mobil-først-prinsippet** (`100dvh`, `viewport-fit=cover`, ingen horisontal rulling) og kombinerer **Android Material Design 3**-komponenter med **W3.CSS**-inspirert skuffenavigasjon (hamburger-meny) og fane-bar.

### Hovedfunksjoner
- **W3 Hamburger-skuff & fane-bar:** Berøringsvennlige navigasjonselementer (minimum `44×44 px` / `48×48 px`) med jevn overgang og tastaturstøtte (`Escape`).
- **Tilstandsoversikt (JSON-drevet):** Strukturert visning av **Angstlidelser**, **Depresjon**, **Utbrenthet** og **PTSD**, inndelt i undertyper, psykiske symptomer, fysiske symptomer og mestringsstrategier.
- **Søk og symptomkartlegging:** Sanntids fritekstsøk på tvers av alle tilstander, samt interaktive symptom-chips som hjelper brukeren å filtrere og sammenligne relevante tilstander.
- **4–4–6 Pusteøvelse:** Visuell, guidet pusteteller (4 sek. inn, 4 sek. hold, 6 sek. ut) for umiddelbar stressreduksjon og regulering.
- **Beskyttelsesfaktorer:** Interaktiv sjekkliste over fem sentrale faktorer som styrker psykisk motstandskraft.
- **Hjelp i Norge:** Direkte hurtiglenker (`tel:`) til **Mental Helse Hjelpetelefonen (`116 123`)**, **Legevakt (`116 117`)** og informasjon om **Fastlege / DPS**.

---

## SVG-ikoner og visuelle grafer for psykisk helse

Nedenfor finnes skalerbare, inline-klare **SVG-ikoner og infografikk-elementer** tilpasset appens Material Design 3-fargepalett (salviegrønn `#2E6F5E` og dempet lavendel `#5B5F97`).

### 1. Emosjonell balanse og sinnstilstand (Ikon)
Representerer indre ro, kognitiv balanse og mental klarhet.

```svg
<svg width="96" height="96" viewBox="0 0 96 96" fill="none" xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)" role="img" aria-label="Ikon for emosjonell balanse og psykisk helse">
  <rect width="96" height="96" rx="24" fill="#E8F3F0"/>
  <circle cx="48" cy="48" r="30" stroke="#2E6F5E" stroke-width="3" stroke-dasharray="4 4"/>
  <path d="M48 26C37.5 26 29 34.5 29 45C29 52.8 33.7 59.5 40.5 62.4V68C40.5 69.7 41.8 71 43.5 71H52.5C54.2 71 55.5 69.7 55.5 68V62.4C62.3 59.5 67 52.8 67 45C67 34.5 58.5 26 48 26Z" fill="#FFFFFF" stroke="#2E6F5E" stroke-width="3" stroke-linejoin="round"/>
  <path d="M39 46C41.5 42 44.5 42 48 46C51.5 50 54.5 50 57 46" stroke="#5B5F97" stroke-width="3" stroke-linecap="round"/>
  <circle cx="48" cy="36" r="2.5" fill="#2E6F5E"/>
</svg>
