# Slovní druhy – appka

Interaktivní procvičování českých slovních druhů. V každém běhu se procvičují 3 věty a u podstatných jmen i mluvnické kategorie. Po dokončení se ukáže výsledek, chyby se hned zopakují a nevyřešené se vrátí při dalším spuštění. Appka funguje bez účtu a hesla; chybový log je společný pro všechna zařízení a veřejně přístupný.

## Jak otevřít

Otevři [appku Slovní druhy](https://andostalkova.github.io/slovni-druhy/) v prohlížeči. Není potřeba účet ani heslo; stejný odkaz funguje na počítači i mobilu.

## Co umí

- V každém běhu procvičuje 3 věty; po dokončení appka nabídne opakování nebo pokračování dalšími 3 větami.
- Nápověda k pádovým otázkám je při spuštění zapnutá a lze ji před procvičováním vypnout.
- Po každém běhu se ukáže počet správných a chybných odpovědí z prvního pokusu. Chybné otázky se ihned opakují, dokud nejsou zodpovězené správně.
- Chybné odpovědi se ukládají s časem; při dalším spuštění se nejprve znovu procvičí. Historie je společná pro všechna zařízení a neukládá jméno.
- Možnosti odpovědí zahrnují všech 10 slovních druhů podle první přehledové karty.
- U podstatných jmen jsou pád, číslo, rod a životnost vždy zapnuté; životnost se určuje jen u mužského rodu. Vzor lze před během volitelně zapnout.
- Na mobilu mají pádové volby kompaktní rozložení s dotykovými cíli vysokými alespoň 44 px a nápověda se zobrazuje ve dvou sloupcích.

Věty a správné odpovědi jsou přímo v `index.html`. Nové věty se přidávají do pole `SENTENCES` v JavaScriptu. Každé slovo má správný slovní druh; podstatné jméno má navíc vyplněné kategorie `p` (pád), `c` (číslo), `r` (rod), `z` (životnost, jen u mužského rodu) a `v` (vzor). Chybové záznamy se ukládají do tabulky `slovni_druhy_error_log` v Supabase.

## Nastavení úložiště chyb

Chybový log je v samostatném Supabase projektu `slovni-druhy` (region Frankfurt, bezplatný plán). Tabulka `slovni_druhy_error_log` je vytvořená podle `supabase-slovni-druhy-error-log.sql`; Row Level Security dovoluje čtení a zápis bez přihlášení, aby se historie sdílela mezi zařízeními. V `index.html` je URL projektu a veřejný publishable key; tajný API klíč ani heslo databáze v souboru nejsou.

**Historie není soukromá:** kdokoli, kdo zná veřejnou appku nebo její publishable key, může chybové záznamy číst a přidávat či označovat jako opravené. Log obsahuje jen slovo, vybranou a správnou odpověď, otázku a čas; jméno se neukládá. Nepřidávej do něj osobní údaje.

## Zastoupení slovních druhů

Počty vycházejí z anotací v 60 větách. „Výskyty“ počítají jednotlivá slova; „věty“ počítají, v kolika větách se daný druh objeví alespoň jednou.

| Slovní druh | Výskyty | Věty |
|---|---:|---:|
| Podstatné jméno | 117 | 58 |
| Přídavné jméno | 12 | 12 |
| Zájmeno | 63 | 60 |
| Číslovka | 14 | 14 |
| Sloveso | 76 | 60 |
| Příslovce | 64 | 60 |
| Předložka | 35 | 33 |
| Spojka | 14 | 14 |
| Částice | 12 | 12 |
| Citoslovce | 14 | 14 |

Každý běh obsahuje alespoň jednu číslovku, spojku, částici i citoslovce.
Každá věta obsahuje alespoň jedno zájmeno a jedno příslovce.

## Rozsah podkladů

Základní přehled slovních druhů vychází z první dodané přehledové karty. Podrobnější procvičování je zatím jen pro podstatná jména podle dodaných karet. U ostatních slovních druhů appka procvičuje pouze jejich rozpoznání; další mluvnické kategorie doplníme, až budou k dispozici příslušné podklady.
