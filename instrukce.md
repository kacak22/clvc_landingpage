# instrukce.md – vstupní stránky (landing pages) pro školení ICT Pro

Pokyny pro tvorbu marketingových vstupních stránek pro školení z www.skoleni-ict.cz. Vznikly při tvorbě stránky pro kurz CLVC (Claude AI – vibe coding).

## Výstup
- **Jeden samostatný soubor `index.html`** (HTML + CSS + malý inline JS, bez frameworků a bez buildu). Jazyk `cs`, UTF-8.
- Stránka se nahrává na hosting jako statická. Další soubory jen v `fonts/` a `assets/`.
- Každé nové školení má vlastní podsložku pojmenovanou kódem kurzu, uvnitř složky `clvc-landingpage/` (např. `clvc-landingpage/clprg1-landingpage/`), s vlastním `index.html`, `fonts/` a `assets/`. Nové výstupy nikdy neukládejte mimo tuto složku. Fonty a logo zkopírujte z `clvc-landingpage/fonts` a `clvc-landingpage/assets`.

## Postup
1. **Obsah načtěte z URL kurzu** (zadá uživatel). Nic si nevymýšlejte. Potřebujete: název a kód, délku, cenu (bez DPH i s DPH), formy výuky, termíny a místa, anotaci, „Toto školení vám pomůže“, cílovou skupinu, předpoklady, osnovu, certifikát, lektory, kontakty. Pokud to jde, ověřte údaje přímo na stránce kurzu v prohlížeči. Extrakt přes agenta je parafráze.
2. Napište stránku. Texty česky, tykání ne, vykání ano, věcně a bez nafouknutých slibů.
3. **Ověřte v Browser pane** (`file:///…/index.html`): vykreslení, konzole bez chyb, mobilní šířka (preset `mobile`). Po testu vraťte viewport na `desktop`.
4. Shrňte uživateli, co je ověřeno a co ne.

## Struktura stránky (osvědčené pořadí)
Hlavička s logem a tlačítkem „Vybrat termín“ → hero (nadpis, podnadpis, 2 CTA, fakta) → pruh s čísly → proč kurz → konkrétní výstupy → pro koho (+ předpoklady) → osnova v rozbalovacích blocích (`<details>`) → termíny (tabulka) a cena → časté dotazy → závěrečná výzva s kontaktem → patička (pořadatel, odkaz na oficiální stránku kurzu).

## Obchodní podmínky (povinné na každé stránce)
- Každý `index.html` musí obsahovat celý text obchodních podmínek ICT Pro jako sekci `<section class="legal" id="podminky">` **mezi závěrečnou výzvou a patičkou**. Text neupravujte ani nekraťte.
- Zdroj: `obchodni-podminky.fragment.html` (HTML sekce) a `obchodni-podminky.fragment.css` (styly, vložit před `</style>`) v kořeni `clvc-landingpage/`. Při nové stránce je vložte beze změny; aktualizovaný text od uživatele nejdřív uložte do fragmentu a pak ho promítněte do všech stránek.

## Vzhled: shodný s webem ICT Pro
- Barvy (z `style.css` webu): text `#381a0c`, pozadí `#f4f3f2`, žlutá `#ecac00` (hover `#fab90f`), světle žlutá `#fff0cd`, hnědá `#563b2c`, tmavé plochy `#381a0c`. Žlutý text na světlém pozadí je nečitelný, použijte tmavší `#8a5f00` nebo hnědou.
- Tlačítka: žlutá, hnědý text, velká písmena, **ostré rohy** (radius 0).
- Fonty: **VAG Rounded** pro nadpisy a tlačítka (`vag-black`, `vag-bold`), tělo textu `arial, helvetica, sans-serif`. Soubory `fonts/vag-rounded-ce-black.woff2` a `fonts/vag-rounded-ce-bold.woff2` jsou ve složce projektu. Hotlink z webu ICT Pro nefunguje (server neposílá CORS hlavičku).
- Logo: `assets/ictpro-logotype.svg` (barvy `#3f1b00`, `#fbba00`), v hlavičce výška 38 px, odkaz na https://www.skoleni-ict.cz/.
- Logo, barvy a fonty patří ICT Pro. Stránku vždy označte jako stránku pořadatele ICT Pro s.r.o.

## Obsahová pravidla
- **Žádné vymyšlené ohlasy, hodnocení, počty účastníků, slevy ani omezené kapacity**, které nejsou na stránce kurzu. Ohlasy z webu lze převzít jen doslova a s uvedením zdroje.
- Ceny a termíny v patičce odkažte na oficiální stránku („Termíny a ceny se mohou měnit“).
- Tlačítka „Objednat“ vedou na stránku kurzu, dokud uživatel nedodá přímé objednávkové odkazy na termíny (na webu jsou ve tvaru s parametrem `T=<id>`, bez dodaných odkazů je neodvozujte).
- Formulář na sběr kontaktů přidávejte jen s funkčním cílem pro data (CRM, e-mailing). Jinak nepřidávat prázdný formulář.

## Měření kampaní
- Malý inline skript předává `utm_*`, `gclid` a `fbclid` z URL stránky na odkazy s třídou `order`. Zachovejte ho.
- Pokud uživatel dodá analytický kód (GA4, Meta Pixel), vložte ho do `<head>` a nezapomeňte na souhlas s cookies. Bez souhlasu uživatele žádné trackery nepřidávat.

## Technické zásady
- Responzivní (breakpoint kolem 860 px), `scroll-behavior:smooth`, kotvy `#terminy` a `#osnova`.
- Přístupnost: sémantické značky, `alt` u loga, dostatečný kontrast, rozbalovací bloky přes `<details>`.
- Meta tagy: `title`, `description`, `og:title`, `og:description`.
- Stahování souborů z webu ICT Pro (fonty, logo) provádějte jen se svolením uživatele.
