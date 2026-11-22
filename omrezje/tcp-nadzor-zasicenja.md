# TCP: nadzor zasičenja

Vir: Peterson in Davie, *Computer Networks: A Systems Approach*, razdelek 6.3 (CC BY 4.0). Zapisano po svoje in prirejeno. Številke preverite pri viru.

## Osnovna ideja
Vsaka povezava ima *okno zasičenja* (cwnd). Pošiljatelj sme imeti v letu nepotrjenih največ min(cwnd, okno sprejemnika) bajtov. Cilj je, da pošiljatelj sam ugotovi, koliko omrežje prenese, in se prilagaja.

## AIMD: aditivno povečanje, multiplikativno zmanjšanje
- **Povečanje:** za približno en MSS na RTT. Po vsakem ACK: `cwnd += MSS * (MSS / cwnd)`, kar razporedi enako rast čez vse ACK-je.
- **Zmanjšanje:** ob izteku časa se cwnd prepolovi, nikoli pod en MSS. Primer: 16, 8, 4, 2, 1 paket ob ponavljajočih se izgubah.
- **Zakaj:** iztek časa pomeni zasičenje (naključne napake prenosa redko povzročijo izgubo). Prehitro povečanje bi izgubo še poslabšalo, ker ponovna pošiljanja dodajo obremenitev. AIMD je pogoj za stabilen nadzor; aditivno povečanje z aditivnim zmanjšanjem ni dobro.

## Slow start
Kljub imenu je rast eksponentna: začne z enim paketom, vsak ACK doda enega, zato se okno podvoji vsak RTT (1, 2, 4, 8, …). »Počasen« je v primerjavi s tem, da bi pošiljatelj takoj poslal celo okno.
- Teče ob začetku povezave in po izteku časa.
- Po izgubi se *prag* nastavi na polovico okna; do praga velja slow start, nato aditivno povečanje.
- Tveganje: če okno z 16 skoči na 32 paketov, omrežje pa prenese 16, se lahko izgubi do polovica okna. Večji je produkt zakasnitve in pasovne širine, več se izgubi ob začetku.

## Fast retransmit in fast recovery
Težava: iztek časa pusti povezavo dolgo nedejavno.
- **Fast retransmit:** sprejemnik ob paketu izven vrstnega reda ponovi zadnji ACK (podvojeni ACK). Po **treh** podvojenih ACK pošiljatelj takoj ponovno pošlje manjkajoči paket. Čaka tri, da se ne odzove na pakete, ki so le zakasnjeni. Ne pomaga pri majhnih oknih (premalo podvojenih ACK) in pri več izgubah v enem oknu.
- **Fast recovery:** namesto padca na 1 in slow starta okno le prepolovi in nadaljuje z aditivnim povečanjem. ACK-ji v letu še naprej poganjajo nova pošiljanja. Slow start ostane za začetek povezave in za iztek časa.

## CUBIC (privzeto v Linuxu)
Namenjen omrežjem z velikim produktom zakasnitve in pasovne širine, kjer navaden TCP potrebuje veliko RTT-jev, da zapolni cev.
- Okno se posodablja po **času** od zadnjega zasičenja, ne po vsakem ACK (pošteneje do kratkih RTT).
- `CWND(t) = C * (t - K)^3 + W_max`, kjer je `W_max` okno tik pred zadnjim zasičenjem, `K = kubični_koren(W_max * (1 - beta) / C)`.
- Zmanjšanje: `beta = 0,7` (standardni TCP 0,5), torej manj ostro.
- Oblika: najprej hitra rast, pri `W_max` skoraj ravna (previdnost), nato pospešitev navzgor (iskanje več pasovne širine).
