# Handoff — stav práce na recpic.cz

Zápis k 26. 12. 2026. Slouží k navázání na jiném počítači nebo v nové session.
Čte to člověk i AI agent — proto jsou tu i příkazy k ověření.

---

## 1. Kde to stojí

Web běží na `https://recpic.cz` (Vercel, nasazuje se automaticky z větve `main`).
Je to statický web: HTML + CSS + JS, bez build kroku a bez šablon.

**Indexace je v pořádku.** Všech 6 URL ze sitemapy je zaindexovaných. V Search
Console zbývá 16 položek pod „Neindexováno", ale ani jedna není závada — 13 je
dokumentace správně fungujících přesměrování, 1 je sitemapa a 2 jsou vyřešené
historické záznamy. Viz §7.

---

## 2. Rozpracováno — tři nové landing pages

Zadání je v `recpic-seo-podklady.md` v kořeni repa. Shrnutí:

| Stránka | URL | Cena | Stav |
|---|---|---|---|
| Reklamní a promo video | `/reklamni-video/` | 50–250 tis. | **texty napsané, čekají na schválení** |
| Firemní video | `/firemni-video/` | 35–100 tis. | nezačato |
| Videa z akcí | `/videa-z-akci/` | 20–80 tis. | nezačato |

Návrh textů první stránky je v `recpic-texty-reklamni-video.md`.

**Postup podle zadání je závazný:**

1. Schválit styl textů první stránky
2. Teprve pak psát zbylé dvě
3. Nic nenasazovat na živý web bez výslovného souhlasu majitele

### Co blokuje dokončení

- [ ] **Doba výroby reklamního videa** — FAQ se na ni ptá, zadání ji neuvádí.
      Nevymýšlet, zeptat se majitele.
- [ ] **Odkazy na videa** k ukázkám (Maxulen TV ad, Korean Cosmetics Notino,
      Provexin NutraQ — všechny ověřeny v portfoliu, odkazy chybí).
- [ ] **Schválení stylu** textů majitelem.

---

## 3. Hotovo v této session

**Zacommitováno:**

- `39f23c5` — BreadcrumbList na `/o-nas/`, `/proc-video/`, `/ai-video/`

**V pracovní kopii, necommitnuto:**

- `index.html` + `styles.css` — nová sekce **„Co pro vás natočíme"** se třemi
  klikatelnými kartami, umístěná nad sekcí procesu. Používá existující
  komponentu `.service-card`, přidává `a.service-card` a `:focus-visible`.

**Dříve v session (už na produkci):**

- Poster framy pro hero video + cache hlavičky (`13567af`)
- Předrenderované karty portfolia — vrátilo `/portfolio/` do indexu
- Přesměrování `/contact/` a `/services/`
- Oprava čísla popisného `2359` → `2356` na kontaktu
- Oprava H1 na homepage: „které" → „která"

---

## 4. ⚠️ Past: nenasazovat předčasně

Sekce „Co pro vás natočíme" odkazuje na tři stránky, které **neexistují**:

```
/reklamni-video/   404
/firemni-video/    404
/videa-z-akci/     404
```

**Push do `main` znamená automatické nasazení na recpic.cz.** Dokud ty stránky
nestojí, znamenalo by to tři mrtvé odkazy na úvodní stránce.

Je to přesně ta chyba, kvůli které byla smazána větev `sluzby`. Rozpracovanou
sekci proto držet na vlastní větvi, ne na `main`.

Ověření před nasazením:

```bash
for p in reklamni-video firemni-video videa-z-akci; do
  printf "  /%-16s " "$p/"
  curl -s -o /dev/null -m 10 -w "%{http_code}\n" "http://127.0.0.1:8000/$p/"
done
```

---

## 5. Rozhodnutí, která padla (a proč)

**Ploché URL, ne `/sluzby/*`.** Stránky budou `/reklamni-video/`, ne
`/sluzby/reklamni-video/`. Důvody: nevyžaduje rozcestník, který by jinak na
Vercelu vracel 404; mělčí relativní cesty (`../` místo `../../`), což je na webu
bez šablon častý zdroj rozbitého CSS; kratší adresy pro posílání v mailu.
A hub `/sluzby/` by konkuroval homepage na výrazu „videoprodukce Praha“.

**Menu a URL spolu nesouvisí.** V navigaci může být rozbalovací „Naše služby ▾“
i při plochých adresách. Majitel zvolil odkazy v hlavní navigaci.

**Větev `sluzby` smazána** (lokálně i na GitHubu, včetně stashe). Obsahovala
stránku pod špatnou URL a dropdown se čtyřmi mrtvými odkazy. Záloha textu té
stránky byla ve scratchpadu — ten je dočasný, takže pravděpodobně už neexistuje.
Trvalá cesta zpět: commit `72d2a30` (v reflogu ~30 dní).

**Smazané VAriant.com stránky nechat 404.** Byly to designové drafty, které
neměly být veřejné. Přesměrovat je na homepage by byl soft-404 vzor, který
Google penalizuje. Vypadnou z indexu samy.

---

## 6. Vlastnosti webu, které překvapí

**Navigace je zkopírovaná v každém HTML souboru.** Není šablonování. Změna menu
= editace 6 souborů:

```bash
grep -rln 'class="main-nav"' --include="*.html" .
```

**`kontakt/index.html` nemá hlavní navigaci vůbec** a nenačítá `styles.css` —
má vlastní `<style>` blok s vlastními `:root` proměnnými. Je postavený jinak než
zbytek webu.

**`styles.css:1966` dává každému `<main>` dvousloupcový grid** kvůli layoutu
kontaktu. Nová stránka s `<main>` se rozsype, pokud to nepřebije.

**Portfolio má předrenderované karty.** Po změně v `assets/portfolio/` spustit:

```bash
python3 execution/build_portfolio_static.py
```

Bez toho se nové projekty neobjeví Googlu (JS je dorenderuje jen v prohlížeči).

**CZ/EN přepínač v hlavičce nefunguje** — složka `/en/` neexistuje.

**Kontaktní formulář** posílá přes Web3Forms. Má dropdown „Typ videa“
(vlastní komponenta, ne `<select>`) a instrumentaci pro GA4, která je zatím
nečinná — žádný analytický tag na webu není. Jméno, e-mail ani zpráva se do
analytiky neposílají.

---

## 7. Jak číst Search Console

Většina řádků pod „Neindexováno“ **nejsou chyby**:

| Řádek | Význam | Akce |
|---|---|---|
| Stránka s přesměrováním (13) | staré URL korektně přesměrovávají | žádná, nikdy nezmizí |
| Procházeno – neindexováno (1) | je to `sitemap.xml` | žádná, tak to má být |
| Alternativní s kanonickou (1) | `www` varianta správně odkazuje | žádná |
| Nenalezeno 404 (1) | historický záznam, ověřeno 12. 12. | žádná |
| Chyba přesměrování (1) | ověření spuštěno 19. 12. | čeká na výsledek |

**Na řádek „Stránka s přesměrováním“ nikdy nepouštět „Ověřit opravu“.** Validace
kontroluje, jestli URL přestalo přesměrovávat — nepřestalo a nemá. Vždy selže.

Smysluplná metrika není počet „neindexováno“, ale: *jsou všechny URL ze sitemapy
zaindexované?* Ano, 6 ze 6.

---

## 8. Co dál, v pořadí

1. **Majitel projde texty** v `recpic-texty-reklamni-video.md` a schválí styl
2. **Doplnit dobu výroby** a odkazy na videa
3. **Postavit `/reklamni-video/`** podle schválených textů
4. **Napsat a postavit** `/firemni-video/` a `/videa-z-akci/`
5. **Přidat do navigace** (6 souborů) a do `sitemap.xml`
6. **Ověřit, že všechny odkazy žijí**, pak teprve nasadit
7. Otevřené z dřívějška: oprava ceny na homepage (je na **3 místech** —
   viditelný text, FAQPage schema a `priceRange` v LocalBusiness; musí se
   změnit naráz), `problem-bg.jpg` (1,36 MB) se načítá eagerly

---

## 9. Soubory a kde jsou

**V repu:**

| Soubor | Co |
|---|---|
| `recpic-seo-podklady.md` | zadání od majitele — výzkum, osnovy, rozhodnutí |
| `recpic-texty-reklamni-video.md` | návrh textů první stránky |
| `HANDOFF.md` | tento soubor |
| `execution/build_portfolio_static.py` | generátor karet portfolia |
| `execution/build_hero_media.py` | generátor poster framů |

**Mimo repo** — na externím disku, **negitováno**, na jiném počítači nebude:

```
/Volumes/2TB_RECPIC/--Calud_code--/MD_google_Rules_/web-standards.md
```

Obecný standard pro stavbu webů kompatibilních s Googlem (20 sekcí, ověřovací
skript). Vznikl z chyb nalezených na tomhle webu. Pro nové stránky se hodí jako
kontrolní seznam — pokud k němu nemáš přístup, není kritický, ale je užitečný.

**Ostatní větve v repu** (`RECPIC02`, `seo-speed-aio-optimization-…`) nebyly
v této session prověřeny. Možná mrtvé.

---

## 10. Rozjetí na jiném počítači

```bash
git clone git@github.com:cyberucho-369/RECPICWEB_01.git
cd RECPICWEB_01
python3 -m http.server 8000 --bind 127.0.0.1
# http://127.0.0.1:8000/
```

Potřebné nástroje: `python3`, `ffmpeg` a `ffprobe` (pro generátory médií),
`node` (volitelně, pro kontrolu syntaxe JS).

Rychlá kontrola zdraví webu:

```bash
curl -s https://recpic.cz/sitemap.xml | grep -oE '<loc>[^<]+' | sed 's/<loc>//' | \
  while read u; do printf "  %-44s " "$u"; curl -s -o /dev/null -L -m 15 \
  -w "%{num_redirects} hop %{http_code}\n" "$u"; done
```

Všechny řádky musí být `0 hop 200`.
