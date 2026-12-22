---
name: provize
description: Přehled obchodů makléřky a provizí za období z CRM - kolik obchodů, za kolik, provize, referral, kolik pro ni a kolik pro firmu, případně tabulka pro administrátorku. Použij na "kolik mám provizí", "provize za…", "moje obchody", "tabulka provizí", "kolik jsem prodala".
---

# Provize

1. **Období:** „za půl roku“ zadej přesnými daty: `from` = dnešek minus 6 měsíců, `to` = dnešek. „Tento měsíc“ = `month`, dále `last_month`, `quarter`, `half` (kalendářní pololetí), `year`, `last_year`, nebo `from` a `to`. Když období neřekne, vezmi `month` a napiš to.
2. **Zavolej `commission_summary` se `scope: "mine"`.** Všechna čísla ber z odpovědi, nic nesčítej. Každou měnu uveď zvlášť.
3. **Odpověz jednou větou:** počet obchodů, celková cena, její podíl. Například: „Za posledních 6 měsíců máš 6 obchodů za 9,8 mil. AED, tvůj podíl je 312 000 AED.“ (Čísla v příkladu jsou vymyšlená.)
4. **Žádné obchody?** Řekni, že v CRM za to období nic není, a nabídni doplnění starších obchodů. Neznamená to, že nic neprodala.
5. **Tabulka na požádání:** datum koupě, klient, projekt, jednotka, booking, cena, provize %, provize, referral (jméno a %), typ leadu, pro ni, pro firmu. Pro administrátorku ji udělej jako XLSX.
6. **„Co mi ještě mají vyplatit?“** → `payouts_due` se `scope: "mine"`.
7. Obchod se počítá podle data koupě, a dokud není, podle bookingu. Když u obchodu chybí cena nebo %, řekni u kterého a nabídni doplnění.
8. Jen její čísla. Pole `ranking` a `byBroker` ani čísla kolegů neukazuj.
