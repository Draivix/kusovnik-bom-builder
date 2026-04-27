# Kusovník (BOM) builder pro Excel

> Bezplatná Excel šablona a online builder pro víceúrovňový kusovník (Bill of Materials) s automatickou kalkulací ceny výrobku. Open-source, MIT licence.

**Live tool:** [autoerp.cz/kusovnik-bom-builder](https://autoerp.cz/kusovnik-bom-builder)

## Co tahle šablona řeší

Když navrhujete výrobek, potřebujete znát jeho **přesnou nákladovou strukturu** — od surovin přes polotovary až po práci. Kusovník (BOM, Bill of Materials) je oficiální dokument výrobku, který tohle všechno popisuje.

Tahle šablona vám dá:

- **Víceúrovňový kusovník** (Level 1 / 2 / 3) s automatickou agregací ceny zdola nahoru
- **Vizuální hierarchii** přes barevné odsazení a tučný text — okamžitě vidíte strukturu výrobku
- **Vzorce pro kalkulaci** ceny na řádek (množství × cena za jednotku) i pro celkové součty
- **Souhrn ceny** s rozpadem na materiály × práce, marží a doporučenou prodejní cenou
- **Top 5 nejdražších položek** — kde optimalizovat náklady
- **Návod** s 8 kroky, jak BOM správně sestavit

## Rychlý start

1. **Stáhněte si šablonu:**
   - Přímý odkaz: [`kusovnik-bom-vzor.xlsx`](https://autoerp.cz/templates/kusovnik-bom-vzor.xlsx)
   - Nebo z GitHub Releases: [v1.0.0](https://github.com/Draivix/kusovnik-bom-builder/releases/latest)
2. **Otevřete v Excelu** (2016+), LibreOffice Calc nebo Google Sheets.
3. **Začněte upravovat** ukázkový výrobek — `Zahradní stůl dřevěný 180x90 cm` — podle vašeho produktu.
4. **Použijte online builder** pro rychlé sestavení a export do JSON/CSV: [autoerp.cz/kusovnik-bom-builder](https://autoerp.cz/kusovnik-bom-builder).

## Sheety v šabloně

| List          | Co obsahuje |
|---------------|-------------|
| `Kusovník`    | Hlavní list — víceúrovňový BOM s 23 řádky vzorových dat (Zahradní stůl 180x90 cm). Sloupce: Úroveň, Kód, Název, Typ, Množství, Jednotka, Cena/ks, Cena celkem, Dodavatel, Lead time, Pozn. |
| `Souhrn ceny` | Agregace nákladů (materiály × práce), nastavitelná marže, doporučená prodejní cena, Top 5 nejdražších položek. |
| `Návod`       | 8 kroků pro správné sestavení BOM v češtině. |
| `O šabloně`   | Verze, autor, licence, odkazy. |

### Vizuální hierarchie

| Úroveň | Význam | Vizuální styl |
|--------|--------|--------------|
| 1      | Hlavní výrobek | Tmavý navy řádek, bílé tučné písmo |
| 2      | Podsestava (rám, deska, povrchová úprava…) | Světle modrý fill, tučně |
| 3      | Surovina / práce | Slate světlý fill, odsazení textu |

## Použití

Šablona je distribuovaná pod **MIT licencí**. Můžete ji volně používat:

- ✅ V komerčních projektech (i jako součást vašeho produktu)
- ✅ Upravovat dle libosti
- ✅ Distribuovat dál
- ✅ Bez nutnosti uvádět autora (ale ocenil/a bych to)

## Hlášení chyb / přání na vylepšení

Najdete chybu? Máte nápad?

- **Issues:** [github.com/Draivix/kusovnik-bom-builder/issues](https://github.com/Draivix/kusovnik-bom-builder/issues/new)
- **Pull requesty:** Vítány — viz `CONTRIBUTING.md` (pokud existuje), jinak otevřete PR a popište co + proč.

Obvyklá doba odezvy: **do 24 hodin** v pracovní dny.

## AutoERP — když Excel přestane stačit

Tahle šablona řeší jeden BOM. Co když jich máte 50? 500? 5 000?

[**AutoERP**](https://autoerp.cz/vyrobni-system) je výrobní systém pro české a slovenské firmy:

- Víceúrovňové kusovníky (neomezeně úrovní) s historií změn a verzováním
- Automatický přepočet nákladů při změně ceny suroviny — okamžitě u všech výrobků
- Plánování kapacit, výrobní zakázky, terminál v dílně
- Napojení na sklad, fakturaci, CRM
- Od 3 450 Kč/měsíc, bez licencí za uživatele

[Vyzkoušet AutoERP zdarma →](https://autoerp.cz/vyrobni-system)

## Souvisí

- [Co je kusovník (BOM)?](https://autoerp.cz/slovnik/co-je-kusovnik-bom) — slovník
- [Výrobní systém AutoERP](https://autoerp.cz/vyrobni-system)
- [Skladový systém AutoERP](https://autoerp.cz/skladovy-system)
- [ERP systém AutoERP](https://autoerp.cz/erp-system)

## Licence

[MIT](LICENSE) © AutoERP s.r.o.
