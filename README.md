# world-scholarships

Country-by-country list of current and upcoming scholarships, each with a link to the official source. Expired items are removed.

Data lives in `data/<section>/<country>/scholarships.csv` (sections: `asia`, `gcc`, `europe`, `north-america`, `latin-america`, `oceania`, `africa`). The website groups them the same way: https://higherstudyinfo.com/asia/bangladesh/ etc.

| dataset | claude.ai preview |
|---|---|
| `asia/bangladesh` | https://claude.ai/artifact/GHhrqtV9tbHzor4g3BAsZ5 |
| `europe/italy` | https://claude.ai/artifact/2ZddPNekLNEboGyxecSmcW |
| `europe/erasmus-mundus` | https://claude.ai/artifact/XqHK8BnRFMiq2p1b2qf89A |

Other datasets (website only) — Asia: india, china, japan, south-korea, singapore, hong-kong, taiwan, thailand, pakistan, israel; GCC: saudi-arabia, uae, qatar, kuwait, oman, bahrain; Europe: germany, united-kingdom, france, sweden, switzerland, netherlands, belgium, finland, austria, denmark, norway, latvia, slovakia; North America: usa, canada; Latin America: brazil, colombia; Oceania: australia, new-zealand; Africa: mauritius. Countries still to add / watched: [`data/asia/README.md`](data/asia/README.md), [`data/gcc/README.md`](data/gcc/README.md), [`data/europe/README.md`](data/europe/README.md), [`data/north-america/README.md`](data/north-america/README.md), [`data/latin-america/README.md`](data/latin-america/README.md), [`data/oceania/README.md`](data/oceania/README.md), [`data/africa/README.md`](data/africa/README.md).

A scheduled task updates every dataset once a week (Sunday 09:41 Asia/Dhaka).

Every dataset uses the same columns and keep/remove rule; see [`data/asia/bangladesh/README.md`](data/asia/bangladesh/README.md). `provider_type` is one of `government`, `eu`, `consortium`, `public`, `private`, `international`.

Website: https://higherstudyinfo.com (home, `/deadlines/`, `/search/`, `/about/`, `/privacy/`, section and country pages; extra pages in `tools/site_extra.py`), deployed to cPanel on every push to `main` (see [`DEPLOY.md`](DEPLOY.md)).

Rebuild a preview page: `python3 tools/build_preview.py <continent>/<country> <out.html> [YYYY-MM-DD]`. A new country also needs an entry in `COUNTRIES` in `tools/build_preview.py`.

## Fully funded only (rule since 2026-12-13)

- Keep ONLY rows with `funding_type = full`. Add a new row only when the official source states full funding; remove any row whose funding is not full.
- When a row that had its own page (`/scholarship/<slug>/`) is removed for any reason, first get its slug from `page_slugs()` in `tools/build_preview.py`, then append two lines to the `mod_alias` block at the end of `tools/static/.htaccess`:
  `RedirectMatch 301 ^/scholarship/<slug>(/.*)?$ https://higherstudyinfo.com/<section>/<country>/` and the same for `/en/scholarship/<slug>` → `/en/<section>/<country>/`.

## Guide figure checks

The weekly update re-checks about four guide figures against their official sources and records them here (date — what was checked — result).

- 2026-11-05 — all guides written from official sources (visa ×14 countries, part-time work, post-study work, test fees, Bangladesh Bank student remittances, PhD funding, application portals).
- 2026-11-08 — Germany blocked account €11,904/yr (€992/month) confirmed (DAAD, Make it in Germany); Netherlands study norm filled: €1,130.77/month for 2026 (IND); Norway: NTNU/UiO confirm no general tuition scholarships for non-EU degree students; UGC Bangladesh PhD fellowship 2026-27 amount added.
- 2026-11-15 — UK Student visa maintenance updated to £1,529/month London and £1,171 outside London (GOV.UK 'Money you need'); UK Student visa fee £558 confirmed (Home Office fees, 8 Oct 2026); Australia living-cost evidence AUD 29,710 confirmed (Study Australia); Canada CAD 22,895 still the latest figure found (IRCC CIMM briefing; annual September update not yet located).
- 2026-11-22 — GRE General fee US$249 confirmed (ETS, from 1 Aug 2026); SAT US$68 + US$43 international fee, late registration US$38 confirmed (College Board 2026-27); Japan student visa funds filled: no fixed national amount, savings/income/source-of-funds evidence (Study in Japan, Embassy of Japan in Bangladesh); Stipendium Hungaricum 2027/28 and MIS 2027/28 calls not yet published.
