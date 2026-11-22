# Ključavnice: kako zaščititi kritični odsek

Razlaga idej po poglavju o ključavnicah iz knjige *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau; prosto za branje, ni pod odprto licenco). To je naš lasten povzetek in ne nadomešča izvirnika; številke in podrobnosti preverite pri viru: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf

## Problem
Kritični odsek (npr. `stanje = stanje + 1`) mora teči nedeljivo, a ga lahko prekine drugo jedro ali preklop niti. Ključavnica ima dve stanji (prosta, zasedena): `lock()` počaka, če je zasedena, `unlock()` jo sprosti. Več ključavnic za različne podatke (drobnozrnato) dovoli več sočasnosti kot ena velika (grobozrnato).

## Merila za presojo ključavnice
1. **Medsebojna izključitev**: ali res prepreči vstop več nitim?
2. **Pravičnost**: ali pride vsaka čakajoča nit prej ali slej na vrsto, ali lahko strada?
3. **Hitrost**: strošek brez tekmovanja, s tekmovanjem na enem jedru in na več jedrih.

## Kaj ne deluje ali ni primerno
- **Izklop prekinitev**: deluje samo na enem procesorju, vsak program bi lahko zasedel stroj, lahko se izgubijo prekinitve. Smiselno le znotraj jedra OS.
- **Navadna zastavica** (preberi, nato nastavi): preverjanje in nastavitev nista nedeljiva, zato lahko dve niti vstopita hkrati. Napačno.
- **Algoritma Dekker in Peterson**: delujeta samo z branjem in pisanjem, a ju sodobni pomnilniški modeli pokvarijo; zgodovinska zanimivost.

## Strojni gradniki (atomarne ukaze)
- **Test-and-set**: nedeljivo vrne staro vrednost in zapiše novo. Vrtilna ključavnica (spin lock) je pravilna, a **ni pravična** (nit lahko večno vrti) in na enem jedru potrati cel časovni kvant, če je lastnik prekinjen.
- **Compare-and-swap**: zapiše novo vrednost samo, če je trenutna enaka pričakovani. Enako zmogljiv za ključavnice in osnova za strukture brez ključavnic.
- **Load-linked / store-conditional** (MIPS, ARM, PowerPC, Alpha): shranjevanje spodleti, če je kdo vmes pisal na ta naslov; ponovi se.
- **Fetch-and-add, vstopnica (ticket lock)**: vsaka nit vzame številko, ključavnica streže po vrsti. Zagotavlja napredek vsem nitim (pravična), čakajoči pa še vedno vrtijo.

## Preveč vrtenja in kaj naredi OS
- Vrtenje je poceni le, če je čakanje kratko in je več jeder. Pri N tekmujočih nitih lahko izgubimo do N-1 časovnih kvantov.
- **Odstop (yield)**: čakajoča nit odda procesor. Dobro pri dveh nitih; pri mnogih vsak v krogu še vedno povzroči preklop konteksta, stradanje je možno.
- **Spanje z vrsto (park/unpark)**: čakajoči se vpišejo v vrsto in spijo; `unlock` zbudi enega (po vrsti, torej pravično). Potrebna je kratka notranja ključavnica za zastavico in vrsto. Pazi na tekmo med odločitvijo za spanje in dejanskim spanjem (Solaris to reši z `setpark`).
- **Inverzija prioritet**: nit z visoko prioriteto lahko večno vrti na ključavnici, ki jo drži prekinjena nit z nizko prioriteto. Rešitve: ne uporabljaj vrtilnih ključavnic, dedovanje prioritet, enake prioritete.
- **Linux futex**: eno celo število hrani stanje ključavnice (najvišji bit) in število čakajočih; hitra pot je en atomaren ukaz za zaklep in en za odklep brez tekmovanja. Jedro vzdržuje vrsto čakajočih (`futex_wait` spi le, če se vrednost ujema).
- **Dvofazna ključavnica**: najprej kratko vrtenje (lastnik bo morda hitro končal), nato spanje. Najboljša kombinacija je odvisna od strojne opreme in obremenitve.

## Povzetek
Prave ključavnice združujejo strojne atomarne ukaze in pomoč OS (park/unpark, futex). Vrtenje je primerno za kratka čakanja na več jedrih, spanje za dolga čakanja in za eno jedro.
