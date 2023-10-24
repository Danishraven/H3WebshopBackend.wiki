# Repository Lag
## Models
### Design Valg

Jeg valgte at lave 4 models da jeg kom frem til at jeg havde brug for 4 tabeller i min database. Hvis man ville skære det helt ind til benet kunne jeg godt være sluppet afsted med 2 tabeller da jeg aldrig rigtig for brugt min leverandør tabel til noget og kundetabellen kunne lige så godt have været noget som blev tastet ind når man færdiggjorde sin ordre. 

### DTOer

Jeg endte med at lave en DTO kaldet OrderDTO, hvor den eneste forskel mellem Order og OrderDTO er at OrderDTO indeholder et array af items. Jeg valgte array da det er hvad JSON bruger til collections af objects.

### IAddress

Jeg valgte at lave et addresseinterface for at prøve at lege lidt med at bruge det samme interface på tværs af flere objekter. Dette sikrede mig også at jeg brugte den samme formatering af adresse på tværs af min opgave. Jeg har sidenhend opdaget at jeg glemte at implementere den på min OrderDTO, men det virker til at jeg slap godt fra det.

## Interfaces
Der er blevet skrevet et interface for hver tabel i databasen. Det er ikke et krav, men det kan være en meget god ide så man har noget at starte ud fra. De indeholder alle sammen det basale CRUD og så har jeg valgt at tilføje et par ekstra ting til ICustomerRepository for at vise at jeg kan mere end bare CRUD

### IOrderRepositryTargeted

Jeg har valgt at splitte Create fra IOrderRepository da det gav problemer med Create order fra IOrderService som tager i mod et array af items i stedet for et enkelt item

## Repositories

Der er ikke så meget at skrive her som ikke allerede er beskrevet under Interfaces, men hvad jeg kan fortæller er at jeg har brugt dependency injections for at mindske mængden af arbejde som serveren skal lave. Alle metoderne er lavet async for at sørge for at jeg kan få et respons med tilbage. Grunden til at Create, Update og Delete returner en int er fordi SaveChangesAsync returner hvor mange linjer der er blevet ændret. Det kan man f.eks. bruge til at verificere at ændring(erne) er blevet lavet.

# Service Lag

## Interfaces

Alle interfaces arver fra deres modparter i repository laget, bortset fra IOrderService som arver fra IOrderRepository og ikke IOrderRepositoryTargeted. Dette blev gjort fordi visual studio gav en fejl når jeg forsøgte at override som jeg ikke havde tid til at fikse inden eksamen.

## Services

De fleste metoder giver laver intet ud over at forbinde API laget med repository laget. Men i order servicen sker der noget, for der modtager CreateOrder en orderDTO som indeholder et array af items. I Order servicen bliver dette så lavet om til et antal Order objekter som hvert kun indeholder et enkelt Item. Dise objekter bliver så sendt videre til repository laget hvor de så bliver lagret i databasen.

# API Lag