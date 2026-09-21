# Dynamika a řízení skoku na dvousetovém testovacím rigu

Tato kapitola dokumentuje fyzikální a softwarovou architekturu, která překládá točivý moment motorů (vstup) na vertikální dynamický skok (výstup). Cílem je dosáhnout extrémního zrychlení nezbytného pro vysoké skoky, přičemž se využívá zrychlení odpovídající násobkům gravitace[cite: 1].

## 1. Vektorová dynamika páru končetin
Pro testování byl navržen dvousetový rig (dvě protilehlé nohy), jelikož izolované testování jedné nohy v pavoučím (sprawling) postoji je fyzikálně nestabilní[cite: 1].
*   **Problém jedné nohy:** Při odrazu tlačí končetina šikmo pod osu těla, což generuje obrovskou boční sílu[cite: 1]. Na vertikální vodicí tyči by tato síla okamžitě vzpříčila lineární ložiska[cite: 1].
*   **Vektorové složení sil:** Z levé strany tlačí noha šikmo doprava a dolů, zatímco pravá noha tlačí šikmo doleva a dolů[cite: 1]. 
*   **Vyrušení horizontálních sil:** Horizontální složky sil v ose Y jsou u páru nohou stejně velké, ale mají opačné znaménko[cite: 1]. Díky tomu se navzájem dokonale matematicky vyruší na nulu[cite: 1].
*   **Sčítání vertikálních sil:** Vertikální složky síly obou nohou v ose Z se naopak sečtou[cite: 1]. Tím vzniká čistý vektor síly, který míří kolmo nahoru a vytlačí robota po vodicí tyči bez vzpříčení ložisek[cite: 1].

## 2. Fyzika odrazu: Od motoru ke skoku
Aby systém dosáhl masivního dynamického skoku, musí motory vygenerovat odpovídající mechanickou práci. 
*   **Dráha odrazu (Countermovement Jump):** Fyzikální práce je definována silou působící po určité dráze ($W = F \cdot s$)[cite: 1]. Z tohoto důvodu skok nezačíná z rovného postoje, ale fází hlubokého pokrčení (Crouch), kdy se tělo přitáhne co nejníže k zemi[cite: 1]. Tím se absolutně maximalizuje dráha akcelerace, po kterou mohou motory dodávat těžišti kinetickou energii[cite: 1].
*   **Cílová akcelerace (3G vs. 6G):** Aby robot o hmotnosti 3 kg vůbec dynamicky vyskočil, potřebuje k odrazu sílu odpovídající minimálně trojnásobku své hmotnosti, tedy 3G (cca 90 N)[cite: 1]. Tato hodnota je však pouze laboratorní minimum[cite: 1]. Pro kompenzaci tření v ložiskách, úbytků napětí v baterii a gravitace je odraz dimenzován na špičkové zrychlení 6G[cite: 1].
*   **Převod síly přes Jacobián:** Cílová vertikální síla na chodidlech je algoritmem neustále přepočítávána na krouticí momenty motorů ($\tau$) pomocí transponované matice Jacobiánu ($\tau = J^T \cdot F$)[cite: 1]. Nejkritičtější zatížení (největší požadovaný moment) vzniká v nejnižším bodě dřepu, jelikož v této poloze tvoří nohy vůči těžišti nejdelší horizontální páku[cite: 1].

## 3. Stavový automat (State Machine) a strategie řízení
Pro uřízení dynamického skoku v reálném čase využívá High-Level Controller takzvaný stavový automat, který přepíná chování Low-Level regulátorů podle aktuální fáze pohybu[cite: 1].
*   **Fáze CROUCH (Dřep):** Po vydání povelu ke skoku se cíl těžiště sníží a algoritmus počká na ustálení zhoupnutí (např. 0,4 sekundy), čímž se připraví maximální dráha pro odraz[cite: 1].
*   **Fáze THRUST (Vymrštění):** Systém vypne virtuální pružinu a do motorů odešle masivní vypočítanou sílu 6G[cite: 1]. Tato fáze trvá pouhé desítky milisekund a je softwarově ukončena (odpojením proudu) ve chvíli, kdy jsou nohy zhruba na 160 až 170 stupních[cite: 1]. Tím je zabráněno kinematické singularitě (ztrátě kontroly nad rovnováhou) a hyper-extenzi, která by zničila mechaniku propnutím nadoraz[cite: 1].
*   **Fáze FLIGHT (Let):** V momentě ztráty kontaktu se zemí chybí nohám opora[cite: 1]. Kdyby zůstal aktivní kartézský výpočet síly pro osu Z, prázdná síla by bleskově vystřelila lehké nohy nad robota[cite: 1]. Během letu se proto kartézské řízení kompletně deaktivuje a nahradí ho tvrdé kloubové řízení (Joint-Space PD), které nohy pevně zafixuje do pavoučí polohy připravené k dopadu[cite: 1].
*   **Fáze STANCE / IMPACT (Stání a absorpce dopadu):** Jakmile senzory detekují kontakt se zemí (nebo trup klesne pod stanovenou výškovou hranici), kloubové řízení okamžitě změkne[cite: 1]. Řízení převezme hlavní kartézský tlumič, který prostřednictvím impedančního řízení absorbuje kinetickou energii pádu a ustálí systém v požadované klidové výšce[cite: 1].