# Temeljni članki o jezikovnih modelih: kratke razlage zamisli

Ti članki NISO pod odprto licenco (arXiv: neizključna licenca za razširjanje; GPT-2: brez navedene licence), zato so tu samo kratke lastne razlage glavne zamisli in povezava do izvirnika. Ne nadomeščajo izvirnika. Zapisano po svoje, v slovenščini. Datum branja: 29. 11. 2026. Številke preverite pri viru.

Članka z odprto licenco imata v tej mapi daljša zapiska: `iskanje-v-kontekstu.md` (Ram in sod., 2023) in `veriga-misli.md` (Wei in sod., 2022).

## Transformer: pozornost namesto rekurence (Vaswani in sod., 2017)

Vir: Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, Polosukhin (Google Brain, Google Research, Univ. of Toronto), 2017 (NIPS 2017), arXiv:1706.03762 (besedilo različice v7, 2. 8. 2023).
Povezava: https://arxiv.org/abs/1706.03762

Prevajalni model kodirnik-dekodirnik, ki v celoti opusti rekurenco (RNN/LSTM) in konvolucije in uporablja samo pozornost (self-attention) ter polno povezane plasti po posameznih položajih. Ker ni zaporednega računanja po položajih, se učenje dobro paralelizira, vsak položaj pa je s katerimkoli drugim povezan v konstantnem številu korakov. Vrstni red besed model dobi z dodanim položajnim kodiranjem (sinus/kosinus). Avtorji pokažejo boljšo kakovost prevoda pri bistveno manjši ceni učenja in prenos na drugo nalogo (skladenjska razčlemba).

## BERT: dvosmeren kodirnik (Devlin in sod., 2018)

Vir: Devlin, Chang, Lee, Toutanova (Google AI Language), 2018 (besedilo različice v2, 24. 5. 2019), arXiv:1810.04805.
Povezava: https://arxiv.org/abs/1810.04805

BERT je globok **dvosmeren kodirnik Transformer** (samo kodirnik, brez dekodirnika), predhodno naučen na neoznačenem besedilu z dvema nalogama: maskirani jezikovni model (MLM, naloga tipa »Cloze«) in napovedovanje naslednjega stavka (NSP). Ker MLM napoveduje samo zakrite žetone, lahko vsaka plast hkrati vidi levi in desni kontekst, česar levo-desni jezikovni model (OpenAI GPT) ne more. Za vsako nalogo nato doda eno izhodno plast in **douči vse parametre** (fine-tuning). Rezultat: najboljši rezultati na 11 nalogah NLP.

## GPT-2: naloga, opisana kar v besedilu (Radford in sod., 2019)

Vir: Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, Ilya Sutskever (OpenAI), 2019.
Povezava: https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf

- Klasičen nadzorovan sistem se nauči eno nalogo: p(izhod | vhod). Splošen sistem mora poznati tudi *katero* nalogo dela, torej p(izhod | vhod, naloga).
- Novost članka: nalogo ni treba vgraditi v arhitekturo ali učni algoritem – lahko jo opišemo **kar v besedilu**, kot zaporedje simbolov (npr. »prevedi v francoščino, angleško besedilo, francosko besedilo«). Zamisel izhaja iz McCann in sod. (2018, decaNLP/MQAN).
- Hipoteza: dovolj velik jezikovni model, učen samo na napovedovanje naslednjega žetona na zelo raznolikem spletnem besedilu, se mimogrede nauči nalog, ki so v besedilu naravno prikazane (npr. stavki »v francoščini se to reče …«). To avtorji imenujejo *nenadzorovano večopravilno učenje*.
- Preverjajo izključno **zero-shot**: brez kakršnega koli prilagajanja parametrov ali arhitekture za ciljno nalogo; naloga se modelu sporoči le s tem, kako je oblikovan vhod (kontekst).
- Ključna ugotovitev: zmogljivost pri zero-shot prenosu raste približno log-linearno z velikostjo modela. Tudi največji model WebText še vedno podprilagaja (underfit).

## Zakoni skaliranja jezikovnih modelov (Kaplan in sod., 2020)

Vir: J. Kaplan, S. McCandlish, T. Henighan, T. B. Brown, B. Chess, R. Child, S. Gray, A. Radford, J. Wu, D. Amodei: *Scaling Laws for Neural Language Models*, arXiv:2001.08361v1, 23. 1. 2020 (OpenAI).
Povezava: https://arxiv.org/abs/2001.08361

Izguba (navzkrižna entropija v natih na žeton, merjena na testnem delu WebText2) pri dekoderskih transformerjih pada gladko, po potenčnem zakonu, z vsakim od treh dejavnikov obsega: številom parametrov brez vložitev N, velikostjo podatkov D in računom za učenje C. To velja, dokler druga dva dejavnika ne postaneta ozko grlo. Oblika mreže (globina proti širini, število glav, razmerje d_ff) pri istem N skoraj ne vpliva (pod nekaj odstotki). Večji modeli so bolj učinkoviti glede vzorcev. Iz tega avtorji sklepajo: pri danem računu je najbolje učiti zelo velik model na razmeroma malo podatkov in ga ustaviti precej pred konvergenco. Skoraj ves dodatni račun naj gre v velikost modela.

## Računsko optimalno učenje velikih modelov (Hoffmann in sod., 2022)

Vir: J. Hoffmann, S. Borgeaud, A. Mensch, … , O. Vinyals, L. Sifre: *Training Compute-Optimal Large Language Models*, arXiv:2203.15556v1, 29. 3. 2022 (DeepMind).
Povezava: https://arxiv.org/abs/2203.15556

Vprašanje članka: kako pri fiksnem številu FLOP razdeliti račun med velikost modela N in število učnih žetonov D? Avtorji so naučili več kot 400 modelov, od približno 70 M do več kot 16 G parametrov. Ugotovijo, da je treba N in D povečevati v enakem razmerju: če podvojiš model, podvoji tudi žetone. Takratni veliki modeli (GPT-3, Gopher, MT-NLG), večinoma učeni na okoli 300 G žetonih, so zato premalo naučeni oziroma preveliki za svoj račun. Napoved preverijo z modelom Chinchilla. Ta ima 70 G parametrov in 1,4 T žetonov, porabi isti račun kot Gopher (280 G) in ga premaga na veliki večini nalog. Ker je 4× manjši, je cenejši tudi za fino nastavljanje in sklepanje.

## Sledenje navodilom s človeškimi povratnimi informacijami (Ouyang in sod., 2022)

Vir: L. Ouyang, J. Wu, X. Jiang, D. Almeida, C. L. Wainwright, P. Mishkin, … , J. Leike, R. Lowe: *Training language models to follow instructions with human feedback*, arXiv:2203.02155v1, 4. 3. 2022 (OpenAI).
Povezava: https://arxiv.org/abs/2203.02155

Večji model sam po sebi ne sledi bolje uporabnikovemu namenu. Napovedovanje naslednjega žetona na spletnem besedilu ni isti cilj kot »koristno in varno izpolni navodilo«, zato avtorji pravijo, da je ta cilj *neporavnan*. Model naj bo **koristen, pošten in neškodljiv** (helpful, honest, harmless, po Askell in sod. 2021). Postopek ima tri korake: (1) model se douči na vzorčnih odgovorih, ki jih napišejo ljudje; (2) ljudje razvrstijo več odgovorov na isti poziv in iz tega se nauči model, ki odgovor oceni z enim številom; (3) jezikovni model se nato optimizira proti tej oceni, z omejitvijo, da se ne oddalji preveč od izhodiščnega modela.

## Generiranje, obogateno z iskanjem (Lewis in sod., 2020)

Vir: P. Lewis, E. Perez, A. Piktus, F. Petroni, V. Karpukhin, N. Goyal, H. Küttler, M. Lewis, W. Yih, T. Rocktäschel, S. Riedel, D. Kiela: *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks*, arXiv:2005.11401v4, 12. 4. 2021 (Facebook AI Research, UCL, NYU; NeurIPS 2020).
Povezava: https://arxiv.org/abs/2005.11401

Jezikovni model ima znanje »v parametrih«. Tega znanja ne moreš enostavno popraviti ali razširiti, model ne pokaže, od kod ve, in si včasih izmišljuje. Avtorji predlagajo splošen recept, s katerim generatorju seq2seq (BART) dodajo še neparametrični spomin: gost vektorski indeks Wikipedije, do katerega dostopa nevronski iskalnik (DPR). Za vhod x iskalnik vrne top-K odlomkov z. Generator na vsakem pogojuje izhod y, dokument pa obravnavajo kot skrito spremenljivko, po kateri seštejejo (marginalizirajo). Iskalnik (le kodirnik poizvedb) in generator fino nastavljajo skupaj, od konca do konca, brez oznak, kateri dokument je pravi. Isti model doseže najboljši rezultat na odprtem odgovarjanju na vprašanja, piše bolj specifično in bolj dejstveno kot sam BART, znanje pa je mogoče posodobiti z zamenjavo indeksa, brez ponovnega učenja.

## Pisanje programov z jezikovnimi modeli (Austin in sod., 2021)

Vir: J. Austin, A. Odena, M. Nye, M. Bosma, H. Michalewski, D. Dohan, E. Jiang, C. Cai, M. Terry, Q. Le, C. Sutton: *Program Synthesis with Large Language Models*, arXiv:2108.07732v1, 16. 8. 2021 (Google Research).
Povezava: https://arxiv.org/abs/2108.07732

Avtorji preverijo, kako dobro splošni jezikovni modeli (samo dekoder, od 244 M do 137 G parametrov, učeni pretežno na spletnem besedilu, ne na repozitorijih kode) napišejo kratke funkcije v Pythonu iz opisa v naravnem jeziku. Za to sestavijo dva nova nabora: MBPP (osnovne naloge za začetnike, vsaka s tremi preizkusi `assert`) in MathQA-Python (besedilne matematične naloge, prepisane v Python). Pravilnost merijo **z izvajanjem kode proti preizkusom**, ne s podobnostjo besedila.

Glavne ugotovitve:
1. Uspešnost raste približno log-linearno z velikostjo modela in pri 137 G še ne kaže nasičenja.
2. Dober rezultat je odvisen od **vzorčenja več kandidatov in strojnega preverjanja s preizkusi**. Pri mnogih rešenih nalogah je pravilen le 1 ali 2 od 80 vzorcev.
3. Že kratka povratna informacija človeka v naravnem jeziku približno prepolovi delež napak.
4. Modeli **ne znajo zanesljivo napovedati, kaj program izpiše** za dani vhod, niti po finem nastavljanju.
