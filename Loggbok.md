# Loggbok

### 25 januari 2021

- Skapade repository med readme och några wiki-sidor.
- Skrev projektbeskrivning i readme.
- Tänkte lite på klasstruktur och påbörjade ett [klassdiagram](https://raw.githubusercontent.com/marcusbillman/prg2-gamebook/main/class-diagram.png).

**Nästa gång:** Gör klart klassdiagrammet och om det finns tid, börja skapa de grundläggande klasserna.

### 26 januari 2021

- Planerade programmets arkitektur och gjorde klart klassdiagrammet.

**Nästa gång:** Påbörja kodandet med att skapa filstrukturen och klasserna.

### 1 februari 2021

- Skapade klasserna `Link`, `Page` och `Model`.

**Nästa gång:** Skriv avsaknad Javadoc och påbörja editorns UI.

### 2 februari 2021

- Skrev Javadoc för `Link` och `Model`.
- Skapade klassen `EditorView`.
- Skapade och designade editorns UI.

**Nästa gång:** Implementera metoder i `EditorView` för att läsa från och skriva till UI:n.

### 8 februari 2021

- Insåg att jag tänkt fel med min modell. Modellen ska ju **inte** spara en kopia av hela databasens innehåll.
- Skapade klassen `DatabaseModel` som ska ersätta den nuvarande `Model` (och fungera på ett vettigt sätt).
- Implementerade några användbara metoder i `EditorView`. Klassen saknar dock fortfarande majoriteten av sin funktionalitet.
- Lade till MySQL connector-biblioteket, skapade `DatabaseLoginData` och motsvarande `DatabaseLoginDataExample`, samt implementerade anslutningen till databasen.
- Skapade `Controller` och `Main` eftersom de behövs för att testköra programmet hädanefter.

**Nästa gång:** Radera klassen `Model` samt hämta innehåll från databasen och visa i editorns UI.

- [Utanför lektion] Implementerade metoder i `DatabaseModel` för att hämta sidor från databasen
- [Utanför lektion] Implementerade cache för sidor och länkar i `DatabaseModel` som sparas varje gång data hämtas från databasen
- [Utanför lektion] Lade till några saknade knappar och finslipade UI:n för att göra den mindre whacky
- [Utanför lektion] Uppdatera UI:n när användaren klickar på en sida i "sidebaren"

**Nästa gång (på riktigt):** Fråga Magnus om jag tänker rätt kring min databas-modell med cache. Radera klassen `Model`. Börja implementera redigering av data i soloäventyret.

### 9 februari 2021

- [Utanför lektion] Ändrade hur programmet hämtar sidor så att länkarna inte hämtas när listan av sidor hämtas.
- [Utanför lektion] Implementerade metoden `getPage` för att hämta en enskild sida inklusive dess länkar från databasen. Länkar hämtas nu från databasen varje gång användaren klickar på en sida i "sidebaren"
- [Utanför lektion] Implementerade redigering av sidors brödtext samt länkars text och destinations-sida.
- [Utanför lektion] Skrev avsaknad Javadoc

**Nästa gång:** Fråga Magnus om jag tänker rätt kring min databas-modell med cache. Radera klassen `Model`. Börja implementera skapande av sidor och länkar.

### 10 februari 2021

- [Utanför lektion] Gjorde det möjligt att stänga programmet (det kan vara en bra feature).
- [Utanför lektion] Implementerade skapande av sidor och länkar.
- [Utanför lektion] Snackade lite med Magnus och raderade klassen `Model` (till slut)

**Nästa gång:** Implementera radering av sidor och länkar.

### 11 februari 2021

- [Utanför lektion] Fixade en exception när man klickar i en tom del av en tabell.
- [Utanför lektion] Implementerade radering av sidor och länkar.
- [Utanför lektion] Refaktoriserade koden för att ladda om listan med sidor, samt koden för att välja en sida.
- [Utanför lektion] Bytte `MouseEvent` mot `ListSelectionEvent` för att upptäcka interaktion med "sidebaren" på ett snyggare sätt.
- [Utanför lektion] Implementerade en kryssruta för att välja huruvida sidan är ett slut på soloäventyret.

**Nästa gång:** Ta bort "Save"-knappen och uppdatera istället sidans text när användaren slutar skriva. Inaktivera UI-element när de inte får användas.

### 12 februari 2021
- [Utanför lektion] UI-element aktiveras och inaktiveras nu efter behov. Till exempel är knappen för att radera länkar endast aktiverad när en länk är markerad.
- [Utanför lektion] Rätt länk markeras nu automatiskt när en länk skapas eller raderas.
- [Utanför lektion] Gjorde det omöjligt att flytta tabellkolumner genom att klicka och dra med musen.
- [Utanför lektion] Insåg att det blir jobbigt att implementera automatisk sparning när användaren slutar skriva, så jag skippar det.

**Nästa gång:** Börja skapa Gamebook Player

### 15 februari 2021

- "Save"-knappen för en sidas brödtext aktiveras och inaktiveras nu efter behov.
- Implementerade validering på länkars mål-sid-id så att en länk inte får peka till en icke-existerande sida.
- Skapade klasserna `PlayerController`, `PlayerView` och `PlayerMain` med lite boilerplate-kod.

**Nästa gång:** Designa UI för Gamebook Player

### 16 februari 2021

- Skapade grundläggande UI för Gamebook Player.
- Implementerade generering av länk-knappar med tillhörande `ActionListener` i Gamebook Player.
- Visade sidans brödtext i Gamebook Player

**Nästa gång:** Gör länkarna funktionella och fixa den skumma fönsterstorleken.

### 20 februari 2021

- [Utanför lektion] Gjorde länkarna funktionella, så att spelaren tas till rätt sida.
- [Utanför lektion] Fixade den skumma fönsterstorleken (genom att ändra värden på måfå, så det kan behövas fixas igen).
- [Utanför lektion] Lade till en "Refresh"-knapp i Gamebook Editor.
- [Utanför lektion] Implementerade säker stängning som stänger databasanslutningen i Gamebook Player.
- [Utanför lektion] Om en länk inte har någon text så visas nu "Next" i Gamebook Player.
- [Utanför lektion] Lade till knappar för att börja om eller avsluta när spelaren når en slutsida.
- [Utanför lektion] Fixade några varningar samt städade kod och Javadoc-kommentarer.

**Nästa gång:** Fixa UI-explosionen som sker när editorns fönster ändrar storlek. Finslipa på detaljer som uppkommer.

### 22 februari 2021

- Stängde av redigering för textrutan i Gamebook Player.
- Gjorde editorns två paneler skalbara med hjälp av en `JSplitPane`. Som en händelse fixade detta även UI-explosionen.
- [Utanför lektion] Lade till en databasdump i repositoryt.
- [Utanför lektion] Fixade några problem i Gamebook Editor:
    - Fixade en exception när den sista sidan raderas.
    - Den högra panelen rensas nu när "Refresh"-knappen klickas på.
    - Fixade missade klickningar på länktabellen genom att använda `mousePressed()` istället för `mouseClicked()` i dess `MouseListener`.
    - Den högra panelen uppdateras nu när en länk redigeras.
    - Stängde av möjligheten att markera flera tabellrader.

**Nästa gång:** Finslipa eventuellt på detaljer som uppkommer.

### 23 februari 2021

- Körde automatisk kodinspektion och -städning i IntelliJ.

### 1 mars 2021

- Lade till några avsaknade `@param` och genererade Javadoc.
- Skapade Wiki-sida för [post mortem](https://github.com/marcusbillman/prg2-gamebook/wiki/Post-mortem).
- Uppdaterade `README.md` med screenshots och länk till post mortem.
- [Utanför lektion] Uppdaterade [klassdiagrammet](https://raw.githubusercontent.com/marcusbillman/prg2-gamebook/main/class-diagram.png) och lade till det i repositoryt.