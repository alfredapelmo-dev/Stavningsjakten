# Stavningsjakten

Ett rättstavningsspel för barn i mellanstadiet (10–13 år). 600 svenska och engelska ord (100 per nivå), poäng, nivåer, märken och export av resultat. Flera barn kan spela på samma enhet med var sin spelare. Spelet är `index.html` och orden ligger i `words.js`; det fungerar utan installation och utan internet.

## Spela

Öppna `index.html` i en webbläsare (Edge eller Chrome rekommenderas för uppläsning).

## Flera spelare

Vid start väljer man vem som spelar, eller skapar en ny spelare med namn och färg. Knappen med namnet uppe till höger byter spelare. Varje spelare har egna poäng, märken, inställningar, egna ordlistor och resultat.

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

Lägg till ordlistor under en ny språkkod i `words.js` och samma kod i `LANGS` i början av skriptet i `index.html`. Typiska stavningsfällor för felstavade alternativ läggs i `PAIRS`.

## Som app på hemskärmen

Spelet finns på https://alfredapelmo-dev.github.io/Stavningsjakten/ och kan installeras som app med ugglan som ikon:

- **iPhone/iPad (Safari):** Dela → Lägg till på hemskärmen
- **Android (Chrome):** ⋮ → Installera app / Lägg till på startskärmen

Det öppnas då i helskärm och fungerar även utan internet. Höj `VERSION` i `sw.js` när filerna ändras så att appen hämtar den nya versionen.
