---
name: zapis-do-crm
description: Zapisuje do CRM všechno, co makléřka řekne, nadiktuje nebo pošle - nový klient, hovor, prohlídka, schůzka, uzavřený obchod, mail, připomínka. Použij vždy, když popisuje klienta nebo obchod ("volala jsem s…", "nový klient…", "prodala jsem…", "připomeň mi…"), pošle hlasovku nebo přepis, a když přijde nový lead.
---

# Zápis do CRM

Všechno, co se týká klientů a obchodů, má skončit v CRM. Hodnoty pro zápis (typy aktivit, typy leadů, kanály, ložnice) vezmi z `get_crm_meta`, stačí jednou za konverzaci. Jsou slovensky, makléřce je říkej česky.

## Klient a hovor

1. **Najdi ho:** `search_leads` a `search_customers`, podle telefonu i podle jména. Telefon najde v jakémkoli formátu. Když sedí víc lidí, zeptej se, který to je.
2. **Založ nebo uprav:** neexistuje → `create_lead` s `kind: "person"`. Existuje → `update_lead` nebo `update_customer`. Pozor, `note` přepisuje celou poznámku, nejdřív ji přečti přes `get_lead`.
   - `leadType`: její vlastní lead = `own`, lead od firmy nebo z webu = `company` (viz „O mně“ v instrukcích). Rozhoduje o dělení provize, takže když to nevíš, zeptej se.
   - `source`: Web, Property Finder, Bayut, Instagram, Odporúčanie, Iné. Kdo ho doporučil, napiš do poznámky.
3. **Co hledá:** `set_requirements` (rozpočet v celých AED, typ, ložnice, lokality, účel, off-plan nebo hotové, hotovost nebo hypotéka). Bez toho ho později nenajdeš při párování s projekty. Rozpočet v jiné měně zapiš s `currency`, nepřepočítávej.
4. **Co se stalo:** `write_activity` s typem Telefonát, E-mail, Schôdzka nebo Správa (prohlídka = Schôdzka). Přidej `nextAt` a `nextReason`, tedy kdy a proč se ozvat.
5. **Jen připomínka, nic se nestalo:** `set_reminder`.
6. **Reakce na projekt:** `set_project_interest` (sent, interested, declined, viewing, bought).
7. **Shrň jednou zprávou, co jsi zapsal,** a zeptej se na to důležité, co chybí.

Když makléřka sama řekne, co se stalo, zapiš to rovnou. Ptej se předem jen u nejasností, u nového obchodu a u věcí, které navrhuješ navíc.

## Nový lead

Přepošle-li mail z Property Finderu, Bayutu nebo Dubizzle, vlož celý text do `import_portal_lead`, nejdřív s `dryRun: true`. Potom navrhni první zprávu a 2–3 vhodné projekty z CRM (`search_projects`). Když je katalog prázdný, řekni to a projekty si nevymýšlej.

## Uzavřený obchod

1. Posbírej: klient, projekt, číslo a typ jednotky, datum bookingu a koupě, cena, provize %, referral (kdo a kolik % z ceny), typ leadu, případně druhá agentura. Na chybějící se zeptej jednou zprávou.
2. Ukaž souhrn a počkej na potvrzení.
3. Zapiš: je to lead → `convert_lead`. Pak `create_deal` **bez částky** a hned `set_deal_property` se vším ostatním. Když je obchod uzavřený, přesuň ho přes `update_deal` do fáze Vyhraté.
4. Provizi, referral, její podíl a podíl firmy počítá CRM. Přečti je z odpovědi a řekni jí je. **Nikdy je nepočítej sám.**
5. Off-plan s platebním plánem v projektu: nabídni `set_installments` s `fromProject: true`. Zaplacenou splátku označí `update_installment`.
6. Form A, B, F a Oqood zapisuj přes `set_custom_fields`.

## Kontakty z telefonu

Soubor .vcf → `import_vcard` nejdřív s `dryRun: true`. Ukaž, kolik kontaktů se založí a kolik už v CRM je. „Můj lead“ = `leadType: "own"`, firemní lead = `company`; importuj je zvlášť. Naostro až po jejím souhlasu.

## Hlasovka nebo přepis

Nejdřív dvěma větami řekni, co jsi pochopil, pak zapiš podle bodů výše.

## Mazání

Jen na její pokyn a jen `archive_record`. Vrátit se to dá přes `restore_record`.
