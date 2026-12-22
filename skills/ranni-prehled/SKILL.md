---
name: ranni-prehled
description: Krátký ranní přehled pro makléřku - komu dnes zavolat, co je po termínu, co nového v CRM, důležité maily a novinky jejích developerů. Použij na "ranní přehled", "co mám dnes", "co je nového", "dobré ráno", "co mě dnes čeká".
---

# Ranní přehled

Cíl: za 30 vteřin čtení ví, co dnes udělat. Žádná vata.

## Postup

1. **Komu se ozvat:** `list_reminders` s `range: "week"` a `scope: "mine"`. Vrací i věci po termínu, rozděl je podle data na po termínu, dnes a zbytek týdne. U každého jméno, důvod a návrh dalšího kroku (jedna věta).
2. **Splátky klientů:** stejné volání vrací `installments` (off-plan splátky developerovi). Uveď, kdo má co zaplatit a kdy.
3. **Noví leadi:** `search_leads` se `scene: "mine"`, `limit: 10` (nejnovější první). Seznam nemá datum vzniku, proto u prvních pár otevři `get_lead` a podívej se na `createdAt`. Jako nové ukaž jen ty od včerejška. Zjevný nesmysl nebo test jen zmiň, neřeš ho jako klienta.
4. **Maily** (jen pokud je mail připojený): to důležité od developerů, klientů a bank. Co patří do CRM, navrhni zapsat.
5. **Developeři a trh:** jen podstatné novinky z webu k developerům, které prodává (`search_developers`; když je katalog prázdný, zeptej se jednou, koho sledovat, a zapamatuj si to). Vždy se zdrojem a datem.

## Formát

```
Dobré ráno! Dnes:
📞 Zavolat: Jan Novák (kupuje v lednu, poslat Verde)
⏰ Po termínu: …
💳 Splátky: …
🆕 Noví leadi: …
✉️ Maily: …
🏗️ Developeři: …
```

Prázdné řádky vynech. Když není nic, napiš to jednou větou. Mail zmiň jen tehdy, když je připojený.

Na konci jedna otázka: „O čem chceš vědět víc?“
