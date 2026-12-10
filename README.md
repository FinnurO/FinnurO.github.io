# Fra lov til tjeneste

Samleside for arbeidsnotatene og prototypene under FinnurO: digital rettsstat, DigRett (Regel-IDE), forklaringsmodellen, SMART on FHIR for Altinn, Fra plikt til flyt, tjenestedesign og Min oversikt. Siden viser hvor hvert prosjekt hører hjemme i lagmodellen fra digital-rettsstat, og hvilke ideer som går igjen.

Nettsiden: https://finnuro.github.io/

Dette er en samling av utkast og diskusjonsgrunnlag, ikke en offisiell nettside eller posisjon fra Digdir eller noen annen virksomhet.

## Nettstedet

Nettstedet ligger i `site/` og er ferdig statisk HTML, CSS og JS uten byggesteg, med samme mal som de andre sidene: [designsystemet.no](https://designsystemet.no/) vendret inn i `site/assets/css/vendor/` og selv-hostede fonter. Se `site/THIRD_PARTY_NOTICES.md`.

## Publisering

- Push til `main` som endrer `site/` publiseres til greinen `gh-pages` av `.github/workflows/pages-deploy.yml`. GitHub Pages serverer fra `gh-pages`.
- Hver pull request som endrer `site/` får en forhåndsvisning under `pr-preview/pr-<nummer>/`.

Knappen «Gi tilbakemelding» åpner et nytt issue her med etiketten `tilbakemelding`.
