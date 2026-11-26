# Fáze 1: Rešerše převodů pro odrazové klouby

V této fázi je potřeba vyřešit výběr převodů pro hlavní odrazové klouby nohy (kyčel a koleno v ose Pitch). Osu Z (zatáčení nohy do stran) zatím neřešíme. 

Běžné převody (jako jsou řemenové nebo klasická modelářská serva s velkým převodem) jsme rovnou vyřadili. Mají velké tření, vůle a při dopadu by se okamžitě zničily. Do užšího výběru postoupil lankový převod (Capstan) a cykloidní převodovka v režimu QDD (Quasi-Direct Drive).

Hlavní zvažované varianty osazení nohy:
1. **Obě převodovky jako Capstan** (kyčel i koleno).
2. **Kombinace:** V kyčli cykloidní QDD a v koleni Capstan.

Zde je jejich objektivní porovnání vzhledem k velikosti, váze, motorům, výrobě a dostupnosti:

## 1. Lankový převod (Capstan drive)
Systém nepoužívá ozubená kola. Síla se přenáší pomocí pevného lanka omotaného kolem hřídele motoru na kladku.

* **Váha a materiály:** Noha vychází extrémně lehká. Samotné kosti tvoří jen duté uhlíkové trubky a sílu přenáší lehké lanko z vlákna Dyneema (pevnější než ocel). Těžké motory schováme do trupu robota, takže noha má skoro nulovou setrvačnost.
* **Motory a páka:** Ideální pro ploché brushless motory (ideální tzv. pancake outrunnery). Protože se noha netočí o 360 stupňů, stačí použít jen výseč kola (sektorovou kladku), což ušetří spoustu místa a váhy.
* **Tlumení dopadu:** Při správném provedení nemá žádnou vůli a skoro žádné tření. Při tvrdém dopadu na zem náraz nic nerozbije – lanko plynule přetlačí motor a ten náraz utlumí elektronicky jako pružina.
* **Výroba a dostupnost:** Hotový capstan převod se **nedá běžně koupit**. Musí se navrhnout na míru. Výroba je ale poměrně levná a dostupná – sektorové kladky a držáky se dají snadno vytisknout na 3D tiskárně z pevného plastu (PCCF nebo Nylon), případně vyfrézujeme na CNC z hliníku. Náročnější je jen ruční napínání lanek při montáži.

## 2. Cykloidní převodovka (QDD)
Místo klasických zubů používá excentrickou vačku a válečky. Spojením s brushless motorem vznikne kompaktní QDD pohon.

* **Váha a materiály:** Je to velmi pevný a uzavřený blok, ale kvůli velkému počtu ložisek a kovových čepů je výrazně těžší než lankový převod.
* **Motory a páka:** Dokáže vytvořit větší převodový poměr na velmi malém prostoru přímo na motoru. Hodí se přímo do kloubu kyčle, kde nevadí její vyšší váha tolik jako v koleni.
* **Tlumení dopadu:** Snese obrovské nárazy a neměla by se vylámat. Má ale větší vnitřní tření než lanko. Při dopadu klade větší odpor a hůře přenáší rychlé rázy zpět do motoru.
* **Výroba a dostupnost:** Komerční cykloidní převodovky jsou **špatně dostupné a dražší**. Při 3D tisku z plastu ale vznikají vůle a tření, takže pro spolehlivý chod je nutná přesná výroba na CNC z kovu, což celkem komplikuje stavbu.

## 3. Planetová převodovka (pro kontext)
* **Váha a materiály:** Malá a poměrně lehká, ale vyžaduje kovová ozubená kola.
* **Tlumení dopadu:** Zuby do sebe narážejí natvrdo. Při skocích a dopadech by mohlo dojít k vylomení zubů. Hodí se proto asi jen na první kloub u těla (osa Z – zatáčení do stran), který při skoku nedostává přímé rány.

# Damaio 4310
Více o tomto pohonu [zde](https://github.com/Stekra88/Jumping-Hexapod/wiki/N%C3%A1vrh-testu-Damaio-J4310-jako-aktu%C3%A1tor)
