# Robot prices: record of observed offers

Dated, sourced prices of professional robots, observed at named sellers and rental companies.
Published by [ChooseARobot](https://choosearobot.com/en-gb/prices), an independent buyer's guide to professional robots.
ChooseARobot sells no robot and is paid by no seller or manufacturer.

| | |
|---|---|
| Snapshot in this repository | register of 21 December 2026 |
| Price lines | 450 |
| Confirmed at the source on re-reading | 253 |
| Models tracked / models with at least one price | 41 / 31 |
| Distinct sellers and rental companies | 98 |
| Seller countries | 18 |
| Robot families | humanoid, quadruped, service, cleaning, cobot |
| Purchase lines / rental lines | 248 / 202 |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Archived edition | [10.5281/zenodo.25334711](https://doi.org/10.5281/zenodo.25334711) (edition 2026-12) |

## What makes this dataset different

- **Several sellers per robot.** The same model and variant is priced at every seller we could read, country by country. On 21 December 2026, the Unitree G1 alone had 27 confirmed purchase prices from 19 sellers (13 countries of establishment identified).
- **A verification status for every price.** Each line says whether the price was confirmed on a later reading of the seller's page, changed, withdrawn, or not yet cross-checked. Nothing is presented as confirmed when it is not.
- **A date for every price.** First reading date, re-reading date and, when the page shows it, the source's own publication date.
- **Rental, not only purchase.** 202 lines are rental or subscription prices, per hour, half-day, day, week or month, with the commitment period when the page states it.
- **No conversion, no guessing.** Each price keeps the currency, the tax basis (excluding or including tax) and the unit of the page. When a value is not stated by the source, it is recorded as not established.

## Files

| File | Content |
|---|---|
| `data/robot-prices.csv` | The register, English headers, `;` separator, UTF-8 with BOM |
| `data/robot-prices.json` | Same observations, machine codes for statuses, `null` = not established |
| `data/robot-prices-dictionary.csv`, `.json` | Column definitions in English and French, allowed values |
| `data/fr/prix-robots.csv`, `.json` | Same register with French headers |
| `editions/2026-12/` | Exact copy of the edition archived on Zenodo (150 confirmed offers, frozen on 13 December 2026), with `SHA256SUMS` |
| `datapackage.json` | [Frictionless](https://specs.frictionlessdata.io/) description of the CSV |
| `CITATION.cff` | Citation metadata |

Values stay in French in both exports (for example `Pays-Bas`, `humanoide`, `confirmé à la source`); only the headers change. In the CSV, a missing value is written `non établi` (not established).

## Columns

| Column | Meaning |
|---|---|
| `id` | Stable identifier of the price line |
| `model`, `variant`, `manufacturer`, `category` | What is priced. `variant` is the version named by the page |
| `seller`, `seller_country` | Seller or rental company named by the source, and where it is established |
| `price`, `price_max` | Amount read; with `price_max`, the bounds of a range |
| `currency` | Currency of the page, never converted (EUR, USD, GBP, CHF, CNY, AED) |
| `tax_basis` | `HT` excluding tax, `TTC` including tax, when the page says so |
| `price_type` | `catalogue` (manufacturer list price), `revendeur` (reseller), `estimation`, `location` (rental) |
| `unit` | `achat` (purchase), `par heure`, `par demi-journée`, `par jour`, `par semaine`, `par mois` |
| `commitment_months` | Commitment period of a rental or subscription |
| `observed_on` | Date of the first reading |
| `source_published_on` | Publication date of the source, when read |
| `source_name`, `source_url`, `source_type` | Where the price was read: the seller's page or a third party |
| `verification_status`, `rechecked_on`, `rechecked_price` | Result and date of the re-reading, and the new amount when it differs |
| `stale` | `oui` when the last reading is more than 35 days old |
| `availability`, `stated_warranty`, `known_repairer` | As displayed by the source |
| `scope_included`, `scope_excluded` | What the price includes and excludes |
| `note` | Reading notes |
| `license` | License of the line |

Full definitions: `data/robot-prices-dictionary.csv`.

## Method

1. A price enters the register only with a named seller, a source URL and a reading date.
2. Each price is read again on the seller's page. The re-reading sets the verification status: confirmed at the source (253 lines), not yet cross-checked (160), offer withdrawn (14), record corrected (10), price changed at the seller (6), source page unreachable (5), unexplained difference with the previous reading (2).
3. A line older than 35 days is flagged `stale` until it is read again.
4. Prices are observations, not quotes. They may be starting prices, they are not guaranteed, and the scope of what is included varies from one seller to another.

The full method is published at <https://choosearobot.com/en-gb/register-methodology>, and changes to the register at <https://choosearobot.com/en-gb/register-changelog>.

## How to cite

> de la Fouchardière, A. (2026). *Relevé des offres observées de prix de robots* (edition 2026-12) [Data set]. ChooseARobot. https://doi.org/10.5281/zenodo.25334711

To cite every edition at once, use the concept DOI [10.5281/zenodo.25334710](https://doi.org/10.5281/zenodo.25334710).
When you reuse a single price, give its `id`, its `observed_on` date and its `source_url`.

## License and scope

The compilation (choice of lines, formatting, verification statuses, notes) is released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
Attribution: *ChooseARobot, record of observed offers, https://choosearobot.com/en-gb/prices*.
The license does not cover the seller pages cited as sources, nor trademarks and model names, which remain with their owners.

## Corrections

A price is wrong or out of date? Write to antoine@choosearobot.com with the line `id` and the source, or open an issue. Corrections are dated in the register changelog.

## En français

Relevé daté et sourcé des prix de robots professionnels chez des vendeurs et loueurs nommés, publié par ChooseARobot sous licence CC BY 4.0. Les fichiers à en-têtes français sont dans `data/fr/`. Page du relevé : <https://choosearobot.com/fr-fr/prix>. Méthode : <https://choosearobot.com/fr-fr/methodologie-du-registre>.
