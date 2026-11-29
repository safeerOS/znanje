# Veriga misli (chain-of-thought) sproži sklepanje v velikih jezikovnih modelih (Wei in sod., 2022)

Vir: J. Wei, X. Wang, D. Schuurmans, M. Bosma, B. Ichter, F. Xia, E. H. Chi, Q. V. Le, D. Zhou: *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*, arXiv:2201.11903v6, 10. 1. 2023 (Google Research, Brain Team), NeurIPS 2022. Licenca članka: CC BY 4.0. Zapisano po svoje, v slovenščini. Datum branja: 29. 11. 2026. Številke preverite pri viru.

## Glavna zamisel

Navadno few-shot pozivanje modelu pokaže nekaj parov vprašanje–odgovor, model pa nato takoj izpiše odgovor. Avtorji v vsak zgled vstavijo še **verigo misli**: nekaj kratkih stavkov v naravnem jeziku z vmesnimi koraki, ki vodijo do odgovora. Zgled je torej trojka ⟨vprašanje, veriga misli, odgovor⟩ (slika 1). Model nato tudi sam najprej napiše korake in šele potem odgovor. Modela ne učijo dodatno, vse je le poziv za obstoječi model (§6, E.2).

Bistvena ugotovitev: metoda deluje šele pri **dovolj velikih modelih (okoli 100 G parametrov)**. Tam močno izboljša naloge z več koraki (računske besedilne naloge, zdrava pamet, simbolne naloge). Pri majhnih modelih ne pomaga ali celo škodi (§3.2, A.1).

## Ključni podatki

**Postavitev (§3.1, dodatek G, D.3)**
- **8 ročno napisanih zgledov** z verigo misli (tabela 20). Isti nabor so uporabili za vse računske naloge razen AQuA, kjer so bili 4 zgledi z izbirnimi odgovori (tabela 21). Zgledov niso posebej optimizirali. Število 8 je določila omejitev vhoda na 1024 žetonov (D.3).
- Računske naloge: **GSM8K** (1319 nalog), **SVAMP** (1000), **ASDiv** (2096), **AQuA** (254, izbirni odgovori), **MAWPS** (podmnožice SingleOp 562, SingleEq 508, AddSub 395, MultiArith 600) (tabela 12).
- Modeli: GPT-3 (InstructGPT 350M, 1,3B, 6,7B, 175B), LaMDA (422M–137B), PaLM (8B, 62B, 540B), UL2 20B, Codex. Dekodiranje je požrešno (greedy). Avtorji omenijo, da kasnejše delo (self-consistency) izboljša rezultat z večinskim glasom več vzorčenih verig (§3.1).

**Glavni rezultat GSM8K (slika 2, tabela 1)**
- **PaLM 540B: 17,9 % s standardnim pozivom → 56,9 % z verigo misli** (58,6 % z zunanjim kalkulatorjem). Prejšnji najboljši rezultat je bil 55 %: fino nastavljen GPT-3 175B s preverjevalnikom (Cobbe in sod.). Fino nastavljen GPT-3 brez preverjevalnika je dosegel 33 %.
- Opomba: v isti tabeli ima **Codex 63,1 %** (19,7 → 63,1), torej več kot PaLM. Povzetek trdi, da je najboljši PaLM. Codex je bil dodan šele v različici v5 (E, Version Control).
- GPT-3 175B: 15,6 → 46,9. LaMDA 137B: 6,5 → 14,3.
- Zunanji kalkulator (Pythonov `eval` na enačbah v verigi) pri večini nalog še izboljša rezultat (tabela 1).

**Pojav šele pri velikosti (§3.2, tabela 2, A.1)**
- Veriga misli je »emergentna«: majhnim modelom ne pomaga, korist se pokaže šele pri okoli 100 G parametrov.
- Kvalitativno: majhni modeli pišejo **tekoče, a nelogične verige** in so zato **slabši** kot s standardnim pozivom. Po A.1 veriga misli škodi večini modelov pod 10 G.
- Primeri iz tabele 2 (GSM8K): LaMDA 420M 2,6 → 0,4, GPT 350M 2,2 → 0,5, GPT 6,7B 4,0 → 2,4, PaLM 8B 4,9 → 4,1.
- Zakaj majhni modeli odpovejo (A.1): ne obvladajo niti preprostega preslikovanja simbolov, imajo šibkejšo aritmetiko in pogosto ne pridejo do končnega odgovora, ki bi ga bilo mogoče prebrati (ponavljanje, logika brez zaključka).
- Napake PaLM 62B (A.1, slika 9): pregledali so 45 napak. 20 je bilo napak razumevanja pomena (540B jih popravi 6), 18 manjkajočih korakov (popravi 12), 7 drugih (halucinacije, ponavljanje, simboli; popravi 4). Avtorji opozorijo, da je velikost pogosto pomešana z drugimi dejavniki, npr. računom za učenje.

**Korist je večja pri težjih nalogah (§3.2, tabela 3, A.3)**
- Pri GSM8K se je rezultat največjih modelov GPT in PaLM več kot podvojil.
- Pri **SingleOp** (en sam korak) je izboljšava majhna ali negativna: PaLM 540B 94,1 → 94,1, GPT-3 175B 90,9 → 88,8. Pri AddSub ima PaLM 540B 93,9 → 91,9. Pri MultiArith (več korakov) pa 42,2 → 94,7.
- Pravilo avtorjev (A.3): veriga misli najbolj pomaga, ko so izpolnjeni trije pogoji: (1) naloga je težka in zahteva več korakov, (2) model je velik, (3) krivulja skaliranja je pri standardnem pozivu ravna. Če pogoj ni izpolnjen, je korist manjša. Kjer je model že pri 90 % ali več, ni več prostora za izboljšavo.
- Ni pomagalo povsod tudi pri velikih modelih: LaMDA 137B na AQuA 25,5 → 20,6. GPT-3 175B na CSQA 79,5 → 73,5 in StrategyQA 65,9 → 65,4 (tabela 4, A.2).

**Ablacije (§3.3, slika 5, tabela 6 za LaMDA 137B; tabela 7)**
- **Samo enačba** (model izpiše le enačbo, nato odgovor): pri GSM8K ne pomaga (5,4 % proti 6,5 % standardno, 14,3 % z verigo). Naloge so pomensko pretežke, da bi jih model neposredno prevedel v enačbo (zgled s ping-pongom v A.4). Pri nalogah z enim ali dvema korakoma pa enačba pomaga: SVAMP 35,1, ASDiv 45,9, MAWPS 50,1 proti 29,5 / 40,1 / 43,2 standardno.
- **Samo spremenljiv račun** (model izpiše toliko pik, kolikor ima enačba znakov): približno enako kot standardno (GSM8K 6,4). Sama dodatna količina žetonov oziroma računa torej ni razlog za uspeh. Šteje izražanje vmesnih korakov v jeziku.
- **Veriga po odgovoru** (najprej odgovor, nato razlaga): približno enako kot standardno (GSM8K 6,1, pri Concat celo 0,0). Korist torej ni le v »priklicu znanja«. Model dejansko uporabi zaporedno sklepanje, ki ga napiše **pred** odgovorom.

**Robustnost (§3.4, slika 6, A.2, D.3, tabeli 6–7)**
- Trije avtorji (A, B, C) so neodvisno napisali verige za iste zglede (dodatek H). Dodan je bil še namerno jedrnat slog. Za GSM8K pri LaMDA 137B: B 15,5, C 17,6, jedrnat 11,1. Vse so nad standardnimi 6,5. Uspeh torej ni odvisen od enega jezikovnega sloga.
- Trije nabori po 8 zgledov iz učne množice GSM8K, ki so jih napisali ljudje brez znanja strojnega učenja: 12,6–12,7 na GSM8K. Tudi to je precej nad standardnim pozivom. Zgledi niso nujno iz iste porazdelitve kot testne naloge.
- Vrstni red zgledov (5 semen): standardni odkloni so večinoma majhni. Izjema je met kovanca (do ±11,1).
- Število zgledov (slika 11, LaMDA 137B, 5 nalog; 1–8 zgledov, pri zadnjih črkah 1–4): prednost ostane. Pri standardnem pozivu povečanje z 8 na 16 zgledov ni ujelo verige misli.
- Pisanje poziva še vedno šteje: pri metu kovanca je bil A 99,6 %, C pa 71,4 % (standardno 50,0 %). Obračanja seznama s 5 elementi dva avtorja nista znala rešiti s pozivom, tretji pa ga je rešil popolnoma (A.2).

**Zdrava pamet (§4, slika 7, tabela 4)**: CSQA, StrategyQA, Date Understanding, Sports Understanding (BIG-bench), SayCan (načrt dejanj robota).
- PaLM 540B, standardno → veriga: CSQA 78,1 → 79,9 (minimalno), StrategyQA 68,6 → 77,8, Date 49,0 → 65,3, Sports 80,5 → 95,4 (navdušen poznavalec športa doseže 84 %), SayCan 80,8 → 91,7.
- Besedilo §4 navaja za StrategyQA 75,6 % proti prejšnjim najboljšim 69,4 %, tabela 4 pa 77,8 (glej neskladja).

**Simbolne naloge in posploševanje na daljše vhode (§5, slika 8, tabela 5)**
- Zadnje črke besed (»Amy Brown« → »yn«) in met kovanca (sledenje stanju). Zgledi imajo 2 koraka, test izven domene (OOD) pa 3 ali 4.
- PaLM 540B, zadnje črke: 2 besedi 7,6 → 99,4, 3 besede 0,2 → 94,8, 4 besede 0,0 → 63,0. Kovanec: 98,1 → 100, OOD 3: 49,3 → 98,6, OOD 4: 54,8 → 90,2.
- Standardni poziv OOD povsem odpove. Z verigo misli rezultat z velikostjo raste, a ostane nižji kot v domeni. Tudi tu majhni modeli odpovejo, čeprav je struktura rešitve že dana v zgledih.

**Analiza verig LaMDA 137B na GSM8K (§3.2, D.1, D.2)**
- 50 pravilnih odgovorov: skoraj vse verige so bile tudi logično in računsko pravilne. Ena (ali dve, glej neskladja) je prišla do pravilnega odgovora po naključju z napačnim sklepanjem. Pri prostih odgovorih je naključni zadetek redek, pri izbirnih ali da/ne nalogah pa precej verjetnejši (D.1).
- 50 napačnih odgovorov (D.2): **46 % verig je bilo »skoraj pravilnih«**: 8 % samo računska napaka (kalkulator bi jo popravil), 16 % napačna preslikava števil (*symbol mapping*), 22 % manjkajoči en korak. **54 % je imelo hude napake** razumevanja pomena, od teh 8 od 27 tudi nepovezano (nekoherentno) verigo. 34 % je imelo računske napake poleg drugih.

## Omejitve (kot jih navajajo avtorji)

- Posnemanje človekovega razmišljanja ne odgovori na vprašanje, ali mreža res »sklepa«. To ostaja odprto (§6). Popolna razlaga računanja, ki podpira odgovor, je odprto vprašanje (§2).
- **Ni zagotovila, da je pot sklepanja pravilna.** Napačna pot lahko vodi do napačnega ali po naključju pravilnega odgovora. Pri izbirnih nalogah je to verjetneje (§6, D.1, D.2).
- Ročno pisanje verig je poceni za nekaj zgledov, za fino nastavljanje pa bi bilo predrago (§6).
- Deluje le pri velikih modelih, zato je **draga za uporabo v praksi**. Kako sklepanje doseči pri manjših modelih, je odprto (§6).
- Korist se ni popolnoma prenesla med modeli (GPT-3 na CSQA in StrategyQA) (A.2).
- Pisanje poziva še vedno vpliva na rezultat, ponekod močno (A.2).
- Kontrolni seznam (1c): verige niso vedno resnične. Avtorji izrecno **ne priporočajo uporabe teh verig kot dejstev ali v resničnih okoljih**.
- Ablacije in robustnost so večinoma samo na LaMDA 137B, ker so bili klici GPT-3 in PaLM omejeni in dragi (tabeli 6–7). Modela LaMDA in PaLM nista javna (E.1).

**Neskladja v samem besedilu (navajam jih, ne razrešujem):**
- Pravilne verige: §3.2 navaja »vse pravilne razen dveh, ki sta naključno prišli do pravilnega odgovora«. D.1 navaja le eno. D.1 govori o 5 manjših nepopolnostih, naslov tabele 9 pa o 7.
- Kalkulator za LaMDA 137B GSM8K: D.2 navaja 14,3 → 17,3 »kot kaže tabela 2«. Tabela 2 kalkulatorja nima, tabela 1 pa ima 17,8.
- SVAMP z verigo za LaMDA 137B: 37,5 v tabelah 1–2, 36,7 v tabeli 6.
- StrategyQA PaLM 540B: 75,6 % v §4, 77,8 % v tabeli 4.
- §5 govori o »teh treh nalogah«, opisani pa sta le dve simbolni nalogi. E.3 pravi, da so simbolni nabori opisani v §4, v resnici pa v §5.
- Velikost najmanjšega LaMDA: 422M v §3.1, 420M v tabelah.
