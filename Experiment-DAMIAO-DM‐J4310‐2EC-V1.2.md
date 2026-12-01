# Experiment: Pádový test (Drop Test) 1D rigu s DAMIAO DM-J4310-2EC V1.2 v MuJoCo

## 1. Definice experimentu

Cílem tohoto experimentu je v simulačním prostředí **MuJoCo** ověřit, zda vybrané motory **DAMIAO DM-J4310-2EC V1.2** dokážou bezpečně ubrzdit volný pád jednoho páru nohou z výšky, aniž by trup narazil spodní stranou o podlahu. Zároveň chceme zjistit, jaké momenty, rychlosti otáčení a mechanické výkony při dopadu vznikají v kyčli a v koleni.

### Testovaná sestava a parametry modelu
* **1D svislé vedení:** Trup (`torso`) je uchycený na svislém vedení v ose $Z$ (`z_rail`), takže se pohybuje pouze nahoru a dolů, stejně jako na našem fyzickém testovacím standu. Pravá a levá noha jsou zrcadlově proti sobě, aby se při nárazu vyrušily boční síly.
* **Rozměry M-nohy:** Stehno (`femur`) má délku `0,14 m` a holeň (`tibia`) `0,15 m`. V klidu stojí robot v klasickém M-postoju (kolena zvednutá nad úroveň kyčlí, holeně svisle dolů).
* **Hmotnost a umístění motoru:**
  * Výchozí hmotnost připadající na jeden pár nohou je `2,5 kg` (což odpovídá zhruba třetině celkové hmotnosti hexapoda).
  * Pomocí parametru `capstan_knee` můžeme přepínat, kde je uložený motor kolene: při `True` je motor v trupu a nohu ovládá přes lanko (holeň pak váží jen `45 g`), při `False` je celý motor (`306 g`) připevněný přímo na noze.
* **Podmínky pádu:** Trup pouštíme z výšky `0,65 m` nad zemí. Za hranici nárazu považujeme výšku těžiště `0,04 m`, kdy se spodní hrana trupu dotkne podlahy.

### Omezení motorů podle datasheetu (DM-J4310-2EC V1.2)
Aby simulace odpovídala realitě, omezujeme ve funkci `limit_motor_torque()` výstupní moment reálnými limity pohonu:
* **Proudový limit:** Špičkový moment je omezen na `±12,5 Nm` (při proudu `20 A`), trvale motor snese `3,5 Nm`.
* **Pokles momentu s otáčkami (Back-EMF):** S rostoucí rychlostí motoru ve směru záběru klesá dostupný moment až k maximálním otáčkám naprázdno – pro **48V** verzi je limit `450 rpm` (`47,12 rad/s`), pro **24V** verzi `220 rpm` (`23,04 rad/s`).
* **Setrvačnost a tření:** V kloubech je započítaná setrvačnost rotoru přes převodovku 10:1 (`armature = 0,0038 kg·m²`), viskózní tlumení (`0,03 Nm·s/rad`) a statické tření (`0,15 Nm`).

---

## 2. Průběh experimentu

Simulace běží po dobu `2,5 s` s krokem `1 ms` (`timestep = 0,001 s`). Kdyby měl robot nohy skrčené v M-postoju už během pádu, neměl by téměř žádnou brzdnou dráhu a trup by narazil na zem. Řízení jsme proto rozdělili do dvou fází:

1. **Ve vzduchu (`not landed`):**
   * Nohy držíme mírně natažené směrem dolů (`pre_hip = 0,20 rad`, `pre_knee = -0,20 rad`) s měkkým nastavením PD regulátoru (`kp = 5,0`, `kd = 0,5`).
   * Díky tomu máme před dopadem co nejdelší brzdnou dráhu a kolena se při dotyku se zemí správně zalomí směrem nahoru do tvaru M.
2. **Po dotyku se zemí (`data.ncon > 0`):**
   * Jakmile se chodidla dotknou podlahy, přepneme cílové úhly kloubů do klidového M-postoje (`stance_hip = -0,45 rad`, `stance_knee = 0,40 rad`).
   * Během `0,1 s` pak plynule zvýšíme tuhost i tlumení regulátoru na hodnoty pro klidový postoj (`kp_stand`, `kd_stand`), které se přepočítávají podle hmotnosti trupu.

V průběhu celého testu ukládáme v každém kroku výšku trupu $Z$, rychlost pádu $V_z$, momenty a rychlosti v kyčli i v koleni a mechanický výkon $P = |\tau \cdot \omega|$.

---
## 3. Naměřené grafy ze simulace

| ![Průběh pádového testu – s lankovým převodem do kolene](https://github.com/Stekra88/Jumping-Hexapod/blob/main/images/drop_test_results_c_on.png) | ![Průběh pádového testu – bez lankového převodu do kolene](https://github.com/Stekra88/Jumping-Hexapod/blob/main/images/drop_test_results_c_off.png) |
| :---: | :---: |
| *Průběh pádového testu – s lankovým převodem do kolene* | *Průběh pádového testu – bez lankového převodu do kolene* |

**Popis jednotlivých grafů:**
1. **Výška trupu $Z$ a rychlost pádu $V_z$ (1. graf):** Zobrazuje volný pád z výšky `0,65 m`, okamžik dotyku se zemí a následné zbrzdění trupu nad červenou přerušovanou čárou (`0,04 m`), která označuje kolizi s podlahou.
2. **Moment na kyčli a koleni (2. graf):** Porovnává průběh momentu v obou kloubech se špičkovým limitem motoru (`±12,5 Nm`) a trvalým limitem (`±3,5 Nm`), na kterém se hodnoty ustálí po zklidnění robota.
3. **Úhlová rychlost kloubů (3. graf):** Ukazuje rychlost otáčení kyčle a kolene v `rad/s` i v `RPM` a potvrzuje, že při 48 V mají motory dostatečnou otáčkovou rezervu pod hranicí `450 rpm`.
4. **Mechanický výkon (4. graf):** Znázorňuje okamžitý výkon při tlumení pádu zvlášť pro kyčel, koleno i celkový výkon všech čtyř motorů dohromady.

---

## 4. Závěr a vyhodnocení výsledků

Ze simulací pádového testu (z výšky `0,65 m` při `48 V` a celkové hmotnosti sestavy `2,50 kg`, z čehož `1,07 kg` tvoří samotné šasi a `1,22 kg` čtveřice motorů) jsme získali hlavní poznatky pro stavbu testovacího standu i robota:

- **Hladké utlumení bez zákmitů:** Přednatažení nohou ve vzduchu prodloužilo brzdnou dráhu, takže trup v obou konfiguracích bezpečně zastavil ve výšce `0,097 m` nad zemí (bez nárazu) a klidně se ustálil bez rozkmitání.
- **Velká momentová rezerva při dopadu i stání:** Díky započítání hmotnosti motorů do celkových `2,50 kg` mají pohony při pádu výraznou rezervu – špičkový moment kyčle dosahuje `6,81–6,93 Nm` a kolene `7,16–8,46 Nm` (bezpečně pod limitem `12,5 Nm`). Po ustálení v M-postoju nesou svislé holeně váhu přímo, takže moment v koleni klesne téměř k nule (`~0,1 Nm`) a kyčel drží jen `1,2–1,6 Nm` (méně než polovinu trvalého limitu `3,5 Nm`).
- **Rychlostní a výkonová rezerva:** Při tlumení pádu dosáhly klouby rychlosti maximálně `15,06–15,71 rad/s` (`144–150 rpm`), což by s rezervou zvládla i 24V verze (`23,0 rad/s`), a celkový špičkový výkon všech 4 motorů dosáhl `286,0 W` (bez capstanu), respektive `388,4 W` (s capstanem). Napájení `48 V` (`47,1 rad/s`) nám tak dává velkou rychlostní i výkonovou rezervu hlavně pro samotný výskok.
- **Lankový převod v koleni (`Capstan`):** V samotném 1D pádovém testu vycházelo o něco příznivěji umístění motorů přímo na kolenou (`Capstan = False` – nižší špičkový moment kolene `7,16 Nm` oproti `8,46 Nm` a nižší špičkový výkon `286,0 W` oproti `388,4 W`), protože hmotnost kolenových motorů šla svislou holení přímo do podlahy a nezatěžovala odpruženou hmotu trupu. 

Pro skákání se zdá i přesto výhodnější přesunout motory do trupu – výrazně se tím odlehčí noha při rychlém švihu a lanko navíc chrání převodovku kolene před tvrdými rázy. (nutné ověřit experimentem)