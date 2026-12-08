# context.md – obsah kontextu relace (stav k 2026-12-07)

Výpis toho, co mám po kompaktaci v kontextu. Vlastní interní pokyny systému a úplné schémata nástrojů sem nepřepisuji, uvádím jen jejich přehled.

## 1. Prostředí
- Pracovní složka: `C:\Users\Student\Desktop\clvc-landingpage` (není git repozitář)
- Platforma: Windows 11 Pro, shell PowerShell (a Bash)
- Model: Sonnet 5.5 (`claude-sonnet-5-5`), dnešní datum 2026-12-07
- Scratchpad: `C:\Users\Student\AppData\Local\Temp\claude\s\910192447336\scratchpad`
- Paměť: `C:\Users\Student\.claude\projects\C--Users-Student-Desktop-clvc-landingpage\memory\`
- Aplikace: Claude desktop (karta Code), vestavěný Browser pane (u lokálních souborů nepovoluje JS, konzoli ani snímky)
- Python je jen zástupný stub a Node není nainstalován, takže nelze spustit lokální HTTP server

## 2. Shrnutí dosavadní práce
**Cíl:** landing pages pro kurzy ICT Pro ze skoleni-ict.cz.

**Zadání uživatele (v pořadí):**
1. URL kurzu „Claude Code – autonomní agentní vývoj & MCP integrace (CLPRG1)“.
2. Všechny nové výstupy do podsložky `<kód kurzu>-landingpage` ve složce `clvc-landingpage`.
3. Zapsat to do CLAUDE.md.
4. Obsah CLAUDE.md přesunout do `instrukce.md` a na něj odkazovat z `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`.
5. Na každém `index.html` musí být vždy celý text „Obchodní podmínky“ (11 kapitol, vložil ho uživatel).
6. `/context` a `/compact` (lokální příkazy) a nynější žádost o výpis kontextu do `context.md`.

**Hotovo:**
- `clprg1-landingpage/index.html` – stránka kurzu CLPRG1 (hero, terminál mock, pruh s čísly, proč kurz, výstupy, cílová skupina, 16 bloků osnovy, tabulka termínů, cena, FAQ, závěrečná výzva, obchodní podmínky, patička).
- Termíny (Praha a Hybridně, 15 800 Kč bez DPH / 19 118 Kč s DPH): 18.–19. 2. 2027, 13.–14. 5. 2027, 5.–6. 8. 2027.
- Tlačítka „Objednat“ vedou na stránku kurzu. Kontakt: Klára Homolková, +420 775 864 951, klara.homolkova@ictpro.cz.
- Fonty (`fonts/`, 2× woff2) a logo (`assets/ictpro-logotype.svg`) zkopírované z CLVC.
- Obchodní podmínky vložené jako `<section class="legal" id="podminky">` mezi závěrečnou výzvu a patičku v obou stránkách (CLVC i CLPRG1).
- Kanonické zdroje podmínek v kořeni: `obchodni-podminky.fragment.html` a `obchodni-podminky.fragment.css`.
- `instrukce.md` obsahuje všechna pravidla včetně pravidla o obchodních podmínkách. `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` na něj jen odkazují.
- Paměť: `feedback-output-folder.md` + řádek v `MEMORY.md`.

**Neověřeno:** skutečné vykreslení (desktop i mobil) a konzole u CLPRG1 i nové sekce s podmínkami. Ověřena jen struktura (vyváženost značek, 3 odkazy `order`, kotvy `#terminy` a `#osnova`, jedna sekce `#podminky`, přítomnost souborů).

**Otevřené otázky pro uživatele:**
- Má se jmenovat lektor Martin Nuc? Stránka ho uvádí jen u prvního termínu.
- Je v pořádku tvrzení o certifikátu z obecného FAQ?
- Sekci s podmínkami jsem vložil i do CLVC, protože uživatel napsal „vždy“. Pokud ji tam nechce, odeberu ji.

## 3. Struktura složky
```
clvc-landingpage/
  CLAUDE.md, AGENTS.md, GEMINI.md   (jen odkaz na instrukce.md)
  instrukce.md
  index.html                        (CLVC)
  fonts/, assets/
  obchodni-podminky.fragment.html
  obchodni-podminky.fragment.css
  context.md                        (tento soubor)
  clprg1-landingpage/
    index.html, fonts/, assets/
```

## 4. Projektové pokyny (instrukce.md, shrnutí)
- **Výstup:** jediný samostatný `index.html` (HTML + CSS + malý inline JS, bez frameworků), `lang="cs"`, UTF-8. Další soubory jen ve `fonts/` a `assets/`. Každý kurz má vlastní podsložku `<kód>-landingpage` uvnitř `clvc-landingpage/`. Nové výstupy nikdy mimo ni.
- **Postup:** obsah načíst z URL kurzu a nic nevymýšlet. Texty česky, vykání. Ověřit v Browser pane (vykreslení, konzole, mobilní šířka, pak vrátit viewport na desktop). Uživateli shrnout, co je ověřeno a co ne.
- **Pořadí stránky:** hlavička → hero → pruh s čísly → proč kurz → výstupy → pro koho → osnova (`<details>`) → termíny a cena → FAQ → závěrečná výzva → obchodní podmínky → patička.
- **Obchodní podmínky:** povinná, nekrácená a neupravená sekce na každé stránce. Aktualizace nejdřív do fragmentu, potom do všech stránek.
- **Vzhled ICT Pro:** text `#381a0c`, pozadí `#f4f3f2`, žlutá `#ecac00` (hover `#fab90f`), světle žlutá `#fff0cd`, hnědá `#563b2c`, tmavý žlutý text `#8a5f00`. Tlačítka žlutá, velká písmena, ostré rohy. Fonty VAG Rounded (`vag-black`, `vag-bold`), tělo arial. Logo v hlavičce 38 px, odkaz na skoleni-ict.cz. Stránka je označená jako stránka pořadatele ICT Pro s.r.o.
- **Obsah:** žádné vymyšlené ohlasy, počty, slevy ani kapacity. Termíny a ceny v patičce s odkazem na oficiální stránku. „Objednat“ vede na stránku kurzu, dokud uživatel nedodá přímé odkazy (`T=<id>` se neodvozuje). Formulář jen s funkčním cílem pro data.
- **Měření:** inline skript předává `utm_*`, `gclid`, `fbclid` na odkazy `a.order`. Analytiku a trackery jen na pokyn uživatele (se souhlasem s cookies).
- **Technika:** breakpoint ~860 px, `scroll-behavior:smooth`, meta tagy (`title`, `description`, `og:*`), přístupnost (`alt`, kontrast, `<details>`). Stahování souborů z webu ICT Pro jen se svolením.

## 5. Paměť (MEMORY.md)
- [Výstupní složka](feedback-output-folder.md) — nové landing pages do podsložky `<kód>-landingpage` uvnitř clvc-landingpage

## 6. Využití kontextu (poslední `/context`, před kompaktací)
150,8k / 400k tokenů (38 %). Největší položky: zprávy 94,8k, odložené nástroje MCP 89,5k, nástroje systému 21,7k, nástroje MCP 14,2k, systémový prompt 10,1k, dovednosti 7,1k, paměťové soubory 2k.

## 7. Dostupné nástroje (přehled)
- **Přímé:** Agent, AskUserQuestion, Bash, PowerShell, Edit, Read, Write, Glob, Grep, ReportFindings, SearchPlugins, SendUserFile, ShareOnboardingGuide, ScheduleWakeup, Skill, SuggestPluginInstall, SuggestSkills, ToolSearch, Workflow, ListAgents.
- **MCP:** docs (batch, guide, update…), ccd_session, ccd_turn (update_plan, wrap_up), Claude_Browser (navigate, computer, read_page, get_page_text, javascript_tool, resize_window…), terminal, visualize, claude-artifacts (publish/edit/read artefaktů), claude-in-chrome, ccd_* (okno, postranní panel, nastavení, PR, hostitel), scheduled-tasks, mcp-registry a další. Mnohé jsou odložené a před použitím je nutné načíst schéma přes ToolSearch.
- **Agenti:** claude, claude-code-guide, Explore, general-purpose, Plan, statusline-setup, web-fetch.
- **Dovednosti:** anthropic-skills (docx, pdf, pptx, xlsx, docs, deep-research, ICT Pro video balíčky aj.), design:* (accessibility-review, design-critique, ux-copy…), vestavěné (code-review, simplify, ship, loop, schedule, claude-api, run, init, security-review…).
- Servery vyžadující autorizaci přes `/mcp`: Asana, Atlassian, Figma, Intercom, Linear, Notion, Slack (plugin design).

## 8. Další krok
Nic dalšího se nedělá bez pokynu. Doporučení: otevřít oba `index.html` v běžném prohlížeči a zkontrolovat vzhled sekce s obchodními podmínkami (desktop i mobil).
