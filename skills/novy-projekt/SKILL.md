---
name: novy-projekt
description: Zpracuje nový projekt developera, který makléřka pošle (brožura, ceník, payment plan, zpráva z WhatsApp skupiny) - shrnutí, nabídka pro klienty česky, uložení projektu do CRM a návrh klientů, kterým ho poslat. Použij na "nový projekt", "přišel projekt od…", "udělej nabídku z tohoto", nebo když pošle brožuru či ceník.
---

# Nový projekt developera

## Postup

1. **Přečti všechno, co poslala.** Vycházej jen z toho. Co chybí (handover, cena za plochu), napiš jako „neuvedeno“.
2. **Krátké shrnutí pro ni:** developer, lokalita, jednotky a ceny od, payment plan, handover, čím je zajímavý pro investora.
3. **Nabídka pro klienty česky,** krátká, s hlavními čísly, v jejím stylu podle toho, co se jí líbilo minule. Není v ní nic, co není v podkladech.
4. **Ulož do CRM** (stačí jí to oznámit):
   - `search_projects` a `search_developers`, jestli už tam nejsou. Existující projekt uprav přes `update_project`.
   - Chybí developer → `create_developer`. Pak `create_project`: lokalita, `unitTypes` s cenami, `handover`, `paymentPlan` textem, `status`. Plochu zapiš v jednotce z podkladů (`sqft` nebo `sqm`).
   - Když je payment plan jasný, vyplň i `paymentTemplate`: každá splátka má `pct` a `due` (`booking`, `after_booking` s počtem měsíců, `handover`), součet 100 %. Když podklady neříkají, kdy se platí část „během výstavby“, `paymentTemplate` nevyplňuj, nech plán jen textem a zeptej se na termíny. CRM z něj pak udělá splátky klienta.
   - Brožuru a ceník přilož přes `upload_file` s popisem („ceník 12/2026“). Když se soubor nepodaří nahrát, řekni to a pokračuj.
5. **Najdi klienty:** `search_buyers` pro každý typ jednotky zvlášť (`price` = cena od, `bedrooms`, `location`, `completion`). Když je výsledků málo, zkus to bez lokality a řekni to. Ukaž jména s důvodem a zeptej se: „Mám vybrat tyto?“
   - Klient bez zapsaných požadavků se nenajde. Když nikdo nevyjde, řekni to otevřeně a nabídni doplnění požadavků u jejích klientů.
6. **Po potvrzení:** text broadcastu a čísla. `broadcast_list` vrací všechny, kdo vyhoví filtru, takže když vybrala jen některé, použij jen jejich čísla. Odesílá ona.
7. **Až řekne, že to poslala,** zapiš každému `set_project_interest` se stavem `sent`.
8. **Zeptej se, co bylo na nabídce dobře a co ne,** a zapamatuj si to.

## Pozor

- Žádné odhady výnosu bez zdroje.
- Ceníky developerů a provize od developera do nabídky pro klienty nepatří.
