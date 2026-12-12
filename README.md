# Snabbläsaren

Läs en hel rad i taget – träna läshastighet med bibehållen förståelse, åk 4–9.

![Snabbläsaren](public/kort.png)

**Spela:** https://snabblasaren.skolappar.org · **På Skolappar:** [skolappar.org/app/snabblasaren](https://www.skolappar.org/app/snabblasaren) · öppen källkod (MIT)

## Om appen

Snabbläsaren tränar läshastighet med bibehållen förståelse. En text visas en rad i taget, centrerad, med en gul fixeringspunkt ovanför raden. Eleven håller blicken på punkten och läser hela raden på samma gång i stället för ord för ord, och trycker Nästa rad. När texten är slut kommer en förståelsefråga med tre alternativ – sedan läggs ett ord till per rad och samma text läses igen. Rader växer från två ord upp till åtta, och då byts texten ut. En session är fem minuter och visas som en krympande tidslinje utan siffror.

Resultatrutan visar ord per rad, ord per minut, antal rätta svar och stjärnor, och har en En runda till-knapp. Med Auto-läget går raderna vidare av sig själva i den takt eleven väljer; annars bestämmer eleven själv tempot. Fel svar kostar ingenting: rätt svar markeras och eleven får en ny chans.

Innehållet är 20 riktiga faktatexter för skolan – tio för åk 4–6 och tio för åk 7–9 – inom biologi, fysik, geografi, historia, matematik, NO, samhälle och svenska. Varje text anger sin källa (SMHI, NASA, Historiska museet, 1177 Vårdguiden, Folkhälsomyndigheten, Sveriges geologiska undersökning, WWF, Jordbruksverket med flera), och varje text har en förståelsefråga. Texten är skriven för appen; faktan bygger på den angivna källan. Inget påhittat innehåll och inga personuppgifter om barn.

Appen tränar det eleven förväntas kunna i svenska åk 4–6: ”Gemensam och enskild läsning. Strategier för att förstå och tolka ord, begrepp och texter från olika medier. Att urskilja texters budskap, både det direkt uttalade och sådant som är indirekt uttryckt.” (Skolverket, Lgr22.) Förståelsefrågan efter varje runda är det som gör att det handlar om läsning och inte bara om hastighet.

Gratis, ingen inloggning, inga annonser, inga länkar ut. Fungerar på iPad, mobil och dator.

## Läroplanen

Snabbläsaren följer Lgr22 och tränar det här centrala innehållet:

- **Svenska, åk 4–6 – Läsa och skriva:** Gemensam och enskild läsning. Strategier för att förstå och tolka ord, begrepp och texter från olika medier. Att urskilja texters budskap, både det direkt uttalade och sådant som är indirekt uttryckt. (SV.4-6.1.1)
- **Svenska, åk 4–6 – Läsa och skriva:** Sammanfattning av texter. (SV.4-6.1.2)

## Om Skolappar

Snabbläsaren är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Snabbläsaren körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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
