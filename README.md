# Realitní asistent pro Claude

Čtyři skilly a instrukce pro realitní makléřku. Pracují s CRM připojeným přes MCP. Žádná data klientů tu nejsou.

| Skill | Co dělá |
|---|---|
| `ranni-prehled` | Komu dnes zavolat, splátky, noví leadi, novinky developerů |
| `zapis-do-crm` | Zapíše klienta, hovor, lead, připomínku nebo obchod |
| `novy-projekt` | Z brožury udělá shrnutí, nabídku a najde vhodné klienty |
| `provize` | Obchody a provize za období |

## Instalace přes Claude Code (postup pro Claude)

Adresu CRM a údaje o makléřce máš ve zprávě, kterou ti poslala. Co chybí, na to se zeptej.

1. Naklonuj tento repozitář do dočasné složky. Když není `git`, stáhni ho jako ZIP z GitHubu.
2. Zkopíruj každou složku ze `skills/` do `~/.claude/skills/`. Když tam skill se stejným názvem už je, zeptej se, než ho přepíšeš.
3. Obsah `instrukce.md` přidej na konec `~/.claude/CLAUDE.md` mezi řádky `<!-- realitni-asistent -->` a `<!-- /realitni-asistent -->`. Ostatní obsah souboru nech beze změny. Když tam tato část už je, nahraď jen ji a zachovej „O mně“.
4. Do části „O mně“ doplň, co o sobě napsala: jméno, firmu, oslovení, které leady jsou firemní a které vlastní.
5. Připoj CRM: `claude mcp add --transport http --scope user crm <adresa CRM>`. Když konektor `crm` už existuje, nech ho být.
6. Řekni jí, ať Claude Code zavře a znovu otevře, napíše `/mcp`, vybere `crm` a přihlásí se svým účtem do CRM. Heslo zadává jen v prohlížeči, nikdy do chatu.
7. Smaž dočasnou složku a řekni, co jsi nainstaloval. Na zkoušku ať napíše „ranní přehled“.

## Aplikace Claude na mobilu a claude.ai

Skilly z Claude Code se tam nepřenesou. Jednou je potřeba:

1. v nastavení claude.ai nahrát soubory ze složky `zip/` jako skilly,
2. přidat vlastní konektor s adresou CRM a přihlásit se,
3. vytvořit projekt, vložit do jeho instrukcí `instrukce.md` a doplnit „O mně“.
