# Changelog

Všechny významné změny v této šabloně.

Formát vychází z [Keep a Changelog](https://keepachangelog.com/cs/1.1.0/),
projekt používá [SemVer](https://semver.org/lang/cs/).

## [1.0.0] — 2026-04-27

### Přidáno

- První veřejná verze Excel šablony `kusovnik-bom-vzor.xlsx`.
- 4 listy: `Kusovník`, `Souhrn ceny`, `Návod`, `O šabloně`.
- Víceúrovňový kusovník (Level 1 / 2 / 3) s automatickou agregací ceny.
- Vizuální hierarchie přes navy → light navy → slate fills + indent.
- Vzorové data: `Zahradní stůl dřevěný 180x90 cm` — 23 řádků (5 podsestav, suroviny + práce).
- Vzorce: `cena celkem = množství × cena/jednotku`; rollup z L3 → L2 → L1.
- Souhrn ceny: agregace dle typu (Surovina / Práce), marže (%), doporučená prodejní cena.
- Top 5 nejdražších položek.
- Conditional formatting: lead time > 14 dní červeně + data bary na cena celkem.
- Návod s 8 kroky pro správné sestavení BOM.
- README v češtině, MIT licence.
- Online builder na [autoerp.cz/kusovnik-bom-builder](https://autoerp.cz/kusovnik-bom-builder).
