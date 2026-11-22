# RTP in RTCP: promet v realnem času

Vir: Peterson in Davie, *Computer Networks: A Systems Approach*, razdelek 5.4 (CC BY 4.0). Zapisano po svoje in prirejeno.

## Zakaj ne TCP?
Aplikacije v realnem času (govor, videokonference) potrebujejo, da podatki pridejo pravočasno. TCP ponovno pošilja izgubljene podatke, ki bi prišli prepozno, in njegovo obnašanje ob zasičenju ni primerno za take tokove. Zato RTP navadno teče po UDP.

## Kaj RTP ponuja
RTP ne zagotavlja dostave. Prinaša le podatke, ki jih potrebuje aplikacija:
- kodek (kako brati vsebino),
- čas (časovni žig),
- vrstni red (zaporedna številka),
- meje okvirjev (marker),
- vir (SSRC).

Izgubo sprejemnik opazi, odziv (npr. ponovi zadnjo dobro sliko) pa je stvar aplikacije. Temu načelu pravimo *Application Level Framing*: aplikacija najbolje ve, kaj pomeni izguba posameznega paketa. Zato naj vsak video okvir potuje v svojem datagramu, tako da ena izguba poškoduje en okvir.

## Glava RTP (12 bajtov)
| Polje | Velikost | Pomen |
|---|---|---|
| Verzija | 2 bita | trenutno 2 |
| Padding | 1 bit | dopolnilo na koncu |
| Extension | 1 bit | razširitev glave (redko) |
| Število CSRC | 4 biti | koliko prispevajočih virov |
| Marker | 1 bit | npr. konec video okvirja ali začetek govora |
| Tip bremena | 7 bitov | kodek |
| Zaporedna številka | | +1 na paket; zaznava izgube in preurejanja |
| Časovni žig | 32 bitov | trenutek vzorčenja prvega vzorca |
| SSRC | 32 bitov | naključen identifikator vira |

**Časovni žig** šteje »tikaje« v enoti, ki jo določi format bremena; pomembne so le razlike. Primer: vzorčenje na 125 µs, paketi na 10 ms: žig naraste za 10 ms / 125 µs = 80 na paket. Tudi če pri tišini pošljemo manj vzorcev, žig še vedno raste, zato časovna os ostane pravilna.

RTP uporablja sodo UDP vrata, RTCP pa prva naslednja liha.

## Jitter in predvajalni medpomnilnik
*Jitter* je nihanje razmika med prihodi paketov. Sprejemnik pakete shrani v predvajalni medpomnilnik in jih predvaja ob pravem času po časovnih žigih. Predvajalno točko je najbolje premakniti v tišini med govornimi izbruhi: majhna sprememba pavze je neopazna, sprememba besed pa slišna.

## RTCP: nadzor in usklajevanje
RTCP teče ob RTP in ima tri naloge:
1. povratne informacije o kakovosti (za odziv na zasičenje in iskanje napak),
2. povezovanje tokov istega pošiljatelja (CNAME),
3. prenos imena pošiljatelja za prikaz.

Pošiljateljevo poročilo (**Sender Report**) vsebuje med drugim par: *stenski čas* in *ustrezen RTP časovni žig*. Ta par je ključ za **usklajevanje zvoka in slike**: zvok in slika imata lahko vsak svojo uro, ki se s časom razhajata, par pa omogoči, da sprejemnik oba toka preslika na skupno časovno os.

Poročilo sprejemnika po virih vsebuje: delež izgubljenih paketov, skupno izgubo, najvišjo prejeto zaporedno številko (razširjeno na 32 bitov), ocenjen jitter in podatke za oceno časa obhoda (RTT).

**CNAME** (npr. `uporabnik@gostitelj`) poveže več SSRC istega pošiljatelja, na primer zvok in sliko. Ni v vsakem paketu, ker je dolg.

**Omejitev prometa:** RTCP je omejen na približno 5 % prometa RTP; intervali poročil se daljšajo z večanjem skupine. Vsak paket nižje plasti vsebuje vsaj dva paketa RTCP (poročilo in opis vira).

## Ključne številke
RTP verzija 2; glava 12 B; SSRC in časovni žig po 32 bitov; RTCP okoli 5 % prometa; RTP sode vrata, RTCP prva liha.
