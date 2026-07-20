# MetaCheckClient 1.0.3

Poslední stabilní dokumentovaná verze klienta.

# Obsah verze

* Angular klient pro MetacheckAPI,
* přehled a filtrování dávek,
* import dávky z adresářové struktury backendu,
* načítání dostupných enginů,
* detail dávky s přehledem objektů,
* zobrazení obrazového náhledu a miniatur,
* editace metadat objektu,
* uložení metadat přes MetacheckAPI,
* zastavení a restart dávky,
* česká a anglická lokalizace,
* dokumentace napojení klienta na MetacheckAPI.

# Provozní závislosti

* MetacheckAPI s endpointy `/rest/v1`,
* dostupné obrazové a ALTO soubory na backendu,
* web server se SPA rewrite pravidly.

# Známé poznámky

* API base URL je v aktuálním kódu nastavená staticky přes `METACHECK_API_BASE_URL`.
* Vybraný engine v importním formuláři se zatím neposílá do `POST /batch`.
