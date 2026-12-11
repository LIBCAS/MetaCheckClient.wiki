# MetaCheckClient 1.0.5

Verze 1.0.5 zrychluje opravy metadat stran pomocí hromadných úprav, umožňuje připnout obrazový náhled a výslovně vymazat hodnotu pole. Doplňuje také rozlišení důvěryhodnosti hodnot a volitelné automatické obnovování přehledu dávek.

Vydání je v historii repozitáře označeno commitem `9c3261b` ze dne 21. 9. 2026. Níže jsou uvedeny změny oproti verzi 1.0.3; samostatné vydání [1.0.4](Release-1.0.4) není v dostupné historii doloženo.

# Obsah verze

## Hromadné úpravy stran

* Výběr více objektů v seznamu i miniaturách pomocí `Ctrl` / `Cmd` a výběr souvislého rozsahu pomocí `Shift`.
* Při výběru více stran se zobrazí formulář hromadné editace s počtem vybraných stran.
* Hromadné nastavení typu strany, pořadí od zadané hodnoty, pozice strany a označení běžné nebo reprezentativní strany.
* Číslování arabskými či římskými číslicemi nebo písmeny, s volbou počáteční hodnoty a kroku, prefixu, suffixu a hranatých závorek. Formulář zobrazuje příklad výsledného číslování.
* Automatické střídání levé a pravé strany v obou směrech.
* Hromadná změna odesílá pouze vyplněná pole; ostatní hodnoty ponechává beze změny. Po uložení se seznam objektů obnoví.

## Editace metadat a reprezentativní strana

* Možnost výslovně vymazat hodnotu pole pomocí tlačítka pro prázdnou hodnotu nebo smazáním obsahu vstupu. Klient odesílá `edited: true` a `editedValue: null`.
* Rozlišení upravené hodnoty od původní hodnoty pomocí příznaku `edited`, včetně ručně vyprázdněného pole.
* Volba `genre` s hodnotami `page` a `reprePage`, její zobrazení v seznamu a zvýraznění reprezentativní strany v seznamu i miniaturách.

## Obrazový náhled a důvěryhodnost

* Připnutí aktuálního obrazu: při výběru jiného objektu zůstává připnutý náhled zobrazený. Po odepnutí se zobrazí obraz aktuálně vybraného objektu, pokud je dostupný.
* Upravené barevné rozlišení důvěryhodnosti objektů a jednotlivých metadat, včetně hodnot bez skóre, generovaných hodnot a ručních úprav.
* Rozdělení běžného skóre do pásem pod 70 %, od 70 % do méně než 90 % a od 90 % do 100 %.
* Nápověda s legendou barev v seznamu objektů, detailu metadat a pohledu miniatur.

## Přehled dávek

* Volitelné automatické obnovování přehledu v intervalu 5 sekund.
* Automatické obnovování je při otevření přehledu vypnuté; uživatel ho zapíná zaškrtávacím polem. Pokud právě probíhá načítání, další automatické obnovení se přeskočí.
* Doplněné české a anglické texty pro nové ovládací prvky a nápovědy.

# Provozní závislosti

* MetacheckAPI s endpointy `/rest/v1` a podporou hromadného ukládání přes `POST /rest/v1/object/metadata/bulk`.
* API podporující příznak `edited`, prázdnou upravenou hodnotu `editedValue: null` a pole `genre` s hodnotou `reprePage`.
* Dostupné obrazové soubory na backendu a web server se SPA rewrite pravidly.

# Poznámky k použití

* Hromadný editor v této verzi slouží k úpravám stran; otevře se při výběru alespoň dvou stran.
* Nevyplněné pole hromadného formuláře znamená ponechání původní hodnoty. Výslovné vymazání hodnoty je dostupné v editoru jednotlivého objektu.
* Pořadí a číslování se při hromadné úpravě přiděluje podle pořadí vybraných stran v seznamu objektů.
* Ovládání aplikace zůstává dostupné v češtině i angličtině.
