# Stavningsjakten

Ett rättstavningsspel för barn i mellanstadiet (10–13 år). Svenska och engelska ord, poäng, nivåer, märken och export av resultat. Allt ligger i en enda fil, `index.html`, och fungerar utan installation och utan internet.

## Spela

Öppna `index.html` i en webbläsare (Edge eller Chrome rekommenderas för uppläsning).

## Spellägen

- **Hör & skriv** – ordet läses upp, skriv det.
- **Blixtminne** – ordet syns i 3 sekunder, skriv det ur minnet.
- **Luckord** – fyll i bokstäverna som fattas.
- **Bokstavsmix** – bygg ordet av blandade bokstäver.
- **Hitta rätt** – välj det rätt stavade ordet bland vanliga felstavningar.

Fel svar ger ett andra försök. Blir det fel igen visas skillnaden och ordet skrivs av en gång. Missade ord hamnar i listan **Öva igen**.

## Egna ord (veckans glosor)

Under **Ordlistor**: ett ord per rad, gärna med en mening efter ett lodstreck. Flera godkända stavningar skiljs med snedstreck.

```
stjärna | Jag ser en ___ på himlen.
colour/color | What ___ is your bike?
```

## Resultat och export

Under **Mina resultat** kan alla svar laddas ner som CSV (Excel), som en kort textrapport eller som en säkerhetskopia (JSON) som kan läsas in igen. Resultaten sparas i webbläsaren (localStorage) på den enhet man spelar på.

## Lägga till ett språk

Lägg till språket i `LANGS` och ordlistor i `WORDS` i början av skriptet i `index.html`. Typiska stavningsfällor för felstavade alternativ läggs i `PAIRS`.

## Som app på hemskärmen

Spelet finns på https://alfredapelmo-dev.github.io/Stavningsjakten/ och kan installeras som app med ugglan som ikon:

- **iPhone/iPad (Safari):** Dela → Lägg till på hemskärmen
- **Android (Chrome):** ⋮ → Installera app / Lägg till på startskärmen

Det öppnas då i helskärm och fungerar även utan internet. Höj `VERSION` i `sw.js` när filerna ändras så att appen hämtar den nya versionen.
