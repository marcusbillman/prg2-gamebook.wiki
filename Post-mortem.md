# Post mortem

### Inledning

Projektets mål är att skapa två besläktade program med grafiska gränssnitt. Gamebook Player låter användaren spela textbaserade soloäventyr, och Gamebook Editor används för att redigera sådana. Soloäventyret består av sidor med en brödtext samt en eller flera länkar som låter användaren ta beslut som avgör vilka andra sidor äventyret fortsätter till. Båda programmen kommunicerar med en MySQL-databas som lagrar all data för soloäventyret. Projektet skapas med objektorienterad struktur och Model-View-Controller-arkitektur (MVC).

Soloäventyrets "gameplay" samt databasens innehåll och struktur är tagen från en [tidigare uppgift i Webbserverprogrammering 1](https://github.com/marcusbillman/wsp1-gamebook).

### Bakgrund

Projektet började med att skriva en grundläggande projektbeskrivning i repositoryts [readme](https://github.com/marcusbillman/prg2-gamebook/blob/main/README.md). Därefter skapade jag ett [klassdiagram](https://raw.githubusercontent.com/marcusbillman/prg2-gamebook/main/class-diagram.png) innehållande de grundläggande klasserna såsom `Controller`, `Model`, `View` och `DatabaseIO` för editorn. Programmets struktur kom dock att ändras en hel del senare under projektet, dels eftersom jag tänkte om kring min modell och databashantering, och dels för att jag lade till Gamebook Player och därmed gjorde de två programmen distinkta i strukturen.

Själva implementeringen i kod började med editorn och med klasserna längst ner i trädstrukturen, exempelvis `Link` och `Page`, och jag arbetade mig sedan uppåt till klasserna som använder dessa. Jag förde kontinuerligt en [loggbok](https://github.com/marcusbillman/prg2-gamebook/wiki/Loggbok) över mina framsteg och planer som ändrades under projektets gång.

De två programmen har varsin controller och view, men har en gemensam `DatabaseModel`. Kommunikationen med databasen sker med hjälp av den officiella _MySQL Connector_.

### Positiva erfarenheter

När jag väl hade bestämt modellen för min data och hur den skulle sparas lokalt så gick det förvånansvärt mjukt att implementera CRUD-operationerna för databasen. Även om det tog en hel del tid och jag stötte på en hel del buggar så kände jag inte att jag körde fast, troligen eftersom att jag hade en uttänkt plan och struktur för vilka metoder som behövdes för att hämta sidor, länkar och tillhörande data samt hur SQL-frågorna skulle se ut.

Jag kände under projektet att jag börjar bli bättre på att bryta ut kod i metoder för att abstrahera och återanvända den, och som ett resultat har jag märkt att min kod är lättare att hitta i än förut. Det kändes bra under projektet att kunna implementera funktioner som jag ville ha. Till exempel ville jag lägga till en "Refresh"-funktion och det gick lätt att abstrahera den relaterade logiken så att den kan anropas av användaren med ett klick på en knapp.

### Negativa erfarenheter

Det som jag har upplevt mest negativt med projektet är den repetitiva processen att skriva och hålla alla Javadoc-kommentarer uppdaterade. Jag behövde kopiera och klistra in beskrivningar av parametrar eftersom de användes flera gånger i samma klass, och jag behövde komma ihåg att uppdatera kommentarerna när jag ändrade i metodernas parametrar. Eftersom Javadoc är standardiserat inom Java-utveckling så kommer man inte ifrån det och därför är  mer träning det bästa sättet att undvika framtida problem. Det skulle dock även kunna hjälpa att hitta ett system för hur exempelvis beskrivningar av parametrar ska skrivas för att alla kommentarer ska vara konsekventa.

Jag hade vissa problem att bestämma en lämplig modell för projektet. I det förra projektet [Entry Manager](https://github.com/marcusbillman/prg2-entry-manager) använde jag en modell där hela databasens innehåll sparas i ett lokalt objekt. I början av det nuvarande projektet gjorde jag samma sak, men jag insåg att det inte var en bra metod dels eftersom onödigt mycket data hämtas på en gång när endast en sidas innehåll kan visas åt gången, och dels eftersom man då behöver hämta om hela databasinnehållet varje gång exempelvis en ny länk skapas i databasen. Det tog mig några vändor av fundering och strukturering innan jag bestämde mig för det slutgiltiga tillvägagångssättet att spara en cache av alla sidors namn för att rendera sidlistan och sedan endast hämta en sidas innehåll åt gången när den behövs. Jag ska komma ihåg detta cache-tankesätt till framtida projekt som involverar databaser.

Slutligen så stötte jag även på de sedvanliga frustrationsmomenten i att få kontroll över Swing. Det var krävande att få till generering av länkknappar i Gamebook Player, eftersom det finns en uppsjö av layout-typer (såsom `BorderLayout`, `BoxLayout` och `GridBagLayout`) där vissa gav knapparna konstiga dimensioner och positioner medan andra inte ens lät mig skapa knappar under körning. Jag stötte även på märkliga vibrationer och visuella artefakter när man ändrar bredden på fönstret för Gamebook Editor. Det problemet löste sig dock när jag placerade mina två halvor av UI:n i en `JSplitPane`, troligen eftersom den är konstruerad för att fördela fönstrets bredd mellan de två halvorna, till skillnad från min tidigare mindre optimala lösning som innebar mycket höga värden på _Preferred Size_.

### Sammanfattning

Projektet var lärorikt och för det mesta roligt. Jag fick träna mer på MVC-arkitektur och databashantering, samt planering av ett sådant program. Slutprodukten lever upp till förväntningarna jag hade i början.

Om jag skulle utveckla vidare programmet så skulle jag främst vilja finslipa mer på UI:n. Brödtexten i Gamebook Player är ganska liten och placeringen på knapparna blev inte perfekt. Jag hade också velat förbättra felhanteringen, exempelvis den exception som uppkommer om programmet inte får kontakt med databasen, och visa kontrollerade felmeddelanden. Kanske hade det varit bra med offline-redigering som synkar när databasen ansluts igen. Om jag skulle lägga till en större funktion så skulle det vara föremål som kan hittas och som sedan krävs för att använda vissa länkar på vissa sidor. Det skulle dock kräva större förändringar i UI:n och databasen, och skulle sväva iväg från den enkla stilen som mitt system just nu har och som jag gillar.

Viss kod upprepas mellan de två programmen, exempelvis koden för att stänga fönstret i `EditorController` och `PlayerController`. Detta gör det svårare att göra framtida ändringar eftersom det då måste ändras på flera ställen. Det kan förbättras genom att skapa en superklass `Controller` med gemensam kod och utöka från den. I framtiden vill jag alltså bli ännu bättre på att abstrahera kod och skriva tydliga metoder.