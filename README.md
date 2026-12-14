# newtab
Nová karta

## URL pro nastavení
Nastavení lze otevřít přímo přes cestu `/settings` (např. `/settings` na subdoméně `newtab.bezpecnystroj.cz`).

## Cloudflare Turnstile
Widget je integrovaný v nastavení (záložka **Obecné**) a blokuje rizikové akce (přidání zástupce/složky/import), dokud není uživatel ověřen.

### Co je potřeba nastavit
1. **Site key**: uprav hodnotu `TURNSTILE_SITE_KEY` v `index.html` (veřejný klíč).
2. **Serverové ověření tokenu (doporučeno)**: nastav `TURNSTILE_VERIFY_ENDPOINT` v `index.html` na vlastní endpoint, který na serveru volá:
   - `POST https://challenges.cloudflare.com/turnstile/v0/siteverify`
   - s parametry `secret` (tvůj Turnstile secret key) a `response` (token z klienta).

> Nikdy neukládej `secret key` do frontendu ani do repozitáře.
