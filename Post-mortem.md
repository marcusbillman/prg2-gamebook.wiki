# Post mortem

### Inledning

> Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande. Vad är det för något du ska utveckla? Berätta om din inspiration och idéer.

Projektets mål är att skapa två besläktade program med grafiska gränssnitt. Gamebook Player låter användaren spela textbaserade soloäventyr, och Gamebook Editor används för att redigera sådana. Soloäventyret består av sidor med en brödtext samt en eller flera länkar som låter användaren ta beslut som avgör vilka andra sidor äventyret fortsätter till. Båda programmen kommunicerar med en MySQL-databas som lagrar all data för soloäventyret. Projektet skapas med objektorienterad struktur och Model-View-Controller-arkitektur (MVC).

### Bakgrund

> Här beskriver du den teknik du har använt och motiverar detta. Berätta om ditt planeringsarbete. Redovisa din planering och dess delar. Tester och feedback-arbete.

Projektet började med att skriva en grundläggande projektbeskrivning i repositoryts [readme](https://github.com/marcusbillman/prg2-gamebook/blob/main/README.md). Därefter påbörjade jag ett [klassdiagram](https://raw.githubusercontent.com/marcusbillman/prg2-gamebook/main/class-diagram.png) med några grundläggande klasser såsom `Controller`, `Model`, `View` och `DatabaseIO`. Programmets struktur kom dock att ändras en hel del under projektets gång.

Själva implementeringen i kod började med klasserna längst ner i trädstrukturen, exempelvis `Link` och `Page`, och jag arbetade mig sedan uppåt till klasserna som använder dessa. Jag förde kontinuerligt en [loggbok](https://github.com/marcusbillman/prg2-gamebook/wiki/Loggbok) över mina framsteg och planer som ändrades under projektets gång.

De två programmen har varsin controller och view, men har en gemensam `DatabaseModel`. Kommunikationen med databasen sker med hjälp av den officiella _MySQL Connector_.

### Positiva erfarenheter

> Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.

### Negativa erfarenheter

> Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.

Det som jag har upplevt mest negativt med projektet är den repetitiva processen att skriva och hålla alla Javadoc-kommentarer uppdaterade. Jag behövde kopiera och klistra in beskrivningar av parametrar eftersom de användes flera gånger i samma klass, och jag behövde komma ihåg att uppdatera kommentarerna när jag ändrade i metodernas parametrar. Eftersom Javadoc är standardiserat inom Java-utveckling så kommer man inte ifrån det och därför är  mer träning det bästa sättet att undvika framtida problem. Det skulle dock även kunna hjälpa att hitta ett system för hur exempelvis beskrivningar av parametrar ska skrivas för att alla kommentarer ska vara konsekventa.

Jag hade lite problem med att bestämma en lämplig modell för projektet. I det förra projektet [Entry Manager](https://github.com/marcusbillman/prg2-entry-manager) använde jag en modell där hela databasens innehåll sparas i ett lokalt objekt. I början av det nuvarande projektet gjorde jag samma sak, men jag insåg att det inte var en bra metod dels eftersom onödigt mycket data hämtas på en gång när endast en sidas innehåll kan visas åt gången, och dels eftersom man då behöver hämta om hela databasinnehållet varje gång exempelvis en ny länk skapas i databasen. Det tog mig några vändor av fundering och strukturering innan jag bestämde mig för det slutgiltiga tillvägagångssättet att spara en cache av alla sidors namn för att rendera sidlistan och sedan endast hämta en sidas innehåll åt gången när den behövs. Jag ska komma ihåg detta cache-tankesätt till framtida projekt som involverar databaser.

Slutligen så stötte jag även på de sedvanliga frustrationsmomenten i att få kontroll över Swing.

### Sammanfattning

> Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter. Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet?

Viss kod upprepas mellan de två programmen, exempelvis koden för att stänga fönstret i `EditorController` och `PlayerController`. Detta gör det svårare att göra framtida ändringar eftersom det då måste ändras på flera ställen. Det kan förbättras genom att skapa en superklass `Controller` med gemensam kod och utöka från den.