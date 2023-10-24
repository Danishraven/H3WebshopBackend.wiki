## Planen
### Antal personer i gruppen?

Jeg valgte at arbejde alene da det er hvad jeg foretrækker hvis jeg sidder med en opgave som udløser en permanent karakter. Fordelen ved at arbejde alene er at jeg skal skrive en mindre opgave og at jeg kan arbejde i mit eget tempo. Ulempen er at der er færre til at skrive kode og at sparring med andre er meget svære når de ikke kender noget til ens opgave. Set i bakspejlet så føler jeg at jeg tog det rigtige valg ved at arbejde alene.

### Blazor eller Angular?

Jeg valgte at arbejde i blazor da backenden skulle skrives i C# og dermed så slap jeg for at skulle skifte syntax konstant alt efter om jeg arbejdede i front- eller back-end. Ud over det så syntes jeg at blazor er et meget mere brugervenligt miljø at arbejde i og så længe at man like kan finde ud af hvordan blazor kode virker med html kode så er det meget nemmere at få ens tanker fra hjernen og ud i koden. Der med er det ikke sagt at blazor er fejlfrit, men det vil jeg ikke komme ind på her

### Hvilken type hjemmeside?

Jeg valgte at lave en webshop da der er ret klare rammer for hvad sådan en skal indeholde som minimum, men der er stadig plads til ekstra ting hvis man ny skulle finde noget overskydende tid.

### Database Design

Jeg kom frem til at jeg havde brug for 4 databaser; en til at holde alle mine leverandører, en til at indeholde alle de ting man kan købe, en til at holde kunde informationer og en til at holde alle de køb som er blevet lavet

### Er der brug for et service lag?

Jeg valgte at bruge et service lag. Dels for at vise at jeg vidste hvad man skal bruge det til, og dels fordi jeg faktisk havde noget databehandling i form af at jeg gerne ville kunne sende en samlet ordre, bestående af flere varer, ind gennem mit API men min ordre tabel kan kun indeholde en vare pr. række.