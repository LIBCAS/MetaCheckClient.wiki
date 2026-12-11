# Konfigurace MetaCheckClient

Stránka popisuje konfiguraci aktuálního klienta verze 1.0.6. Nastavení adresy API a barev je součástí nasazeného klienta; nastavení přihlášení a režimu aplikace poskytuje MetacheckAPI.

# Zachování vlastní konfigurace při aktualizaci

Veškeré úpravy nastavení podporovaných klientskou konfigurací přes REST API je vhodné provádět v externím souboru `metacheck.json`, uloženém mimo adresář nasazovaného klienta a distribuční soubory API, například v `METACHECK_HOME`. MetacheckAPI na něj odkazuje vlastností v `metacheck.cfg`:

```properties
metacheck.client.configPath=./metacheck.json
```

Klient tento soubor nečte přímo z disku; jeho obsah získává po přihlášení přes `GET /api/rest/v1/application/clientConfig`. Při nasazení nové verze zůstává externí soubor zachovaný, takže se vlastní konfigurace nepřepíše distribučními soubory. Nasazovací postup musí ponechat také odkaz v `metacheck.cfg`.

V aktuální verzi klient z této REST konfigurace používá `standaloneApp`. Adresa API a barvy indikátorů se nadále načítají z `assets/shared/globals.js`; jejich přesunutí do `metacheck.json` zatím klient nepodporuje. Vlastní úpravy `globals.js` proto musí nasazovací postup zachovat nebo znovu aplikovat.

# Konfigurační soubor klienta

Zdrojový soubor `src/assets/shared/globals.js` se při sestavení kopíruje do `assets/shared/globals.js`. Načítá se z `index.html` před spuštěním aplikace. V nasazené aplikaci jej lze změnit bez nového sestavení; změny se projeví po obnovení stránky.

```javascript
var METACHECK_GLOBAL = {
  apiUrl: '/api',
  confidenceColors: {
    none: '#444746',
    low: '#d32f2f',
    medium: '#a87900',
    high: '#008a36',
    imported: '#54616f',
    edited: '#1565c0',
  },
};
```

Soubor poskytujte s revalidací cache nebo krátkou dobou platnosti, aby prohlížeče načetly aktuální nastavení instalace.

# API base URL

Klient používá injection token `METACHECK_API_BASE_URL`. Hodnota se skládá při startu aplikace z globální konfigurace v prohlížeči:

```javascript
var METACHECK_GLOBAL = {
  apiUrl: '/api',
};
```

Soubor je načítaný z:

```text
assets/shared/globals.js
```

Klient z hodnoty `apiUrl` odstraní případné koncové lomítko a automaticky přidá `/rest/v1`. Výchozí hodnota je tedy:

```text
/api/rest/v1
```

Pokud `window.METACHECK_GLOBAL.apiUrl` není nastavené, použije se výchozí hodnota `/api`.

Do `apiUrl` zadávejte kořen backendové aplikace bez `/rest/v1`. Ze stejného kořene klient načítá i konfiguraci přihlášení na cestě `/auth/config`.

Příklady:

| `apiUrl` v `globals.js` | Výsledná base URL klienta |
| --- | --- |
| `/api` | `/api/rest/v1` |
| `https://metacheck.example.org/api` | `https://metacheck.example.org/api/rest/v1` |
| `https://metacheck.example.org/metacheck` | `https://metacheck.example.org/metacheck/rest/v1` |

# Barvy důvěryhodnosti a původu hodnot

Volitelný objekt `confidenceColors` mění barvy indikátorů ve formulářích, tabulkách, miniaturách, stromu a legendě.

| Klíč | Výchozí barva | Význam |
| --- | --- | --- |
| `none` | `#444746` | Chybějící skóre nebo neznámý či smíšený původ. |
| `low` | `#d32f2f` | Automatické hodnocení pod 70 %. |
| `medium` | `#a87900` | Automatické hodnocení od 70 % do méně než 90 %. |
| `high` | `#008a36` | Automatické hodnocení od 90 % do 100 %. |
| `imported` | `#54616f` | Importované hodnoty. |
| `edited` | `#1565c0` | Ruční zadání a neuložené úpravy. |

Podporované formáty jsou `#RGB` a `#RRGGBB`. Stačí uvést pouze barvy, které chcete změnit. Vynechané nebo neplatné hodnoty ponechají výchozí barvy; číselné hranice hodnocení a pravidla určení původu se tím nemění.

# Přihlášení přes Keycloak

Klient používá veřejného klienta Keycloaku sdíleného s ProArcem a přihlášení Authorization Code s PKCE S256. Adresu serveru, realm a ID klienta získává z MetacheckAPI; do `globals.js` se tyto údaje ani klientské tajemství nezadávají.

Při výchozím `apiUrl: '/api'` musí být před přihlášením dostupný endpoint:

```text
GET /api/auth/config
```

Příklad odpovědi:

```json
{
  "mode": "keycloak",
  "issuer": "https://sso.example.org/realms/proarc",
  "clientId": "proarcClient"
}
```

Hodnoty určuje konfigurace backendu v `metacheck.cfg`, například:

```properties
keycloak.issuer=https://sso.example.org/realms/proarc
keycloak.clientId=proarcClient
keycloak.trustedIssuers=https://sso.example.org/realms/proarc
keycloak.audience=proarcClient
keycloak.requiredRole=proarc
```

Podrobnosti ověřování tokenů a nastavení backendu popisuje [konfigurace MetacheckAPI](https://github.com/LIBCAS/MetaCheckAPI/wiki/Konfigurace#keycloak).

Na odpovídajícím klientovi v Keycloaku nastavte URL nasazeného frontendu:

| Nastavení | Příklad pro klienta v kořeni domény |
| --- | --- |
| Valid Redirect URIs | `https://metacheck.example.org/*` |
| Valid Post Logout Redirect URIs | `https://metacheck.example.org/` |
| Web Origins | `https://metacheck.example.org` |

Povolené přesměrování musí zahrnovat i detail dávky, protože přihlášení vrací uživatele na otevřenou cestu. Pro lokální vývoj přidejte samostatné hodnoty pro skutečnou adresu vývojového serveru, typicky `http://localhost:4200/*`, `http://localhost:4200/` a origin `http://localhost:4200`.

Produkční frontend i Keycloak vystavujte přes HTTPS. Klient pro issuer připouští HTTP pouze na `localhost` a `127.0.0.1`.

Při spuštění klient ověří SSO relaci. Bez relace zobrazí přihlašovací obrazovku; chráněné stránky a klientskou konfiguraci načítá až po přihlášení. Access a refresh tokeny uchovává v paměti, před chráněnými požadavky obnovuje jejich platnost a hlavičku `Authorization: Bearer ...` posílá pouze na nakonfigurovaný REST základ API. Také miniatury se načítají autentizovanými HTTP požadavky.

Odpověď `401` zruší místní přihlášení; `403` navíc zobrazí nedostatečná oprávnění. Neúspěšné požadavky se automaticky neopakují. Odhlášení používá sdílené SSO odhlášení Keycloaku.

# Vývojová proxy

Lokální vývojový server se spouští příkazem:

```bash
npm run start
```

Skript používá Angular proxy konfiguraci:

```json
{
  "/api": {
    "target": "https://metacheck.inovatika.dev",
    "secure": false,
    "logLevel": "debug",
    "changeOrigin": true
  }
}
```

Lokální volání klienta na `/api/rest/v1/...` se tedy při vývoji přepošlou na:

```text
https://metacheck.inovatika.dev/api/rest/v1/...
```

Pokud má vývoj používat jiný backend, upravuje se `target` v `proxy.conf.json`. `globals.js` může zůstat s hodnotou `/api`.

Stejná proxy přeposílá i `/api/auth/config`. Volba `secure: false` v uvedeném vývojovém souboru vypíná ověření certifikátu cílového backendu; produkční provoz nastavujte na web serveru.

# Produkční reverse proxy

Doporučené produkční nasazení je vystavit klienta i API pod stejnou doménou a API schovat za reverse proxy. Klient potom zůstává nakonfigurovaný na relativní hodnotu:

```javascript
var METACHECK_GLOBAL = {
  apiUrl: '/api',
};
```

Web server musí přeposílat celý prefix `/api/` na kořen backendové aplikace. Zahrnuje to REST požadavky `/api/rest/v1/...` i veřejnou konfiguraci přihlášení `/api/auth/config`. Cesty API se nesmějí přepisovat na klientské `index.html`.

Příklad pro Nginx s HTTPS; cesty k certifikátu a privátnímu klíči nahraďte podle nasazení:

```nginx
server {
  listen 443 ssl;
  server_name metacheck.example.org;

  ssl_certificate /etc/nginx/tls/metacheck.fullchain.pem;
  ssl_certificate_key /etc/nginx/tls/metacheck.key;

  root /var/www/metacheck-client;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;
  }

  location = /assets/shared/globals.js {
    add_header Cache-Control "no-cache";
    try_files $uri =404;
  }

  location /api/ {
    proxy_pass http://127.0.0.1:8080/api/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

Pokud backend běží pod jiným kontextem, nastaví se `proxy_pass` podle skutečného nasazení, například:

```nginx
location /api/ {
  proxy_pass http://127.0.0.1:8080/metacheck/api/;
}
```

Příklad pro Apache:

```apache
RewriteEngine On

ProxyPass /api/ http://127.0.0.1:8080/api/
ProxyPassReverse /api/ http://127.0.0.1:8080/api/

RewriteRule ^/?api(?:/|$) - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ /index.html [L]
```

Příklad Apache patří do konfigurace virtual hostu s aktivními moduly proxy a rewrite. Hlavičku `Authorization` musí proxy předávat backendu. Nastavení HTTPS a hlaviček původního požadavku přizpůsobte tomu, kde se TLS ukončuje; hlavička `X-Forwarded-Proto` má odpovídat veřejnému protokolu klienta.

# Konfigurace MetacheckAPI pro klienta

Klient po úspěšném přihlášení volá:

```text
GET /application/clientConfig
```

Vzhledem k base URL jde při výchozí konfiguraci o:

```text
GET /api/rest/v1/application/clientConfig
```

MetacheckAPI může klientskou konfiguraci načítat ze souboru nastaveného v `metacheck.cfg`:

```properties
metacheck.client.configPath=./metacheck.json
```

Relativní cesta se vyhodnocuje vůči `METACHECK_HOME`.

Název souboru určuje hodnota `metacheck.client.configPath`; zde používáme `metacheck.json`. Pokud instalace používá například `metacheckClient.json`, upravujte soubor, na který skutečně odkazuje konfigurace API.

Soubor musí existovat a být čitelný pro backend. Endpoint vyžaduje platný token a oprávnění. Klient z odpovědi používá přepínač `standaloneApp`:

```json
{
  "standaloneApp": true
}
```

# Režim standaloneApp

`standaloneApp` řídí, zda klient běží jako samostatná aplikace pro zakládání dávek, nebo jako klient napojený na externí systém ProArc.

| Hodnota | Záložka Import | Sloupec ProArc ID |
| --- | --- | --- |
| `true` | zobrazí se | skryje se |
| `false` | skryje se | zobrazí se |

Pro samostatnou aplikaci nastavte v externím souboru `metacheck.json`, na který odkazuje API:

```json
{
  "standaloneApp": true
}
```

Při nepřihlášené relaci klient nastavuje `standaloneApp: false`. Pokud se konfigurace po přihlášení nepodaří načíst, ponechá dosavadní hodnotu; při běžném startu tedy zůstane Import skrytý. Import se zobrazí pouze tehdy, když načtená konfigurace obsahuje `standaloneApp: true`.

Pro nasazení, kde dávky vznikají v ProArcu a uživatel nemá v klientovi zakládat importy, nastavte:

```json
{
  "standaloneApp": false
}
```

Tím se v horní navigaci skryje záložka Import a v přehledu dávek se zobrazí sloupec ProArc ID (`proarcBatchId`).

Přepínač řídí zobrazení rozhraní. Samostatný provoz i provoz s ProArcem používají přihlášení přes Keycloak; oprávnění k operacím kontroluje backend.

# Lokalizace

Klient používá `@ngx-translate/core`.

Překlady jsou uložené v:

```text
src/assets/i18n/cs.json
src/assets/i18n/en.json
```

Výchozí a fallback jazyk je čeština:

```typescript
fallbackLang: 'cs'
lang: 'cs'
```

Soubory lokalizace jsou součástí buildu a nasazují se pod:

```text
assets/i18n/
```

Uživatel může přepnout jazyk mezi češtinou a angličtinou. Volba se ukládá v prohlížeči pod klíčem `metacheck.lang` a při dalším otevření se obnoví.

# Formuláře NDK a MODS

Editor vybírá formulář podle modelu objektu a hierarchie ze struktury dávky. Používá definice ProArcu pro pravidla RDA a AACR; pravidla načítá z `recordInfo/descriptionStandard`, výchozí jsou RDA. Seznam polí editoru se nenastavuje v `globals.js` ani přepínačem `standaloneApp`.

Při `npm run build` a při spuštění `npm run watch` se importují aktuální definice a překlady z větve `master` repozitáře `proarc/proarc-client`. Sestavovací prostředí potřebuje přístup na `api.github.com` a `raw.githubusercontent.com`; při chybě stažení nebo validace se sestavení zastaví. Za běhu klient používá sestavené definice.

Backend ukládá a ověřuje MODS XML. Jeho vlastnost `metacheck.elements.page` určuje pole pro hodnocení důvěryhodnosti stran, nikoli seznam editovatelných polí formuláře.

# Stav dávky

Klient pracuje se stavy:

```text
EMPTY
PLANNED
GENERATING
GENERATED
EDITING
EDITED
STOPPED
FAILED
```

Detail dávky lze otevřít pouze pro editovatelné stavy:

```text
GENERATED
EDITING
EDITED
```

Pro ostatní stavy klient zobrazí uživatelskou hlášku a detail neotevře.

# Souborová a obrazová data

Klient nezná přímo cesty k obrazům ani ALTO souborům. Vše získává přes MetacheckAPI:

```text
GET /object/image
GET /object/alto
```

Přípony a fyzické umístění souborů proto zůstávají v konfiguraci backendu:

```properties
file.imageExtension=.full.jpg
file.previewExtension=.preview.jpg
file.thumbnailExtension=.thumb.jpg
file.altoExtension=.xml
file.ocrExtension=.txt
```

# Web server

Protože jde o single page aplikaci, web server musí přesměrovat neexistující routy na `index.html`.

Typické routy klienta:

```text
/
/batches
/batches/{batchId}
/import
```

Bez rewrite pravidla přestane fungovat přímé otevření detailu dávky nebo refresh prohlížeče na vnořené route.

# CORS

Pokud klient a MetacheckAPI běží na rozdílných originech, musí backend povolit CORS pro origin klienta, použité HTTP metody a hlavičky včetně `Authorization` a `Content-Type`. Dostupný musí být i veřejný endpoint `/auth/config`; nastavení Web Origins v Keycloaku se vztahuje na komunikaci s Keycloakem a nenahrazuje CORS MetacheckAPI.

Klient posílá API bearer token, bez přenosu cookies přes `withCredentials`. Nasazení klienta a API pod stejným originem přes reverse proxy omezuje potřebu CORS mezi nimi.
