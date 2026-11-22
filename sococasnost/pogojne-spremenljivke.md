# Pogojne spremenljivke: čakanje na spremembo stanja

Razlaga idej po poglavju o pogojnih spremenljivkah iz knjige *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau; prosto za branje, ni pod odprto licenco). Lasten povzetek, ne nadomešča izvirnika: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf

## Zakaj ključavnica ni dovolj
Ključavnica daje medsebojno izključitev, ne pa čakanja, da nekaj postane res (npr. da otrok konča). Brez nje imamo dve slabi izbiri: vrtenje (troši procesor) ali spanje brez dogovora (zbujanje se lahko izgubi).

## Gradniki
- `wait(cv, ključavnica)`: klicatelj drži ključavnico; **nedeljivo** jo sprosti in zaspi; ob prebuditvi jo spet zaklene.
- `signal(cv)`: zbudi eno čakajočo nit. Če nihče ne čaka, signal ne naredi nič (se ne shrani).
- `broadcast(cv)`: zbudi vse čakajoče.
Nedeljivo »sprosti in zaspi« preprečuje izgubljeno zbujanje.

## Primer: nit čaka otroka (join)
Potrebujemo **tri** stvari: ključavnico, pogojno spremenljivko in **spremenljivko stanja** (npr. `done`).
- Brez spremenljivke stanja: če otrok signalizira, preden starš čaka, je signal izgubljen in starš spi večno.
- Brez ključavnice: starš preveri zastavico, ga prekine preklop, otrok signalizira, preden starš zaspi; spet izgubljeno zbujanje.

## Proizvajalec in porabnik (omejen medpomnilnik)
Proizvajalec daje elemente v medpomnilnik, porabnik jih jemlje (spletni strežnik z vrsto nalog, cevi v lupini). Pravila: proizvajalec spi samo, ko je medpomnilnik poln, porabnik samo, ko je prazen, dostop vedno pod ključavnico. Več mest (krožno polje z indeksi `fill` in `use` ter števcem) omogoča, da delata vsak zase in z manj preklopi.

## `while`, ne `if`
Signal je namig, ne garancija: zbujena nit šele pride v vrsto pripravljenih, medtem pa lahko druga nit spremeni stanje (npr. drugi porabnik izprazni medpomnilnik). Zato po vsakem prebujanju **ponovno preveri pogoj v zanki `while`**. To rešuje tudi lažna prebujanja (brez signala). Skoraj vsi pravi sistemi imajo takšno (Mesa) semantiko; Hoarejeva (zbujena nit takoj teče) je težja za izvedbo.

## Ena ali dve pogojni spremenljivki
- Ena z `if`: z več porabniki napačno.
- Ena z `while`: še vedno napačno; porabnik lahko zbudi drugega porabnika namesto proizvajalca in vse niti zaspijo.
- **Dve** (`prazno` in `polno`) z `while`: pravilno. Proizvajalec čaka na `prazno`, signalizira `polno`; porabnik obratno. Vsaka vrsta niti zbudi samo drugo vrsto.

## Pokrivajoči pogoji
Včasih ne moremo vedeti, katero čakajočo nit zbuditi (npr. alokator pomnilnika: sprostitev 50 B ustreza niti, ki rabi 10 B, ne pa tisti, ki rabi 100 B). Rešitev: `broadcast`; vsaka nit preveri svoj pogoj in po potrebi spet zaspi. Cena: dodatna prebujanja. Pravilo: če program deluje šele, ko signal zamenjamo z broadcast, najprej išči napako.

## Kontrolni seznam
1. Pogojno spremenljivko vedno uporabi s ključavnico in spremenljivko stanja.
2. Ključavnico drži pri `wait` (in praviloma pri `signal`).
3. Pogoj vedno preverjaj v `while`.
4. Različne pogoje čakanja daj na različne pogojne spremenljivke.
5. `broadcast` uporabi za pokrivajoče pogoje.
6. Preverjanje pogoja, spanje in sprememba stanja naj bodo pod isto ključavnico.
