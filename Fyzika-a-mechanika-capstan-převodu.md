# Teoretický rozbor fyziky a mechaniky lankového převodu (Capstan Drive)

Tato sekce výzkumu se zabývá teoretickým odůvodněním a fyzikálními principy lankového převodu pro použití v odrazových kloubech dynamicky se pohybujícího hexapoda. Zaměřuje se na redukci setrvačnosti, zpětnou poddajnost a matematický model přenosu síly.

## 1. Redukce momentu setrvačnosti (Paralelní kinematika)

Využití lankového převodu teoreticky umožňuje přesunout těžké aktuátory z pohyblivých kloubů přímo do centrálního trupu robota. Aplikací paralelní kinematiky je minimalizován problém sériového zapojení, kdy v klasickém pojetí motory nesou mrtvou váhu jeden druhého.

Končetina může být tvořena převážně lehkými komponenty (např. duté uhlíkové trubičky), přičemž kinetická síla je přenášena přes vysokopevnostní polyetylenové vlákno (např. Dyneema). Výsledný moment setrvačnosti $I$ končetiny vůči ose otáčení je definován vztahem:

$$I = \sum m_i r_i^2$$

Kde $m_i$ představuje hmotnost jednotlivých elementů nohy a $r_i$ jejich vzdálenost od osy rotace. Oddělením hmotnosti aktuátorů od pohyblivých segmentů se tento moment setrvačnosti teoreticky limitně blíží nule. Podle 2. Newtonova zákona pro rotaci:

$$\tau = I \alpha$$

umožňuje tento předpoklad dosažení extrémních úhlových zrychlení $\alpha$ při stejném vstupním krouticím momentu $\tau$, což je pro dynamickou fázi odrazu a letu stěžejní.

## 2. Zpětná poddajnost a absorpce rázů (Backdrivability)

Mechanismus lankového převodu se vyznačuje teoreticky nulovou mechanickou vůlí a velmi nízkým pasivním třením. Absence ozubení minimalizuje pasivní odpor, což je fundamentální předpoklad pro úspěšnou implementaci impedančního řízení.

Rovnice dynamiky kloubu se při dopadu dá zjednodušit na:

$$\tau_{motor} = \tau_{external} - \tau_{friction} - I \alpha$$

Při interakci s podložkou vnější rázová síla $\tau_{external}$ okamžitě překonává nepatrné tření $\tau_{friction}$ a roztáčí motor inverzním směrem. Na rozdíl od planetových převodovek, kde vzniká riziko nevratného poškození ozubení rázovou vlnou, umožňuje lankový převod teoretické využití elektromagnetického pole motoru jako elektronické pružiny a tlumiče pro plynulou absorpci kinetické energie.

## 3. Přenos síly vláknovým třením

Schopnost přenosu vysokého točivého momentu bez prokluzu lanka na hladké hnací hřídeli je popsána Eulerovou rovnicí vláknového tření (Capstan equation):

$$T_{load} = T_{hold} \cdot e^{\mu \theta}$$

Kde:

$T_{load}$ představuje tahovou sílu působící na zátěž.

$T_{hold}$ je zbytkové napětí na volném (taženém) konci lanka.

$\mu$ značí koeficient statického tření mezi lankem a povrchem hřídele.

$\theta$ je celkový úhel opásání vyjádřený v radiánech.

Exponenciální povaha této rovnice ukazuje, že i při malém koeficientu tření $\mu$ vede navýšení počtu závitů (růst $\theta$) k masivnímu nárůstu maximální přenesené síly. Teoreticky tak stačí pouze několik závitů k bezpečnému přenosu i maximálních proudových špiček generovaných motorem při odrazu.

## 4. Kinematika převodu a sektorová kladka

Převodový poměr $i$ lankového mechanismu je dán poměrem poloměrů hnané a hnací části:

$$i = \frac{R_{kladka}}{r_{hridel}}$$

Pro účely dynamického výskoku a zachování nízké celkové hmotnosti je cíleno na převodový poměr přibližně 4:1. Protože klouby (Femur a Tibia) pro svůj pohyb v uvažovaném pracovním rozsahu nevyžadují plnou rotaci o $360^\circ$ (při níž by reálně hrozilo namotání a přetržení lanka), lze teoretizovat nahrazení plnohodnotného kruhového kola tzv. sektorovou kladkou (tvar výseče). Tento přístup by měl vést k další významné úspoře prostorových nároků a dodatečné rotační hmotnosti v kyčelním segmentu robota.

## 5. Mechanická tuhost

Tuhost systému je u lankového převodu závislá primárně na podélné pružnosti použitého vlákna, která se řídí Hookovým zákonem:

$$k = \frac{E \cdot A}{L}$$

Kde $E$ je Youngův modul pružnosti v tahu, $A$ je průřez lanka a $L$ je jeho volná délka. Teoretické využití materiálů s vysokým modulem pružnosti (jako je UHMWPE - Dyneema) předpokládá vysokou hodnotu tuhosti $k$, což by mělo zaručit bezprostřední přenos sil bez projevů nežádoucí latence v řídicí smyčce.# 