# Vattenresan

Följ en droppe vatten ett helt varv genom vattnets kretslopp: avdunstning, kondensering, nederbörd, infiltration och avrinning.

![Vattenresan](public/kort.png)

**Spela:** https://vattenresan.skolappar.org · **På Skolappar:** [skolappar.org/app/vattenresan](https://www.skolappar.org/app/vattenresan) · öppen källkod (MIT)

## Om appen

Vattenresan följer en liten droppe vatten från sjön, upp i luften, genom molnet, ner i marken och tillbaka till sjön – ett helt varv genom vattnets kretslopp. Bilden visar sjön, skogsbacken och staden samtidigt, och droppen står alltid på rätt plats när frågan ställs.

Läroplanskoppling, kemi åk 4–6, centralt innehåll: ”Vattnets egenskaper och kretslopp.” (Skolverket, Lgr22).

Tre nivåer med sex steg vardera, i svenska med uppläsning av varje fråga och förklaring:
• Sommarsjön – avdunstning, kondensering, nederbörd, infiltration och grundvatten. Frågorna handlar om vad vattnet gör härnäst, och svaret är en faktarad som skrivs ut och läses upp, till exempel att ångan kondenserar kring små stoftkorn eller att grundvattnet kan ta månader på sig att röra sig tillbaka till sjön.
• Staden – samma kretslopp mot hårdgjorda ytor: asfalt släpper inte igenom vattnet (avrinning), dagvattenbrunnen leder regnvattnet tillbaka till älven, gräsplanen låter vattnet infiltrera och en varm asfalt gör att vattnet avdunstar snabbare än från en sjö.
• Vintern – iskristaller blir snö i stället för regn, snötäcket sparas till våren och när marken är frusen (tjäle) rinner smältvattnet ovanpå i stället för ner med vårfloden som följd. Sista frågan handlar om drivkraften: solens energi.

Rätt svar ger en förklaring som skrivs ut och läses upp. Fel svar kostar inget: efter ett fel kommer en varsam uppmaning, och efter två fel pulserar rätt platta medan droppen får åka vidare utan förlust. Stjärnor räknas ut för steg som lades rätt på första försöket, och varje nivå avslutas med antalet stjärnor, en knapp till nästa nivå och en knapp för att spela igen.

Ingen inloggning, inga cookies, inga utgående länkar och inga annonsnätverk. Appen fungerar utan ljud – frågan och förklaringen finns alltid som text på skärmen – och den har ett synligt ljudreglage. Uppgifterna är testade i 1024×768, 768×1024, 390×844 och 1440×900 med noll vare sig lodrät eller vandringsrullning.

## Läroplanen

Vattenresan följer Lgr22 och tränar det här centrala innehållet:

- **Kemi, åk 4–6 – Kemin i naturen, i samhället och i människokroppen:** Vattnets egenskaper och kretslopp. (KE.4-6.1.3)

## Om Skolappar

Vattenresan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Vattenresan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
