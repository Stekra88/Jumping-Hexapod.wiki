🟡 WORK IN PROGRESS

# Fáze 1.3: Geometrie končetiny, hmotnostní model a teoretické výpočty

Geometrii nohy a výpočty výkonu řešíme současně, protože délka segmentů určuje jak páku působící na kloub, tak dráhu, na které může robot před odlepením zrychlovat. 

Tuto fázi rozdělíme do dvou částí dle rozměrů robota:

1. **Varianta A (Malý hexapod):** Váha $\le 1,5\text{ kg}$, rozpětí $\sim 40\text{ cm}$, segmenty $L \approx 7\text{ cm}$. Architektura: **2x Capstan** (kyčel i koleno).
2. **Varianta B (Velký hexapod):** Váha $\le 5,0\text{ kg}$, rozpětí $\sim 80\text{ cm}$, segmenty $L \approx 15\text{ cm}$. Architektura: **QDD (kyčel) + Capstan (koleno)**.

Oba návrhy následně můžeme otestovat v simulaci v MuJoCo, která rozhodne o finální realizaci. 

---

❕❕ výpočty jsou pouze jako odhady, nejdeme prozatím do hloubky ❕❕

## 1. Kinematika a 3 fáze odrazu (Countermovement Jump)

Pro dosažení maximální výšky skoku při zachování pavoučího postoje (sprawling stance) nemůže robot skákat z běžného stoje. Odraz jsme proto rozdělili do tří fází:

<img width="200" height="300" alt="phases" src="https://github.com/user-attachments/assets/380a8d4c-6144-49c7-9d6f-1a7d7d835144" />

1. **Fáze 1 – Hluboký dřep (Crouch) [nahoře]:** 
   Trup robota klesne nejtěsněji k zemi. Femury míří ostře nahoru, kolena jsou vysoko nad úrovní trupu a chodidla jsou stažená pod tělo (třeba udělat přípravný krok). Tímto rozložením končetin získáváme maximální možnou vertikální dráhu.
2. **Fáze 2 – Vymrštění a největší páka (Thrust) [uprostřed]:** 
   Motory zaberou naplno a tlačí trup vzhůru. V momentě, kdy tělo míjí úroveň kolen, se stehenní kost (femur $L$) dostává do **vodorovné polohy vůči zemi**. V této chvíli působí na kloub kyčle nejdelší horizontální páka z celého pohybu a je třeba vyvinout špičkový krouticí moment ($\tau_{max}$).
3. **Fáze 3 – Odlepení před singularitou (Liftoff) [dole]:** 
   Trup dosahuje nejvyššího bodu kontaktu se zemí a nohy jsou téměř propnuté pod tělem. 
---

## 2. Model

❕❕ výpočty jsou pouze jako odhady, nejdeme prozatím do hloubky ❕❕


Geometrické vazby pro obě varianty:
* **Symetrie končetiny:** Stehno (femur) a lýtko (tibia) mají stejnou délku: $L_f = L_t = L$.
* **Dráha odrazu a výška v odlepení ($H_{liftoff}$):** V 1. fázi (nahoře) je břicho téměř na zemi ($z \approx 0$). Ve 3. fázi (dole) jsou oba segmenty $L$ skoro propnuté pod tělem (součet délek je $2L$, po odečtení bezpečného úhlu činí výška v odlepení **$H_{liftoff} \approx 1,8 L$**).
* **Relativní cíl skoku (3x výška robota):** Chceme, aby se robot v nejvyšším bodě letu dostal na **trojnásobek své maximální stojné výšky** ($H_{total} = 3 \cdot H_{liftoff}$). Samotný čistý výskok vzduchem po odlepení nohou ($\Delta h$) tedy musí činit **dvojnásobek této výšky**:
  $$\Delta h = 2 \cdot H_{liftoff} = 2 \cdot (1,8 L) = \mathbf{3,6 L}$$

* **Odvození potřebného přetížení:**
  Hodnota 6G vyplývá ze zákona zachování energie ($W_{odraz} = E_{p, let}$). 
  Dráha odrazu ze dřepu je $\Delta z_{push} \approx 1,5 L$, zatímco požadovaný čistý výskok ve vzduchu je dvojnásobný ($\Delta h = 3 L$). Aby robot na poloviční dráze odrazu nabral energii pro dvojnásobný let, musí vyvinout průměrné čisté zrychlení:
  $$a_{net} = g \cdot \frac{\Delta h}{\Delta z_{push}} = g \cdot \frac{3 L}{1,5 L} = 2g$$
  Po přičtení gravitace ($1g$ pro udržení vlastní váhy) musí nohy po celou dráhu odrazu vyvíjet **průměrnou sílu $3G$**. Protože síla během odrazu není konstantní (klesá s rostoucími otáčkami motoru kvůli Back-EMF a změně páky) a v reálném systému dochází ke ztrátám, odpovídá průměrnému tahu $3G$ **špičkové (peak) přetížení na počátku odrazu přibližně $6G$** (faktor špičky a ztrát $\approx 2\times$).

Z těchto pravidel plynou 4 základní rovnice pro dimenzování pohonu (při požadovaném špičkovém přetížení **6G** během Fáze 2 a rozložení váhy na $N = 6$ nohou):

1. **Špičková vertikální síla na jednu nohu ($F_{leg}$):**
   $$F_{leg} = \frac{m \cdot 6g}{6} = m \cdot g$$
   *Každá noha musí při 6G odrazu zatlačit do země silou, která se číselně rovná celkové tíze robota.*

2. **Špičkový krouticí moment v kloubu ($\tau_{max}$):**
   Počítáme pro kritickou **Fázi 2 (prostřední obrázek)**, kde je femur $L$ vodorovně se zemí:
   $$\tau_{max} = F_{leg} \cdot L = m \cdot g \cdot L$$

3. **Rychlost odrazu ($v_{out}$) a potřebné otáčky kloubu ($\omega_{max}$):**
   Aby těžiště po odlepení (Fáze 3) vyletělo ještě o $\Delta h = 3,6L$ výše, musí mít v momentu odlepení rychlost:
   $$v_{out} = \sqrt{2 \cdot g \cdot \Delta h} = \sqrt{7,2 \cdot g \cdot L}$$
   Potřebná úhlová rychlost kloubu pak vychází ze vztahu:
   $$\omega_{max} \approx \frac{v_{out}}{L} = \sqrt{\frac{7,2 \cdot g}{L}}$$

4. **Špičkový mechanický výkon na kloub ($P_{peak}$):**
   $$P_{peak} = \tau_{max} \cdot \omega_{max} = m \cdot g \cdot \sqrt{7,2 \cdot g \cdot L}$$

---

## 3. Dosazení do vytyčených velikostních variant

### Varianta A: Malý hexapod ($\le 1,5\text{ kg}$, 2x Capstan)
Koncept menšího robota, kde jsou oba klouby (kyčel i koleno) poháněny přes lankový převod (Capstan) z lehkých dronových motorů umístěných v trupu.

* **Zafixované rozměry a hmotnost:**
  * Celková hmotnost ($m$): **max. 1,5 kg** (pro 2-nohý testovací rig odpovídá zátěži $0,5\text{ kg}$).
  * Celkové rozpětí: **~40 cm** | Délka segmentů ($L$): **Femur $\approx 7\text{ cm}$, Tibia $\approx 7\text{ cm}$** ($L = 0,07\text{ m}$).
  * Výška ve Fázi 3 ($H_{liftoff} \approx 1,8L$): **12,6 cm**.
  * Čistý výskok nad zem ($\Delta h = 3,6L$): **+25,2 cm** (celková výška těžiště v letu **37,8 cm**).
* **Teoretické požadavky na 1 nohu (při stropu 1,5 kg):**
  * **Síla ($F_{leg}$):** $1,5\text{ kg} \cdot 9,81\text{ m/s}^2 = \mathbf{14,7\text{ N}}$
  * **Moment ve Fázi 2 ($\tau_{max}$):** $14,7\text{ N} \cdot 0,07\text{ m} = \mathbf{1,03\text{ Nm}}$ (při váze 1,0 kg klesne na **0,69 Nm**).
  * **Rychlost odrazu ($v_{out}$):** $\sqrt{2 \cdot 9,81 \cdot 0,252} = \mathbf{2,22\text{ m/s}}$
  * **Úhlová rychlost ($\omega_{max}$):** $\frac{2,22\text{ m/s}}{0,07\text{ m}} = \mathbf{31,7\text{ rad/s}}$ (cca **303 RPM** na kloubu).
  * **Špičkový výkon ($P_{peak}$):** $1,03\text{ Nm} \cdot 31,7\text{ rad/s} \approx \mathbf{32,7\text{ W}}$ na kloub.
* **Hardwarová realizace:**
  * Ploché dronové outrunnery (řada 4xxx nebo 5005, 100–300 KV) + 3D tištěný **Capstan převod 4:1 až 5:1** s lankem Dyneema a sektorovou kladkou. Motor samotný musí dodat moment jen **0,20 až 0,25 Nm** a řídit ho budou open-source drivery (moteus / ODrive po sběrnici CAN-FD).

---

### Varianta B: Velký hexapod ($\le 5,0\text{ kg}$, QDD + Capstan)
Koncept velkého robota, který v kyčli využívá hotový průmyslový QDD aktuátor (který ve Fázi 2 drží hlavní páku) a v koleni lankový Capstan (udrží lehkou spodní část nohy a pružně tlumí dopady).

* **Zafixované rozměry a hmotnost:**
  * Celková hmotnost ($m$): **max. 5,0 kg** (pro 2-nohý testovací rig odpovídá zátěži $1,67\text{ kg}$).
  * Celkové rozpětí: **~80 cm** | Délka segmentů ($L$): **Femur $\approx 15\text{ cm}$, Tibia $\approx 15\text{ cm}$** ($L = 0,15\text{ m}$).
  * Výška ve Fázi 3 ($H_{liftoff} \approx 1,8L$): **27,0 cm**.
  * Čistý výskok nad zem ($\Delta h = 3,6L$): **+54,0 cm** (celková výška těžiště v letu **81,0 cm**).
* **Teoretické požadavky na 1 nohu (při stropu 5,0 kg):**
  * **Síla ($F_{leg}$):** $5,0\text{ kg} \cdot 9,81\text{ m/s}^2 = \mathbf{49,1\text{ N}}$
  * **Moment ve Fázi 2 ($\tau_{max}$):** $49,1\text{ N} \cdot 0,15\text{ m} = \mathbf{7,36\text{ Nm}}$ (při váze 4,0 kg klesne na **5,89 Nm**).
  * **Rychlost odrazu ($v_{out}$):** $\sqrt{2 \cdot 9,81 \cdot 0,54} = \mathbf{3,25\text{ m/s}}$
  * **Úhlová rychlost ($\omega_{max}$):** $\frac{3,25\text{ m/s}}{0,15\text{ m}} = \mathbf{21,7\text{ rad/s}}$ (cca **207 RPM** na kloubu).
  * **Špičkový výkon ($P_{peak}$):** $7,36\text{ Nm} \cdot 21,7\text{ rad/s} \approx \mathbf{160\text{ W}}$ na kloub.
* **Hardwarová realizace:**
  * **Kyčel (QDD):** Komerční integrovaný aktuátor s CAN sběrnicí – kandidáti: **RobStride (01 / 02)**, **Unitree (GO-M8010-6)**, **MyActuator (řada RMD-X6 / X8)** nebo **Xiaomi CyberGear**. Tyto pohony dávají špičkově 12 až 23 Nm a rychlost 20–30 rad/s, takže požadavek **7,36 Nm** ve Fázi 2 a **21,7 rad/s** ve Fázi 3 splňují s rezervou.
  * **Koleno (Capstan):** Střídavý motor umístěný u horního kloubu, který přes silnější lanko Dyneema přenáší moment ~7,4 Nm do kolene. Tím je těžký motor odstraněn z kolenního kloubu a převodovka v kyčli je při dopadu chráněna poddajností lanka v koleni.

---

## 4. Souhrnné porovnání obou asymptot

| Parametr | Varianta A: Malý ($\le 1,5\text{ kg}$) | Varianta B: Velký ($\le 5,0\text{ kg}$) | Fyzikální souvislost |
| :--- | :--- | :--- | :--- |
| **Koncepce převodů (Kyčel / Koleno)** | **Capstan / Capstan** | **QDD / Capstan** | 
| **Celkové rozpětí / Segmenty ($L$)** | ~40 cm / **7 + 7 cm** | ~80 cm / **15 + 15 cm** | 
| **Dráha odrazu (Fáze 1 $\rightarrow$ Fáze 3)** | **12,6 cm** | **27,0 cm** | 
| **Čistý výskok ($\Delta h$) / Celkem v letu** | **+25,2 cm** (celkem 37,8 cm) | **+54,0 cm** (celkem 81,0 cm) | 
| **Potřebná síla na nohu ($F_{leg}$)** | $\le 14,7\text{ N}$ | $\le 49,1\text{ N}$ | 
| **Max. moment ve Fázi 2 ($\tau_{max}$)** | **$\le 1,03\text{ Nm}$** | **$\le 7,36\text{ Nm}$** | 
| **Max. rychlost ve Fázi 3 ($\omega_{max}$)** | **31,7 rad/s (303 RPM)** | **21,7 rad/s (207 RPM)** |
| **Špičkový výkon na kloub ($P_{peak}$)** | $\le 32,7\text{ W}$ | $\le 160\text{ W}$ | 
| **Kandidáti pohonů** | Dronové motory + 3D tisk + moteus | RobStride / Unitree / MyActuator + Capstan | 

---

## Další postup: Přenos obou variant do simulace

V této fázi **neděláme finální rozhodnutí**. Obě varianty převedeme do simulačního prostředí **MuJoCo** (případně proženeme optimalizací v MATLABu), kde je porovnáme.

**+ vzememe v potaz cenu výroby a dostupnost dílů**