# PARAMA klasifikatorių ekranvaizdžių biblioteka

> Auto-generated screenshot mirror — public, kad Notion DB galėtų embed'inti per `raw.githubusercontent.com` URL'us.
>
> **Šaltinis:** `parama-ui/docs/screenshots/` (anonimizuota DB)
> **Generavimas:** `npm run e2e:screenshots` (Playwright)

## Struktūra

```
dashboard/          - Klasifikatorių dashboard'as (32 PNG)
  _default.png      - default vaizdas
  _compact.png      - paslėpti aprašymai
  _daugiau-dropdown.png
  category/*.png    - 18 kategorijų
  search/*.png      - paieškos pavyzdžiai + empty
  seeded/*.png      - favorites/recents/mobile/tablet

grid/*.png          - Klasifikatorių sąrašai (95 PNG)
modal-edit/*.png    - Redagavimo modal'ai (~83 PNG)
modal-create/*.png  - „Pridėti" modal'ai (~62 PNG)
inline-edit/*.png   - Inline editing E1-E5 etalonai (4 PNG)
inline-add/*.png    - Inline add E1-E5 etalonai (4 PNG)
```

## Naudojimas Notion'e

```markdown
![Bankai grid](https://raw.githubusercontent.com/VirgilijusStonkus/parama-screenshots/main/grid/bankai.png)
```

## BDAR

- Duomenys DB anonimizuoti (Figma anonimizatorius, 10 PII tipų)
- Klasifikatorių lentelės = reference data (ne PII per BDAR)
- PR_DRB darbuotojų vardai irgi anonimizuoti

## Susijęs darbas

- **Notion DB:** [PARAMA klasifikatoriai](https://www.notion.so/b0ff23bbcc4b4b86bc9ff285fa7fb344)
- **Šaltinio repo:** `nevda.ghe.com/nevda/parama-ui` (private)
- **Commit'ai:** [`a26f2ed9`](https://nevda.ghe.com/nevda/parama-ui/commit/a26f2ed9) (tooling)
