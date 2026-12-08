# CLAUDE.md

Veškeré pokyny pro tento projekt jsou v souboru [instrukce.md](instrukce.md).

@instrukce.md

## Git a GitHub – ověřený postup

- Vzdálený repozitář: `origin` = https://github.com/kacak22/clvc_landingpage.git, větev `main`. Pracuje se pod účtem `kacak22`.
- Pouze HTTPS. Žádné tokeny (PAT) a žádný Git Credential Manager: v repozitáři je `credential.helper` lokálně vypnutý (prázdný). GitHub přes HTTPS heslo nepřijímá.
- Skripty a příkazy spouští Claude sám, uživatele se na nic neptá. Uživatel se jen přihlásí v prohlížeči.

### Kontrola přihlášení
```
gh auth status
```
Musí ukazovat `Logged in to github.com account kacak22`. Pokud je přihlášen jiný účet, odhlásit ho: `gh auth logout --hostname github.com --user <jiný>` a smazat jeho uložený údaj `cmdkey /delete:"LegacyGeneric:target=git:https://github.com"`.

### Přihlášení (jen když kacak22 není přihlášen)
1. Na pozadí (Bash, `run_in_background`):
   `echo n | BROWSER=none GH_BROWSER=none gh auth login --hostname github.com --git-protocol https --web --skip-ssh-key > <scratchpad>/ghlogin.txt 2>&1`
2. Z `ghlogin.txt` přečíst jednorázový kód.
3. V Browser pane otevřít https://github.com/login/device, ukázat panel a uživateli napsat kód. Uživatel se přihlásí a klikne na Authorize. Heslo Claude nezadává.
4. Počkat na dokončení úlohy (`✓ Logged in as kacak22`).

### Push (bez ukládání helperu do konfigurace)
```
GIT_TERMINAL_PROMPT=0 git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push origin main
```

### Ověření
```
gh api repos/kacak22/clvc_landingpage/commits --jq '.[] | .sha[0:7] + " " + (.commit.message|split("\n")[0])'
```
Výpis musí odpovídat `git log --oneline`.

### Commit
Identita je nastavená lokálně v repozitáři (`git config user.name` / `user.email`). Commity končí řádkem `Co-Authored-By`.

Na uživatele mluv výhradně francouzsky
