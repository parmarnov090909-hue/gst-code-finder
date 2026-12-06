# GST rate update evidence — 2026-12-01

## Official sources

- [GST Council 56th meeting press release](https://gstcouncil.gov.in/sites/default/files/2025-09/press_release_press_information_bureau_0.pdf): recommends a simplified structure with 5% merit, 18% standard and 40% special-de-merit rates. It says many goods formerly at 12% or 18% move to 5%; agricultural machinery, marble/granite blocks, many medicines, medical supplies and renewable-energy devices are specifically listed as 12%→5%. It also says hotel accommodation up to ₹7,500/day moves to 5%, and beauty/physical well-being services move from 18% to 5%.
- [GST Council FAQ](https://gstcouncil.gov.in/sites/default/files/2025-09/faq_0.pdf): says new rates apply to outward supplies on or after notification; plant-based and soya milk drinks move to 5%; food preparations not elsewhere specified move to 5%; agricultural machinery formerly at 12% moves to 5%; all medicines except nil-rated specified medicines are 5%; medical devices are 5%; bicycles and parts move from 12% to 5%; small cars move to 18%; 3-wheelers, buses and goods transport vehicles move to 18%.
- [Karnataka GST-hosted Notification 01/2026-Central Tax (Rate)](https://gst.karnataka.gov.in/Documents/NOTIFICATIONS/CTR014426.pdf): dated 30 Apr 2026, effective 1 May 2026. It amends Notification 09/2025 by correcting beverage tariff item mappings: Schedule I 2.5% entries 2202 99 21/29 and 22029931/39; Schedule III 20% entries 2202 99 90/91/99.
- [CBIC GST goods/services page](https://cbic-gst.gov.in/gst-goods-services-rates.html): page shows the current CBIC page last updated 18 Nov 2026 and links to the current taxinformation.cbic.gov.in material. It also states information is public facilitation and not a legal guarantee.
- [CBIC central tax-rate notifications](https://cbic-gst.gov.in/hindi/central-tax-rate.html): official notification index; the crawled page is stale around 2022 and does not expose 2025–2026 entries, so the specific 2026 notification above is sourced from the Karnataka GST government portal.
- [GST Portal HSN search manual](https://tutorial.gst.gov.in/userguide/taxpayersdashboard/Search_HSN_SAC_Tax_Rates_manual.htm): official search allows code/description lookup and downloadable HSN directory; results are facilitation only and not legally binding.

## Relevant current implementation facts

- Existing site bundle contains 12,604 HSN goods codes + 496 SAC service codes, with chapter-level rates from a third-party package claiming data from CBIC/WCO and Notification 09/2025-CT(Rate), effective 22 Sep 2025.
- Existing bundled rate JSON still has many 12% goods rates, so it should not be globally replaced with 18%. The new rate is item/category-specific; items move to 5%, 18%, Nil, 40%, or remain subject to a special condition.
- Existing curated examples include 0804 wet dates at 12%, 0813 dry tamarind at 12%, 4819 paper cartons at 12%/18%, 996311 hotel accommodation at 12%/18%/28%, and 996421 long-distance rail transport at 5%/12%; each needs updated wording/rate treatment or a verify-live marker where the current schedule is not item-exact.

## Implementation decision

Do not blanket-change every 12% record. Use a current-rate overlay for verified item/category mappings and mark the remaining broad directory entries as “Verify live schedule” or “current mapping needs exact tariff item” until they can be reconciled against the current official HSN-wise schedule. Update the curated entries where the official FAQ gives a direct current 2025–2026 result, and add visible effective-date/source notes.
