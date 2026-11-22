# Dogodkovna sočasnost: zanka dogodkov namesto niti

Razlaga idej po poglavju o dogodkovni sočasnosti iz knjige *Operating Systems: Three Easy Pieces* (Arpaci-Dusseau; prosto za branje, ni pod odprto licenco). Lasten povzetek: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-events.pdf

## Ideja
Program čaka na dogodek, ugotovi njegovo vrsto in opravi kratko delo (lahko zažene V/I ali v vrsto postavi prihodnje dogodke). Uporabljajo ga grafični vmesniki in nekateri strežniki (npr. Node.js). Rešuje dve težavi niti: pravilno upravljanje ključavnic in skupnega stanja je težko, razporejanje pa določa OS, kar ne ustreza vedno obremenitvi.

## Zanka dogodkov
Zanka ponavlja: vzemi čakajoče dogodke in jih obdelaj enega za drugim. Med obdelavo ne teče nič drugega, zato je **izbira naslednjega dogodka že razporejanje**; programer ga ima v rokah.

## Zaznavanje dogodkov: `select()` in `poll()`
Vprašata OS, kateri opisniki so pripravljeni, ne da bi opravila V/I. `select()` sprejme tri množice (branje, pisanje, napake); pripravljen za branje pomeni prispel paket, za pisanje pa prostor za odgovor. Časovni limit NULL čaka večno, nič vrne takoj. Tipično: počisti množico, dodaj opisnike, pokliči `select()`, obdelaj pripravljene.

## Blokirajoči in neblokirajoči klici
Blokirajoči klic opravi vse delo, preden se vrne; neblokirajoči delo začne in se takoj vrne. V dogodkovni kodi **sme biti samo neblokirajoče**: en blokirajoč klic ustavi celotno zanko (in strežnik).

## Zakaj ključavnic ni (pri enem procesorju)
Teče en sam obdelovalec naenkrat v eni niti, nihče ga ne more prekiniti sredi dela; tekmovalnih stanj osnovni model ne pozna.

## Težava blokirajočih sistemskih klicev in rešitev
`open()` in `read()` lahko čakata na disk. Strežnik z nitmi to preživi (druge niti tečejo), zanka dogodkov pa zastane. Rešitev: **asinhroni V/I**: zahtevek oddaš in dobiš nadzor nazaj, kasneje preveriš, ali je končan (npr. blok `aiocb` z opisnikom, odmikom, medpomnilnikom in številom bajtov; `aio_read()` odda, `aio_error()` pove stanje). Zanka čez vse zahtevke je potratna; alternativa je obvestilo s signalom UNIX. Kjer asinhronega V/I ni: **hibrid** (dogodki za omrežje + nabor niti za disk).

## Upravljanje stanja in nadaljevanja (continuations)
Pri asinhronem V/I mora obdelovalec pred vrnitvijo shraniti stanje, ki ga bo naslednji obdelovalec potreboval. V nitih je to na skladu; v dogodkovni kodi moramo ročno (»ročno upravljanje sklada«). Primer: po branju datoteke zapišemo podatke v vtičnico; shranimo opisnik vtičnice, npr. v razpršeno tabelo s ključem opisnik datoteke; to zapisu pravimo **nadaljevanje (continuation)**. Ko je branje končano, obdelovalec najde nadaljevanje in opravi pisanje.

## Signali (stranska opomba)
Asinhroni obvestili procesu; proces požene registriran obdelovalec in nadaljuje. Pošlje jih uporabnik ali jedro (npr. segfault); neobdelani sprožijo privzeto dejanje. Uporabni tudi za upravna dejanja (počisti predpomnilnik, ponovno preberi konfiguracijo).

## Preostale težave
- **Več jeder**: za izkoriščanje več procesorjev moramo teči več obdelovalcev vzporedno, kar vrne skupno stanje in ključavnice.
- **Strani v pomnilniku**: napaka strani znotraj obdelovalca implicitno blokira nit; težko se je izogniti, močno škodi zmogljivosti.
- **Spremenljivi vmesniki**: ko funkcija iz neblokirajoče postane blokirajoča, je treba preoblikovati vse obdelovalce, ki jo kličejo.
- **Mešani vmesniki**: disk prek AIO, omrežje prek `select()`; ni enotnega mehanizma.

## Povzetek
Dogodkovni strežniki dajo aplikaciji nadzor nad razporejanjem za ceno bolj zapletene kode in težav s straničenjem in drugim vedenjem sistema. Ne niti ne dogodki niso jasno zmagali: oba pristopa ostajata veljavna.
