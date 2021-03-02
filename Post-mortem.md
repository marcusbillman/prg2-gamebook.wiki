# Post mortem

### Inledning

> Här beskriver du kortfattat arbetets syfte/mål, arbetssätt, genomförande. Vad är det för något du ska utveckla? Berätta om din inspiration och idéer.

Projektets mål är att skapa två besläktade program med grafiska gränssnitt. Gamebook Player låter användaren spela textbaserade soloäventyr, och Gamebook Editor används för att redigera sådana. Soloäventyret består av sidor med en brödtext samt en eller flera länkar som låter användaren ta beslut som avgör vilka andra sidor äventyret fortsätter till. Båda programmen kommunicerar med en MySQL-databas som lagrar all data för soloäventyret. Projektet skapas med objektorienterad struktur och Model-View-Controller-arkitektur (MVC).

### Bakgrund

> Här beskriver du den teknik du har använt och motiverar detta. Berätta om ditt planeringsarbete. Redovisa din planering och dess delar. Tester och feedback-arbete.

Projektet började med att skriva en grundläggande projektbeskrivning i repositoryts [readme](https://github.com/marcusbillman/prg2-gamebook/blob/main/README.md). Därefter påbörjade jag ett [klassdiagram](https://raw.githubusercontent.com/marcusbillman/prg2-gamebook/main/class-diagram.png) med några grundläggande klasser såsom `Controller`, `Model`, `View` och `DatabaseIO`. Programmets struktur kom dock att ändras en hel del under projektets gång.

Själva implementeringen i kod började med klasserna längst ner i trädstrukturen, exempelvis `Link` och `Page`, och jag arbetade mig sedan uppåt till klasserna som använder dessa. Jag förde kontinuerligt en [loggbok](https://github.com/marcusbillman/prg2-gamebook/wiki/Loggbok).

De två programmen har varsin controller och view, men har en gemensam `DatabaseModel`. Kommunikationen med databasen sker med hjälp av den officiella `MySQL Connector`.

### Positiva erfarenheter

> Här beskriver du vad som har gått bra i ditt projekt och analyserar varför.

### Negativa erfarenheter

> Här beskriver du det som du anser har gått mindre bra med ditt projekt och analyserar hur du kan undvika detta i framtida projekt.

Det som jag har upplevt mest negativt med projektet är den repetitiva processen att hålla alla Javadoc-kommentarer uppdaterade när jag ändrade i metodernas parametrar.

### Sammanfattning

> Här redovisar du dina slutsatser, erfarenheter och lärdomar. Reflektera över din produkt och dess/dina utvecklingsmöjligheter. Vad kan vidareutvecklas och finns det utrymme att bygga vidare på projektet?