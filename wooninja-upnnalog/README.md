# WooNinja - UPN Nalog

**Verzija:** 4.0.1  
**Avtor:** [Humanfrog d.o.o.](https://wooninja.si)

## Opis

Samodejno generiranje UPN placilnih nalogov za WooCommerce narocila. Vticnik podpira QR kodo in PDF generiranje za enostavno placevanje, poleg klasicnega UPN obrazca pa omogoca tudi integracijo z uPay.

## Zahteve

- WordPress 5.6+
- WooCommerce 5.0+
- PHP 7.4+
- [Composer](https://getcomposer.org/) (pri pripravi arhiva iz repozitorija)

Testirano do WordPress 7.0 in WooCommerce 10.7.

## Namestitev

### Iz repozitorija (priporoceno)

Odvisnosti niso v git repozitoriju (`vendor/` je v `.gitignore`), zato jih je treba namestiti pred pakiranjem:

```bash
cd wooninja-upnnalog
composer install --no-dev --optimize-autoloader
cd ..
zip -r wooninja-upnnalog.zip wooninja-upnnalog
```

Arhiv nato nalozite preko **Vticniki > Dodaj novega > Nalozi vticnik** ali neposredno preko FTP/SFTP v `wp-content/plugins/`.

**Opomba:** arhiv z `vendor/` je velik (~20 MB). Ce nalaganje preko WP administracije ne uspe, povecajte streznisko omejitev (`upload_max_filesize`, `post_max_size`, `client_max_body_size`) ali arhiv nalogite preko FTP/SFTP.

### Po aktivaciji

1. Odprite **WP Admin > UPN**.
2. Izberite nacin delovanja: klasicni UPN ali uPay.
3. Vnesite podatke podjetja in TRR (ali uPay API podatke).
4. Po zelji dodajte dodatne bancne racune in jih povezite z posameznimi produkti.

## Nastavitve

Nastavitve so dostopne v **WP Admin > UPN**:

- **UPN podatki** — ime podjetja, naslov, BIC, TRR
- **uPay podatki** — testni ali produkcijski Client ID, secret in SellPoint ID
- **Bancni racuni** — custom post type za upravljanje vec TRR-jev
- **Izbira TRR na produktu** — uporaba specificnega racuna, ko je v kosarici en izdelek
- **Splošne nastavitve** — brisanje PDF/QR ob zakljucenem ali preklicanem narocilu, prikaz UPN v emailu, avtomatsko spreminjanje statusa (uPay)

## Licenca

Ta vticnik je licenciran pod licenco GPLv2 ali novejso.  
Podrobnosti: [https://www.gnu.org/licenses/gpl-2.0.html](https://www.gnu.org/licenses/gpl-2.0.html)

## Zavrnitev odgovornosti

Ta vticnik je na voljo "tak kot je", brez kakrsnihkoli garancij, izrecnih ali implicitnih. Humanfrog d.o.o. ne prevzema odgovornosti za morebitne napake, tezave ali skodo, ki bi nastala z uporabo tega vticnika. Uradna podpora, vzdrzevanje ali posodobitve niso zagotovljene. Uporabljate ga na lastno odgovornost.

## Spremembe

### 4.0.1
- Odstranjena legacy licencna koda, ki je povzrocala crash v WP adminu
- Posodobljen README (namestitev, nastavitve)

### 4.0.0
- Odprtokodna izdaja (open source)
- Odstranjeno komercialno licenciranje (EDD) in povezana legacy koda
- Varnostne izboljsave in ciscenje kode
- Posodobljeno na WordPress coding standards

### 1.4
- Changes to QR code generation

### 1.3.5
- uPay integration

### 1.3.4
- Create shortcode UPN link for Email

### 1.3.3
- PHP 8.0 compatibility

### 1.3.2
- Fixed Sklic

### 1.3.1
- Bug with post code

### 1.3.0
- Added option to delete PDF and QR codes on status change

### 1.2.3
- Removed # from Namen due to Abanka bug

### 1.2.1
- Font fix

### 1.2.0
- Added QR code

### 1.1.8
- Error with update

### 1.1.7
- Changed the name due to licencing engine issues with slovenian chars

### 1.1.6
- Updated admin notices

### 1.1.5
- Validity check

### 1.1.3
- Canceled indexing

### 1.1.2
- Modified download text in email template, download link only sent when order is on hold

### 1.1.1
- Updated output on UPN from račun to predračun

### 1.1.0
- Added download folder by default

### 1.0.9
- Updated licensing

### 1.0.8
- Updated icon for download and cursor pointer for download

### 1.0.7
- Removed cached path for plugin to work properly

### 1.0.6
- Hotfix

### 1.0.5
- Dodan pdf generation, pdf na voljo za prenos po nakupu na zahvalni strani ali v emailu.

### 1.0.4
- Zamenjava povezave iz optininja.com v wooninja.si

### 1.0.3
- Sprememba imena modula v UPN Nalog - položnica - Woocommerce.

### 1.0.2
- Obvestilo o statusu licence

### 1.0.1
- Odstranjene ikone iz modula

### 1.0
- Prva verzija
