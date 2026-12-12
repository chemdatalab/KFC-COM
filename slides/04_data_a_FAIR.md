---
marp: true
theme: upol-16x9
lang: cs
paginate: true
math: katex
---


<!-- _class: lead -->

# Data

## Správa, metadata, principy FAIR

<span class="cite">KFC/COM · ZS 2026 · týden 4</span>

---

## Otázka hodiny

Kdyby vás zítra přejela tramvaj,
dokončí někdo vaši práci z vašich souborů?

---

## Test replikovatelnosti

Deset minut, ve dvojici.

1. Vyměňte si přístup ke své datové složce
2. Zjistěte, **co je v řádku 15 sloupci D** — veličina a jednotky
3. Zjistěte, **jak ta hodnota vznikla**

Autor nesmí pomoct ani slovem.

---

## FAIR

| | |
| --- | --- |
| **Dohledatelná** | trvalý identifikátor a popisná metadata |
| **Přístupná** | známý postup, i když jsou pod heslem |
| **Propojitelná** | otevřený formát a slovník |
| **Znovupoužitelná** | licence a popis, jak vznikla |

FAIR neznamená otevřená. Data mohou být uzavřená a přitom FAIR.

![bg right:42% fit](img/04_data_a_FAIR/s04_fair_principy.png)

<span class="cite">Wilkinson M. a kol.: The FAIR Guiding Principles. Scientific Data 3:160018 (2016).</span>

---

## README a metadata

Jeden textový soubor ve složce. Co v něm být musí:

- Co data obsahují a v jakých jednotkách
- Kdy a čím byla naměřena, s jakým nastavením
- Kdo je pořídil a koho se ptát
- Jak se jmenují sloupce a co znamenají zkratky

![bg right:42% fit](img/04_data_a_FAIR/s05_readme_struktura.png)

---

## Formáty a názvy souborů

**Formáty.** CSV a TXT přečte každý. Formát přístroje za pět let nikdo.

**Názvy.** Datum vepředu ve tvaru RRRR-MM-DD, bez mezer a diakritiky.
Žádné „final2_opravene_NOVE.xlsx".

![bg right:42% fit](img/04_data_a_FAIR/s06_formaty_nazvy.png)

---

## Identifikátory, které vás přežijí

- **DOI** u datové sady — data jdou publikovat samostatně a citovat
- **ORCID** u vás — jednoznačně vás odliší od jmenovců
- **RRID** u materiálů a protilátek

Repozitáře: Zenodo, OSF, oborové repozitáře vašeho podoboru.

![bg right:42% fit](img/04_data_a_FAIR/s07_identifikatory_pid.png)

---

## Licence

Creative Commons u dat a textů, otevřené licence u kódu.

**CC BY** stačí pro většinu případů. Bez licence si nikdo netroufne data
použít — a to je přesně opak toho, co chcete.

![bg right:45% h:560](img/04_data_a_FAIR/s08_licence_spektrum.png)

---

## Mini-DMP: pět otázek

1. Jaká data vznikají a kolik jich bude?
2. V jakých formátech a podle jakého klíče se jmenují soubory?
3. Kde leží, jak dlouho a v kolika kopiích?
4. Co zveřejním, kdy a pod jakou licencí?
5. Co zveřejnit nelze a proč?

Pak si plány vyměňte a hledejte v tom cizím díru.

![bg right:42% fit](img/04_data_a_FAIR/s09_sdileni_dat_spektrum.png)

---

## Zálohy: pravidlo 3-2-1

**Tři** kopie dat, na **dvou** různých médiích, **jedna** mimo budovu.

Záloha, kterou jste nikdy nezkusil obnovit, není záloha.

![bg right:45% h:560](img/04_data_a_FAIR/s10_zalohy_321.png)

---

## Pro učitelskou linku

Stejná logika platí pro žákovská data — s tím rozdílem, že je nesmíte
zveřejnit vůbec.

Ochrana osobních údajů, souhlasy u fotografií ze školních akcí, výsledky
testů. Bod 5 mini-DMP je pro vás nejdůležitější.

---

## Na závěr

Data bez metadat nejsou data. Jsou to čísla.

**Do příště:** připravte si 90 vteřin o svém tématu.

<span class="cite">Podklady připraveny s pomocí AI asistenta Claude (Anthropic); obsah ověřil a upravil vyučující.</span>
