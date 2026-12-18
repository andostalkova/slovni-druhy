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

Věty a správné odpovědi jsou přímo v `index.html`. Nové věty se přidávají jen na konec pole `SENTENCES`, protože uložené chyby odkazují na pořadí vět. Každé slovo má správný slovní druh; podstatné jméno má navíc kategorie `p` (pád), `c` (číslo), `r` (rod), `z` (životnost, jen u mužského rodu) a `v` (vzor). Kategorie, kterou nelze jednoznačně určit, se vynechá a appka se na ni neptá (vzor u jmen skloňovaných jako přídavná jména, např. paní, hajný; rod u slov rez a Vánoce). Chybové záznamy se ukládají do tabulky `slovni_druhy_error_log` v Supabase.

## Nastavení úložiště chyb

Chybový log je v samostatném Supabase projektu `slovni-druhy` (region Frankfurt, bezplatný plán). Tabulka `slovni_druhy_error_log` je vytvořená podle `supabase-slovni-druhy-error-log.sql`; Row Level Security dovoluje čtení a zápis bez přihlášení, aby se historie sdílela mezi zařízeními. V `index.html` je URL projektu a veřejný publishable key; tajný API klíč ani heslo databáze v souboru nejsou.

**Historie není soukromá:** kdokoli, kdo zná veřejnou appku nebo její publishable key, může chybové záznamy číst a přidávat či označovat jako opravené. Log obsahuje jen slovo, vybranou a správnou odpověď, otázku a čas; jméno se neukládá. Nepřidávej do něj osobní údaje.

## Zastoupení slovních druhů

Počty vycházejí z anotací v 219 větách (73 běhů po 3 větách). „Výskyty“ počítají jednotlivá slova; „věty“ počítají, v kolika větách se daný druh objeví alespoň jednou.

| Slovní druh | Výskyty | Věty |
|---|---:|---:|
| Podstatné jméno | 393 | 190 |
| Přídavné jméno | 122 | 67 |
| Zájmeno | 309 | 219 |
| Číslovka | 24 | 19 |
| Sloveso | 391 | 219 |
| Příslovce | 326 | 219 |
| Předložka | 105 | 87 |
| Spojka | 149 | 133 |
| Částice | 21 | 20 |
| Citoslovce | 23 | 21 |

Každá věta obsahuje alespoň jedno zájmeno a jedno příslovce.

## Rozsah podkladů

Základní přehled slovních druhů vychází z první dodané přehledové karty. Věty obsahují všechna příkladová slova slovních druhů z dodaných karet (fotky v `podklady/`); tvary z tabulek skloňování a časování se nezařazují. Výjimkou je „kvůli“: karta ho uvádí jako příslovce, ve větě ale funguje jako předložka, proto ve větách není. Mluvnické kategorie se procvičují jen u podstatných jmen; u ostatních slovních druhů appka procvičuje jejich rozpoznání.
