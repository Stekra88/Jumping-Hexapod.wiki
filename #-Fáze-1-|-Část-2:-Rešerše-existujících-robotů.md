# Fáze 1 | Část 2: Rešerše existujících robotů a inspirace

Při hledání vhodného konceptu jsme prošli existující roboty. Zaměřili jsme se na to, jak se řeší pohony, přenosy síly a konstrukci nohou pro skákání a tlumení pádů.

## 1. MIT Cheetah / Mini Cheetah
Tento čtyřnohý robot (quadruped) je dnes základem moderní robotiky.
* **Co z něj bereme:** Koncept pohonů QDD (Quasi-Direct Drive). Používá široké ploché střídavé (brushless) motory s malým převodem. Díky tomu nemá noha skoro žádný pasivní odpor. Motor cítí náraz přes změnu proudu a funguje při dopadu jako elektronická pružina a tlumič.
* **Rozdíl oproti nám:** Cheetah má (překvapivě) pouze 4 nohy, používá v kloubech planetové převodovky a má "savčí" postoj (nohy přímo pod tělem).

## 2. Projekty od Aaeda Musy (zejména robot CARA)
Aaed Musa staví roboty pomocí 3D tisku a běžně dostupných dílů. Jeho čtyřnohý robot **CARA** (Capstans Are Really Awesome) byl pro tento projekt hlavní inspirací, která nás přivedla k použití lankového převodu (capstan drive).
* **Co z něj bereme:** 
  * **Lankový převod v praxi:** CARA nepoužívá ozubená kola, ale přenáší sílu z plochých motorů přes lanko (Dynamica DM20 / Dyneema).
  * **Paralelní kinematika:** Motory jsou upevněné nahoře u těla a hýbou nohou přes pěti-kloubový mechanismus (five-bar linkage). Samotná noha je díky tomu extrémně lehká. (přenesení váhy z končetiny do trupu)
  * **Dostupná výroba:** Ukázal, že přesný capstan převod (u něj v poměru 8:1) a pevná konstrukce se dají reálně vyrobit na běžné 3D tiskárně z pevných plastů s uhlíkovým vláknem (PET-CF, PC) a řídit dostupnými drivery (ODrive).

---

## Zjištěná neprobádaná oblast: Skákající pavoučí hexapod
Během rešerše jsme narazili na zásadní fakt: **V současnosti neexistuje žádný šestinohý robot (hexapod) s pavoučím postojem (sprawling stance – kolena směřující nahoru a do stran), který by byl určený pro dynamické skákání pomocí motorů.**

Proč? A v čem je náš přínos?
1. **Běžní hexapodi neskáčou:** Klasické šestinohé roboty pohání pomalá serva. Mají velký převod, obrovské tření a při pokusu o skok nebo tvrdý dopad by se jim vylámaly zuby v převodovkách, nebo by zkrátka nevyvinuli dostatečnou sílu vzhůru.
2. **Problém s váhou (Hmotnostní paradox):** Všichni skákající roboti (jako Cheetah nebo CARA) mají 4 nohy a nohy pod tělem jako pes. Hexapod má o dvě nohy (a 6 motorů) víc, což přidává mrtvou váhu navíc (dá se kompenzovat tím že každá noha odrazí více než váží pak se vyplatí při odrazu více nohou). Pavoučí postoj s koleny do stran navíc vytváří velkou páku na klouby u těla.
3. **Přínos? Řešení?:** Spojit výhody lehkého lankového převodu (podle projektu CARA) a zvážit přínos QDD řízení (podle MIT Cheetah) a aplikovat je na pavoučí geometrii. Pavoučí postoj nám totiž umožní téměr položit břicho robota až na zem, čímž získáme nejdelší možnou dráhu pro odraz. Zároveň při dopadu rozložíme náraz mezi více nohou v hezčím opěrném tvaru.

a celkově... čím více nohou, tím více Adidas... :D