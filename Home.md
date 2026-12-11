# Novinky

Stabilní release:

* [MetaCheckClient 1.0.6](Release-1.0.6)

# MetaCheckClient

MetaCheckClient je webová klientská část aplikace Metacheck. Slouží k importu, přehledu a kontrole digitalizačních dávek zpracovávaných přes MetacheckAPI. Umožňuje sledovat stav dávky, otevřít detail objektu, porovnávat původní a editovaná metadata, upravovat hodnoty vybraných polí a pracovat s obrazovými náhledy a ALTO XML vystavenými backendem.

# Hlavní funkce

* import nové dávky z adresářové struktury vystavené MetacheckAPI,
* výběr z dostupných zpracovávacích enginů,
* přehled dávek s filtrováním, řazením a stránkováním,
* zastavení a restart zpracování dávky,
* otevření editovatelných dávek ve stavech `GENERATED`, `EDITING` a `EDITED`,
* přehled objektů v dávce včetně modelu, jistoty a základních polí stránky,
* zobrazení obrazového náhledu a miniatur,
* editace metadat objektu a uložení změn přes MetacheckAPI,
* lokalizace rozhraní do češtiny a angličtiny,

# Rychlá navigace

| Stránka | Obsah |
| --- | --- |
| [Instalace](Instalace) | Požadavky, build Angular aplikace a nasazení statických souborů. |
| [Konfigurace](Konfigurace) | API base URL, web server, lokalizace a konfigurace MetacheckAPI pro klienta. |
| [Napojení na MetacheckAPI](Napojeni-na-MetacheckAPI) | Endpointy používané klientem a provozní závislosti. |

# Technologie

| Oblast | Použito |
| --- | --- |
| Runtime | Webový prohlížeč |
| Framework | Angular 21 |
| UI | Angular Material, angular-split |
| Build | npm, Angular CLI |
| Lokalizace | `@ngx-translate/core` |
| Backend | MetacheckAPI REST API |

# Základní URL

Příklad standardního nasazení klienta a API:

```text
https://metacheck.example.org/
https://metacheck.example.org/api/rest/v1/application
```

V produkci je doporučené schovat MetacheckAPI za reverzní proxy a v klientovi používat relativní nebo stabilní veřejnou API adresu.
