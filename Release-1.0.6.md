# MetaCheckClient 1.0.6

Verze 1.0.6 rozšiřuje kontrolu a editaci metadat o formuláře MODS podle modelů ProArcu, práci se stromovou strukturou dokumentu a přihlášení přes Keycloak. Současně sjednocuje vzhled aplikace a zpřehledňuje informace o zpracování dávek a původu metadat.

Popis zachycuje aktuální stav klienta s verzí 1.0.6 ve větvi `main` k 11. 12. 2026, včetně úprav navazujících na zvýšení verze ze 7. 12. 2026. Níže jsou uvedeny změny oproti verzi 1.0.5.

# Obsah verze

## Editace metadat MODS

* Formuláře NDK převzaté z ProArcu pro pravidla RDA a AACR; výběr formuláře podle modelu objektu a hierarchie dokumentu.
* Podpora stran, monografií, vícedílných monografií, periodik, článků, kapitol, příloh, map a dalších podporovaných modelů.
* Přepínání mezi zjednodušeným formulářem, úplným formulářem u objektů mimo strany a přímou editací XML.
* Editace vnořených a opakovaných elementů, číselníky, nápovědy a kontrola povinných polí v použitých částech formuláře.
* Zachování neznámých elementů, atributů a rozšíření MODS při práci ve formuláři.

## Struktura dokumentu a hromadné úpravy

* Stromový pohled na hierarchii objektů vedle seznamu a miniatur.
* Přidávání, přesouvání a mazání prvků struktury v mezích pravidel poskytovaných API, včetně přesunu více vybraných prvků.
* Načítání stran příslušejících vybranému objektu.
* Rozšířené hromadné úpravy stran: typ strany, pořadí, číslování s prefixem a suffixem, krok číslování, závorky, střídání levé a pravé strany a označení reprezentativní strany.
* Hromadné nastavení názvu, podnázvu, čísla a názvu části u více objektů stejného modelu.
* Zobrazení neuložených změn a omezení souběžných operací při ukládání metadat nebo struktury.

## Obrazové náhledy a důvěryhodnost

* Zobrazení zdrojové strany nebo vyznačené oblasti obrazu pro metadata, ke kterým API poskytuje zdrojové podklady.
* Ovládání přiblížení a přizpůsobení obrazového náhledu šířce nebo výšce dostupné plochy.
* Sjednocené indikátory důvěryhodnosti a původu hodnot ve formulářích, tabulkách, miniaturách a stromu, doplněné legendou.
* Možnost upravit barvy indikátorů pro konkrétní instalaci v `assets/shared/globals.js` bez nového sestavení aplikace.

## Přihlášení a práce s dávkami

* Přihlášení přes Keycloak se sdíleným SSO klientem ProArcu, zobrazení uživatelského profilu a odhlášení.
* Automatická obnova tokenů a autentizované načítání chráněných dat i obrazových náhledů.
* Zobrazení použitého enginu a aktuálního kroku zpracování v přehledu dávek.
* Obnovení zpracování neúspěšných a zastavených dávek.
* Dokončení editace dávky s potvrzením a možnost stažení dávky.
* Lokalizované popisy enginů v importním formuláři a sjednocený vzhled ovládacích prvků.

# Provozní závislosti

* Odpovídající verze MetacheckAPI s podporou metadat MODS, struktury dávky, hromadných úprav, dokončení a stažení dávky.
* Keycloak a správně nastavený veřejný klient ProArcu; konfigurace přihlášení se načítá z `<apiUrl>/auth/config`.
* Dostupné obrazové soubory na backendu a web server se SPA rewrite pravidly.
* Při sestavení přes `npm run build` nebo spuštění `npm run watch` přístup na GitHub pro import definic formulářů a překladů z `proarc/proarc-client`.

# Poznámky k nasazení

* Adresa API se nastavuje přes `METACHECK_GLOBAL.apiUrl` v `assets/shared/globals.js`.
* Pro adresu klienta je nutné v Keycloaku povolit odpovídající přesměrování po přihlášení i odhlášení a Web Origins. Produkční nasazení používá HTTPS.
* Import formulářů při sestavení načítá aktuální definice z větve `master` ProArcu. Při chybě stažení nebo validace se sestavení zastaví.
* Formuláře se zobrazují pro podporované modely a hierarchie; u nepodporované kombinace klient oznámí chybějící formulář. Výsledné XML při uložení ověřuje API podle MODS 3.8.
