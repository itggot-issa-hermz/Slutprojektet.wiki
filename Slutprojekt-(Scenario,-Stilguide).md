# Slutprojekt

## Persona o Scenario

### Persona

![](https://github.com/itggot-issa-hermz/Slutprojektet/blob/master/32.jpg)

Här har vi Josef! Han är en frisör vid 30 års åldern och som bor inne i stan. Han bor själv i en lägenhet och har jobbat inne i stan i en frisörsalong i ungefär 10 år. Han har sparat pengar för att själv kunna öppna en egen frisörsalong. Lokalen har han hittat. Den ligger nära där han bor i stan. Han har köpt möbler och andra grejer till frisörsalongen också. Det enda som fattas nu är frisör grejerna. Så som saxar, rakapparater, kammar och hårfön. Han har valt att köpa en rakapparat från en sida som han har valt där det finns bra priser. För att minska stressen så vill han helst ha en enkel sidan där han snabbt kan beställa en rakapparat utan problem. Eftersom det mycket han har att göra nu när han ska öppna den nya frisörsalongen.

### Scenario

Målet som han vill uppnå är att beställa in en ny rakapparat till sin frisörsalong. I sidan ser han kategorier med olika produkter som han kan välja. Han trycker på kategorin rakapparater, vilket är där han hittar vad han vill ha på sidan. Han lägger till produkten i sin kundvagn genom att trycka på en knapp som ligger under bilden. Efter att han har bestämt sig för vilken produkt han ska ha, så går han in i sin kundvagn och väljer att beställa varan. Efteråt kommer han tillbaka till start sidan och kan antigen fortsätta sin beställning eller stänga ner hemsidan.

## Stilguide

### Layout

Sidans Layout ska vara en enkel och smidig layout. Den ska ha sina kategorier åt vänster som en toolbar t.ex och produkterna åt höger med bild och pris. Längst upp ska det finnas rubrik med en fin bakgrund med som jag har photoshopat in en rakapparat vid sidan om. Allt detta ska vara i en enda stor container som är formad som en rektangel. Jag hade tänkt att allt utanför containern ska vara vit och inget mer. Alla rutorna i layouten ska ha borders som är gråa och 1px bred.
Ungefär något sånt: ![](https://github.com/itggot-issa-hermz/Slutprojektet/blob/master/layout.png)
Desktop (> 1024 px)

För mobilen ska layouten då nästan vara: ![](https://github.com/itggot-issa-hermz/Slutprojektet/blob/master/mobil.png)
iPhone 5/SE - Portrait 320x568 pixlar

För Ipaden ska layouten se ut såhär: ![](https://github.com/itggot-issa-hermz/Slutprojektet/blob/master/ipad.png)
iPad - Landscape - 2048x1536 pixlar

### Produkt visningar

Åt höger i containern ska det då vara bilder på produkterna som säljs och pris under bilderna med en knapp där du kan lägga till produkten i kundvagnen. När du har lagt in en produkt eller fler produkter i kundvagnen ska du få en notis varje gång du trycker på knappen där du lägger till produkten. Bilderna ska vara formade som kvadrater och en rektangel under bilderna där priset och knappen för att lägga till produkten står. På mobilen då så ska produkterna åt höger vara i column, där varje produkt visas. På mobilen ska allt självklart vara mindre men med samma layout. Längst ner åt höger om produkt "diven" ska det finnas en knapp som för dig till kundvagnen. Det ska vara en vanlig knapp med text i där det står "Kundvagn".

### Kategorier 

Vid den vänstra sidan ska man då ha kategorier och kundvagn. Det ska vara länkar som man kan trycka på. Annars ska varsin produkt såsom saxar och rakapparater ha en egen sida där alla produkter från sidan som säljs ska visas. Kategori div:ens bakgrund ska ha en svag mörk grå färg runt om. Kategorierna ska även vara i en css med flex under titeln kategori. Den utvalda sidan som t.ex "Rakapparater" ska vara i bold, så man förstår att det är rakapparatens sidan man kollar på. Samma med saxar och de andra kategorierna.

### Bakgrunder

Som sagt allt utanför container ska vara vitt. De grejerna som ska ha bakgrunder är då produktbilderna som visas, bakgrunden ska vara vit. Vid toppen bakom rubriken ska det också finnas en bakgrund, den ska ha en frisör tema och en "barber pole" åt höger om den. Bakom titeln "Kategori" då den ska ha en mörk grå färg runt om.

### Knappar Borders 

Man ska ha en knapp på sidan som ska leda dig till kundvagnen och det allt. Det ska stå kundvagn med en bold weight i texten. Man ska även ha knappar under produkt bilderna där det står att man kan lägga till den i kundvagnen med samma typ av text fast knapparna ska vara mindre än "kundvagn" knappen. Knapparna ska vara bold för att få en bra kontrast på dom och göra dom synliga. Borders har jag valt att använda mycket utav på denna sidan för att det ska se organiserat och fint ut. Koden för borders ska va solid grey 1px.

### Färger Bilder

Färger är det inte så mycket utav i min sida, förutom bakom titeln kategori där har jag en grå bakgrund och alla borders jag använt mig utav är också gråa. Bilderna på produkterna har en width på 170px och en höjd på 140px, för att alla bilderna ska få plats så bra som möjligt.

### Stilguide (mobil, Ipad)

Allt ska nästan vara likadan förutom att kategorin ska vara under toppen med "flex-wrap" och att produkterna visas en och en på mobil layouten. Samma gäller Ipadens sida som jag kodat.