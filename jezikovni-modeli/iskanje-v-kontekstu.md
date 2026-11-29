# Jezikovni modeli, obogateni z iskanjem v kontekstu (In-Context RALM; Ram in sod., 2023)

Vir: O. Ram, Y. Levine, I. Dalmedigos, D. Muhlgay, A. Shashua, K. Leyton-Brown, Y. Shoham: *In-Context Retrieval-Augmented Language Models*, arXiv:2302.00083v3, 1. 8. 2023 (AI21 Labs). Koda: github.com/AI21Labs/in-context-ralm. Licenca članka: CC0 1.0 (javna last). Zapisano po svoje, v slovenščini. Datum branja: 29. 11. 2026. Številke preverite pri viru.

## Glavna zamisel

Prejšnji sistemi RALM (RETRO, kNN-LM, RAG) spreminjajo arhitekturo modela ali ga dodatno učijo. To otežuje uporabo in je nemogoče, kadar je model dostopen le prek API-ja. Avtorji pokažejo, da je preprosta pot presenetljivo učinkovita: modela ne spreminjaš in ne učiš, pridobljeni dokument samo **pripneš pred vhodno besedilo** (slika 2, en. 2). Sami se posvetijo izbiri dokumenta: kateri iskalnik, kako pogosto iskati, kako dolga naj bo poizvedba in kako prerazvrstiti kandidate. Z iskalnikom BM25 »s police« se perpleksnost izboljša toliko, kot bi model povečali 2- do 3-krat. Prerazvrščanje doda še okoli 2× »navidezne velikosti«. Na odprtem odgovarjanju na vprašanja (ODQA) zamrznjen LLaMA z dvema dokumentoma DPR močno izboljša točnost.

## Ključni podatki

**Okvir (§3):**
- **Brez sprememb modela:** uteži θ ostanejo nespremenjene. Dokument R_C(x) se zlepi pred predpono: p(x_i | [R_C(x_<i); x_<i]) (en. 2). Vedno uporabijo **en sam dokument** (opomba 2), čeprav bi jih bilo mogoče več.
- Če dokument in vhod presežeta okno, odrežejo žetone z **začetka vhoda x**, ne dokumenta (§3.1). Okno je 1024 žetonov za vse modele (§4.2), odlomki so po 100 besed (večinoma manj kot 150 žetonov), odrezani pri 256 žetonih (§4.3).
- **Korak iskanja s:** iskanje se ponovi vsakih s žetonov (en. 3). Vsako iskanje stane klic iskalnika in ponovni izračun predpone.
- **Dolžina poizvedbe ℓ:** poizvedba je zadnjih ℓ žetonov predpone, ne cela predpona (en. 4). Razlog: konec predpone je najpomembnejši za naslednje žetone, predolga poizvedba ga razvodeni. Prejšnje delo (RETRO) je imelo s = ℓ. Avtorji trdijo, da to škodi (§3.2). Dokaz je le na slikah 5–6.

**Postavitev (§4):** 5 korpusov za modeliranje jezika (WikiText-103, RealNews, ArXiv, Stack Exchange, FreeLaw iz Pile) in 2 za ODQA (NQ, TriviaQA). Modeli od 110 M do 66 G: GPT-2, GPT-Neo/GPT-J, OPT, LLaMA. GPT-2 ni videl Wikipedije pri učenju, ostali so jo. Korpus za WikiText in ODQA je Wikipedija iz decembra 2018 (različica DPR), iz nje so odstranili 120 člankov razvojnega in testnega dela WikiText-103. Pri ostalih korpusih iščejo v njihovem učnem delu. Iskalniki: BM25 (Pyserini) ter gosti zamrznjen BERT-base s povprečenjem, Contriever in Spider (oba naučena nenadzorovano), natančno iskanje FAISS.

**BM25 proti gostim iskalnikom (§5.1, slika 3, dodatek A):**
- Na razvojnem delu WikiText-103 (GPT-2, s = 4, za vsak iskalnik najboljši ℓ) je **BM25 jasno boljši od vseh treh gostih iskalnikov**. To se sklada z BEIR (Thakur in sod., 2021): BM25 je pogosto boljši od nevronskih iskalnikov, ki niso naučeni za ciljno nalogo (zero-shot). BM25 je tudi precej cenejši.
- **Za koliko je boljši: iz besedila ni mogoče preveriti.** Razlika je samo na sliki 3 (stolpci), številk v besedilu ni. Ne ocenjujem jih z osi.
- Primerjava velja **samo za modeliranje jezika** (perpleksnost, angleščina, Wikipedija) in za goste iskalnike, ki niso bili nadzorovano naučeni. Pri ODQA uporabijo samo DPR (nadzorovano naučen na NQ/TQA), BM25 tam ni primerjan.

**Pogostost iskanja s (§5.2, slika 5):** perpleksnost se izboljšuje, ko je iskanje pogostejše (s od 64 do 1). Za ravnotežje med ceno in kakovostjo uporabljajo s = 4. RETRO je imel s = 64, kar po avtorjih močno poslabša perpleksnost. Krivulja je le na sliki.

**Dolžina poizvedbe ℓ (§5.3, slika 6, dodatek A, slike 9–10):** pri BM25 je optimum **ℓ = 32 žetonov**, pri gostih iskalnikih **ℓ = 64** (preizkušeno 16–256). Razlaga avtorjev (domneva, ne dokaz): prekratka poizvedba nima dovolj konteksta, predolga razvodeni zadnje žetone. Priporočena nastavitev: BM25, ℓ = 32, s = 4.

**Učinek BM25 (tabela 1, test, perpleksnost; WikiText v besedah, ostalo v žetonih):**

| GPT-2 | brez | BM25 | + zero-shot prerazvrščanje | + napovedni prerazvrščevalnik |
|---|---|---|---|---|
| S (110/117 M) | 37,5 | 29,6 | 28,6 | 26,8 |
| M (345 M) | 26,3 | 21,5 | 20,8 | 19,7 |
| L (762 M) | 22,0 | 18,1 | 17,6 | 16,6 |
| XL (1,5 G) | 20,0 | 16,6 | 16,1 | 15,4 |

(WikiText-103. Napovedni prerazvrščevalnik je preizkušen samo na WikiText.)
- Primer iz §1: GPT-2 M + BM25 (21,5) je boljši od GPT-2 L brez iskanja (22,0). GPT-2 M + napovedni prerazvrščevalnik (19,7) je boljši od XL (20,0).
- Drugi korpusi, GPT-2 XL brez/BM25: RealNews 12,4/10,1, ArXiv 7,8/7,2, Stack Exchange 8,0/7,4, FreeLaw 8,0/6,4.
- LLaMA na WikiText (tabela 2): 7B 9,9→8,8, 13B 8,5→7,6, 33B 6,3→6,1.
- GPT-Neo/GPT-J (tabela 5, WikiText / RealNews): 1,3B 17,5→14,6 / 12,3→9,9, 2,7B 15,1→12,8 / 11,0→9,0, GPT-J 6B 11,6→10,0 / 9,2→7,7.
- OPT (slika 4, samo slika): OPT 6,7B z BM25 doseže OPT 66B brez iskanja.

**»Ekvivalent večjega modela« – moja preverba po tabelah:** trditev »2–3× večji model na vseh korpusih« (§5) drži za GPT-2 M→L in L→XL na večini korpusov. **Ne drži** pa za GPT-2 S proti M (npr. WikiText 29,6 proti 26,3, ArXiv 10,9 proti 9,3), za GPT-2 M proti L na ArXivu (8,6 proti 8,4), za LLaMA (7B+BM25 8,8 proti 13B 8,5; 13B+BM25 7,6 proti 33B 6,3) in za GPT-J (2,7B+BM25 12,8 proti 6B 11,6). Pri LLaMA je relativni dobitek z velikostjo vse manjši (33B le 6,3→6,1). Trditev iz §1, da je metoda »pri velikih modelih še učinkovitejša«, sloni na OPT (slika 4), tabela 2 (LLaMA) pa kaže obratno smer.

**Prerazvrščanje (§6; k = 16 kandidatov BM25):**
- Motivacija (slika 7, samo slika): orakelj, ki izbere najboljšega izmed top 16 BM25, da veliko boljšo perpleksnost kot top 1. Prostora za izboljšavo je veliko.
- **Zero-shot prerazvrščanje z LM (§6.1, en. 5–6):** pravega nadaljevanja ob testu ne poznamo. Zato vsak kandidat ocenijo po tem, kako verjetno LM napove **zadnjih s′ žetonov predpone**, če je dokument pred njo. Optimum je s′ = 16 (preizkušeno 4, 8, 16, 32). Dobitek je zmeren, a dosleden (tretja vrstica v tabeli 1, npr. S 29,6→28,6, XL 16,6→16,1). **Prerazvrščevalni LM je lahko manjši od generatorja** (tabela 3): GPT-2 S kot prerazvrščevalnik za XL da 16,2 proti 16,1, če XL prerazvršča sam. Pomembno za API-je brez log-verjetnosti. Model pa mora dati log-verjetnosti nekje.
- **Napovedni prerazvrščevalnik (§6.2, en. 7–9):** RoBERTa-base kot klasifikator (predpona, dokument) → ocena, normalizirana s softmax. Učni signal je, koliko dokument zviša verjetnost naslednjih s žetonov po LM (GPT-2 S). 300.000 primerov iz učnega dela WikiText-103, 10.000 korakov, lr 1e-5, paket 32. LM ostane zamrznjen. Rezultat: S 29,6→26,8, XL 16,6→15,4, kar je boljše od zero-shot. Potrebuje pa učne podatke iz ciljnega korpusa. Še vedno je daleč od oraklja.

**ODQA (§7, tabela 4, slika 8, dodatek C):**
- Bralnik je zamrznjen LLaMA brez učenja in brez primerov (zero-shot), iskalnik DPR. Poziv za odprto knjigo (dodatek C): najprej dokumenti (naslov + besedilo), nato »Na podlagi teh besedil odgovori na vprašanja:«, nato vprašanje in »A:«.
- **Število dokumentov (slika 8, razvojni nabor, 0–4 dokumenti):** dokumenti močno pomagajo, **večino dobitka dasta že dva dokumenta** (včasih eden). Zato v tabeli 4 uporabijo dva.
- Tabela 4 (test, EM, brez → z DPR top 2): LLaMA-7B NQ 10,3→28,0, TQA 47,5→56,0. LLaMA-13B NQ 12,0→31,0, TQA 54,8→60,1. LLaMA-33B NQ 13,7→32,3, TQA 58,3→62,7.

**Dejstvenost in navajanje virov:** v povzetku in uvodu je navajanje virov motivacija (»naraven mehanizem pripisovanja virov«). V članku ni nobene meritve dejstvenosti ali pripisovanja. V §8 se sklicujejo na Muhlgay in sod. (2023), da In-Context RALM izboljša dejstvenost. Tega dela nisem bral in ga ne morem preveriti.

## Omejitve

- Glavno merilo je **perpleksnost** pri nadaljevanju besedila, ne kakovost odgovorov v pogovoru. ODQA je majhen dodatni preizkus (en iskalnik, en poziv, zero-shot).
- Vedno samo en dokument (pri ODQA dva). Več dokumentov in njihov vrstni red nista raziskana (§8 to omenja kot prihodnje delo).
- Primerjava iskalnikov je le na enem korpusu (WikiText-103) in le z gostimi iskalniki brez nadzorovanega učenja. Le angleščina.
- Fiksni korak iskanja s. Avtorji sami predlagajo iskanje le, ko je potrebno (§8).
- Napovedni prerazvrščevalnik je naučen in preizkušen samo na WikiText-103.
- Okno 1024 žetonov in kratki odlomki. Za današnje dolge kontekste rezultati niso preverjeni.
- Ni nobene obravnave varnosti (npr. vrinjenih navodil v pridobljenih dokumentih).

**Neskladja v samem besedilu (navajam jih, ne razrešujem):**
- GPT-2 S je ponekod 110M (tabela 3, §4.2), drugod 117M (slike 3, 5–7, 9–10).
- Napis tabele 2 omenja RealNews, stolpec pa nima vrednosti, prikazan je le WikiText.
- »Ekvivalent 2–3× večjega modela na vseh korpusih« ne drži za vse vrstice (glej preverbo zgoraj).
