# Čakalne vrste in zakasnitev: izogibanje zasičenju

Vir: Peterson in Davie, *Computer Networks: A Systems Approach*, razdelek 6.4 (CC BY 4.0). Zapisano po svoje in prirejeno. Številke preverite pri viru.

## Težava
TCP, ki temelji na izgubah, mora povzročiti izgube, da ugotovi razpoložljivo pasovno širino. Čakalna vrsta pri ozkem grlu se polni, dokler paket ni zavržen, vsak paket v vrsti pa podaljša zakasnitev. (Vir izraza *bufferbloat* ne uporablja, a opisuje isti pojav.) Izogibanje zasičenju skuša zaznati zasičenje prej, preden pride do izgub.

## Pomoč usmerjevalnikov (AQM)
- **DECbit:** usmerjevalnik nastavi bit, če je povprečna dolžina vrste vsaj 1. Sprejemnik bit prepiše v ACK. Če je označenih manj kot 50 % paketov zadnjega okna, se okno poveča za 1; sicer se pomnoži z 0,875.
- **RED (Random Early Detection):** zavrže naključne pakete že pred polno vrsto, TCP pa to zazna z iztekom ali podvojenimi ACK.
  - Zglajena dolžina: `AvgLen = (1 - w) * AvgLen + w * vzorec` (filtrira kratke sunke).
  - Pod `MinThreshold` sprejmi; med pragoma zavrzi z verjetnostjo P; nad `MaxThreshold` zavrzi.
  - `TempP = MaxP * (AvgLen - Min) / (Max - Min)`, `P = TempP / (1 - count * TempP)` (`count` = paketi od zadnje zavrnitve; razporedi zavrnitve enakomerno).
  - Praksa: `MaxThreshold` približno 2 * `MinThreshold`, nad njim še prostor za sunke.
  - Slabost: tokovi, ki ne upoštevajo signalov, lahko vzamejo več kot svoj delež.
- **ECN:** usmerjevalnik namesto zavrnitve *označi* paket (bit CE v IP glavi). Sprejemnik v TCP odgovori z ECE, pošiljatelj potrdi z CWR.

## Samo končni računalniki
- **Vegas:** `BaseRTT` je najmanjši opazovani RTT; `Expected = cwnd / BaseRTT`; `Actual` je izmerjena hitrost; `Diff = Expected - Actual`. Ob `Diff < alfa` poveča okno, ob `Diff > beta` zmanjša, vmes ga pusti. Cilj: med alfa in beta dodatnih paketov v vrstah (tipično alfa = 1, beta = 3).
- **BBR:** temelji na zakasnitvi. *Pacing* razmakne pakete po oceni pasovne širine; občasno sondira pasovno širino navzgor in RTT navzdol (da izmeri pravi najmanjši RTT). Odprte težave po viru: pravičnost do CUBIC (v poskusih do 100-krat manj pasovne širine) in do okoli 10 % ponovnih pošiljanj.
- **DCTCP (podatkovni centri):** stikalo nastavi CE, če je vrsta `K > (RTT * C) / 7` (C = hitrost povezave v paketih na sekundo). Pošiljatelj oceni delež označenih bajtov in okno zmanjša sorazmerno s tem deležem.

## Primerjava signalov
| Pristop | Signal | Kdaj se odzove |
|---|---|---|
| Navaden TCP / RED | izguba, iztek, podvojeni ACK | ob izgubi |
| ECN / DECbit / DCTCP | izrecne oznake | pred izgubo |
| Vegas / BBR | RTT in prepustnost | pred izgubo |

Signali na izgubah so preprosti, a zasičenje mora doseči izgube. Signali na zakasnitvi se odzovejo prej, a potrebujejo točen RTT nezasičenega omrežja (zato BBR sondira).
