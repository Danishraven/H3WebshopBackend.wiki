# Test
## Test af kode
### Unit tests

Unit tests bliver brugt til at teste enkelte metoder. Man angiver hvilken data man putter ind i metoden og hvad man regner med at få retur og så tester man om det man får retur er det man forventede at få. Man gør dette da der ofte er metoder som sjældent bliver brugt fordi de f.eks håndtere en edge case, eller hvis de kun bliver aktiveret hvis der mangler en server. I disse tilfælde kan en unit test være nyttige da man kan tvinge metoden til at blive brugt og dermed teste om metoden faktisk gør som den skal. Man kan også teste flere sammen hvis nu man bruge en metode ved navn metode2 til at hente data lagret i en database af metode ved navn metode1. Så kan man starte med at køre metode1 med noget data og så bruge metode2 til at hente dataen ud igen og sammenligne med den data man satte ind med metode1

# Sikkerhed
## Password sikkerhed
### Hashing

Hashing går ud på at man tager et password og så bruger f.eks. System.Security.Cryptography.SHA256 til at kryptere passwordet. Ideen er at hashing algoritmer er praktisk talt umulige at regne baglæns da der gerne er brugt matematiske funktioner som er nemmer at regne en vej, men meget sværere at regne den anden vej. f.eks. er det nemt at sige at 117\*257 giver 30069, men det er meget svære at spørge: hvilke to primtal ganget sammen giver 10403 (101\*103). Med så små tal er det selvfølgeligt trivielt for en computer at finde de to primtal, men selv en computer får svært når vi bruger to tal med mere end cifre. Grunden til at dette eksempel er et klassisk eksempel er fordi der ikke er særligt mange genveje man kan tage når man tester ud over bare at starte fra en ende af. 

En anden vigtig egenskab af hashing er at hvert output skal være unikt, altså der er ikke to inputs som kan give det samme output. Hvis dette krav ikke er opfyldt så er hashing algoritmen **MEGET** svagere. [Google beviste f.eks. at SHA1 algoritmen havde denne fejl for et par år siden](https://shattered.io/)

### Salting

Salting går ud på at man i slutningen af den tekst man gerne vil kryptere tilføjer en samling af tilfældige karaktere for at undgå hvad der hedder et hash table angreb. 

Et hash table angreb går ud på at angriberen har fået adgang til en række hashed passwords, typisk som en del af et man in the middle angreb, og så laver en liste over alle de hashes. Fordi at hash outputs er unikke så vil man kunne se om to brugere har det samme password ved at se om deres hashed password er det samme, hvis dette er tilfældet vil man kun skulle knække et password for at have adgang til flere brugere ([og taget i betragtning at de 3 mest populære passwords er '123456', 'password' og '123456789' efterfulgt af hits som 'qwerty', '111111' og min yndlings: 'dragon' ](https://www.safetydetectives.com/blog/the-most-hacked-passwords-in-the-world/) så er det ikke usansyneligt at flere brugere har det samme passowrd)

Ved salting tilføjer man en række karaktere til slutningen af passwordet. Denne samling af karaktere skal være unikke til brugeren, skal have den samme længde på tværs af alle brugere og skal kun være tilgænglige til brugeren, men ellers så er der ikke nogen krav. Da vi ved at denne samling af karaktere er unikke så kan vi være sikre på at vi aldrig har to brugere som har det samme hashed password, også selvom at deres password er det samme.