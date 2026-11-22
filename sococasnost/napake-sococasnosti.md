# Napake sočasnosti: vzorci in obramba

Razlaga idej po poglavju o napakah sočasnosti iz knjige *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau; prosto za branje, ni pod odprto licenco). Lasten povzetek; številke in primere preverite pri viru: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf

## Kaj kažejo prave napake
Študija Lu in sodelavcev je pregledala napake v štirih velikih odprtokodnih programih (MySQL, Apache, Mozilla, OpenOffice): skupaj 105 napak, od tega 74 brez smrtnega objema in 31 smrtnih objemov. Večina napak ni smrtni objem. Okoli 97 % napak brez smrtnega objema je ena od dveh vrst:

1. **Kršitev atomarnosti**: skupina dostopov do pomnilnika, ki bi morala teči nedeljivo, je prekinjena. Primer: nit preveri kazalec in ga nato uporabi, druga ga vmes nastavi na NULL. Rešitev: vse dostope do podatkov zaščiti z isto ključavnico, tudi v vseh drugih poteh kode.
2. **Kršitev vrstnega reda**: dve niti potrebujeta določen vrstni red, ki ga nič ne zagotavlja. Primer: nit bere spremenljivko, ki je ustvarjalec še ni inicializiral. Rešitev: izrecen vrstni red, navadno pogojna spremenljivka (ali semafor) in spremenljivka stanja.

Pri pregledu kode in orodjih vedno iščite ta dva vzorca.

## Smrtni objem (deadlock)
Krog niti, kjer vsaka drži vir, ki ga naslednja potrebuje (nit 1 drži L1 in čaka L2, nit 2 drži L2 in čaka L1). Ni zagotovljen, odvisen je od časa. Nastane zaradi krožnih odvisnosti med komponentami in zaradi enkapsulacije (klic, ki zaklene dva objekta v poljubnem vrstnem redu, se zaklene, če dve niti zamenjata argumenta).

### Štirje potrebni pogoji (Coffman)
1. medsebojna izključitev, 2. drži-in-čakaj, 3. brez odvzema, 4. krožno čakanje. Če prekinete katerega koli, objema ni.

### Obramba
- **Preprečevanje**
  - *Krožno čakanje* (najbolj praktično): določi popoln vrstni red ključavnic in vedno zaklepaj po njem; če popolnega ni, delen vrstni red. Nasvet: dve ključavnici kot argumenta uredi po pomnilniškem naslovu, da vrstni red ni odvisen od klicatelja. Slabost: je le konvencija in zahteva poznavanje celotne kode.
  - *Drži-in-čakaj*: zaklepaj vse hkrati pod eno globalno ključavnico. Slabost: treba je poznati vse ključavnice vnaprej, manj sočasnosti.
  - *Brez odvzema*: `trylock`; če druge ni, sprosti prvo, počakaj, ponovi. Nevarnost: **livelock** (vsi ponavljajo brez napredka); pomaga naključni zamik.
  - *Medsebojna izključitev*: strukture brez ključavnic (compare-and-swap v zanki). Težko pravilno narediti.
- **Izogibanje**: razporejevalnik, ki ve, katere ključavnice bo katera nit vzela (bančnikov algoritem). Zmanjša sočasnost; primerno za vgrajene sisteme s fiksno množico nalog.
- **Zaznavanje in obnova**: pusti objeme, odkrij cikel v grafu virov, obnovi (npr. razveljavi transakcijo). Primerno, če so objemi redki (podatkovne baze).

## Praktična pravila
- Določi in dokumentiraj vrstni red zaklepanja ter ga upoštevaj povsod.
- Ključavnice so zadnja možnost; modeli brez izrecnega zaklepanja (npr. MapReduce) se jim izognejo.
- Redke, poceni napake ni vedno smiselno odpravljati do konca; kritične sisteme obravnavaj skrbneje.
