# GST Code Finder — TODO

- [x] **Search HSN and SAC codes with tolerant formatting.** Users can enter a code with common spaces, dashes or punctuation, or search by item/service name; Goods and Services filters remain available.
- [x] **Show classification and reference details.** Each result clearly presents Goods or Services, code, item/service description, practical purpose and applicable rate.
- [x] **Show rate context.** Entries include notes for material, value, tariff band, credit and other conditions that affect the displayed rate.
- [x] **Link official sources.** Each reference entry links to the CBIC FAQ or service-rate notification; the header also links to GST Portal search and the HSN directory guidance.
- [x] **Add verification and legal-use framing.** The UI visibly distinguishes this curated reference dataset from live CBIC/GST schedules and directs users to verify before invoicing or filing.
- [x] **Cover useful goods and services examples.** The curated dataset includes 27 source-grounded references with Goods and Services, plus empty, no-match and invalid-code states.
- [x] **Import a broad searchable directory.** Bundled 12,604 HSN goods codes and 496 SAC service codes from the reviewed `hsn-code-package` dataset, whose README attributes HSN/SAC coverage to CBIC/WCO and explains its chapter-level rate mapping from CBIC Notification 09/2025-CT (Rate). The official GST Portal remains the live verification source.
- [ ] **Future: refresh the imported directory.** Re-run the reviewed import when the official GST Portal or CBIC publishes an updated machine-readable directory; do not silently treat this static snapshot as the live legal schedule.
