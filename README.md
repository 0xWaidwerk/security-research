# 0xWaidwerk · Security research

Personal hall of fame for **0xWaidwerk**, containing publicly credited findings and vendor sources.

This list is not complete. High-impact findings from private programs and other sources are not shown because of confidentiality terms.

- **ESPnet** — unsafe YAML configuration loading; High, CVSS 8.8; fixed in 202609.post2. [Advisory and reporter credit](https://github.com/espnet/espnet/security/advisories/GHSA-rvjf-ppg9-9rwg).
- **PuTTY** — missing Argon2 parameter validation in PPK files; fixed in 0.85. [Vendor advisory and acknowledgment](https://www.chiark.greenend.org.uk/~sgtatham/putty/wishlist/argon2-parameter-checks.html).
- **OpenCOOP** — unauthenticated MCP host transport allowed read/write access to files in the configured workspace; High; fixed in `@opencoop/opencode-plugin` 1.15.0. [Advisory and accepted reporter credit](https://github.com/Pajand/opencoop/security/advisories/GHSA-8627-5r8q-pp5p).
- **BizFilo Shopify MCP** — unauthenticated network access to tools using the operator's Shopify token; fixed in `@buildwithabid/shopify-mcp-server` 1.1.1. [Vendor fix and reporter credit](https://github.com/buildwithabid/shopify-mcp#security).
- **ClickOnSearch WhatsApp and LinkedIn MCP** — unauthenticated network access to MCP tools; High, CVSS 8.1; fixed in 0.2.0 of `@clickonsearch/whatsapp-mcp-server` and `@clickonsearch/linkedin-mcp-server`. Reported for the WhatsApp server; the maintainer found the same flaw in the LinkedIn server and credits the report for both. [Vendor advisory and reporter credit](https://github.com/ClickOnSearch/ai-apps/blob/main/advisories/2026-10-06-mcp-servers-network-exposure.md).
- **OpenProject** — read-only repository members could push through the Apache Git Smart-HTTP integration; Medium, CVSS 6.5; fixed in 17.9.7. [Advisory and reporter credit](https://github.com/opf/openproject/security/advisories/GHSA-g75c-9rjg-8cvj), [release credit](https://github.com/opf/openproject/releases/tag/v17.9.7).
- **SiYuan** — five advisories: publish-mode readers could read restricted text, database values and blocks (four, Medium, CVSS 4.3–5.3), and stored cross-site scripting through database rollups in an imported package (High, CVSS 8.8); fixed in 3.9.2. Advisories with accepted reporter credit: [Rollup XSS](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-mx46-293j-pfpm), [Query-embed search](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-9j72-cc7f-5wxw), [Database templates](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-8cjf-3xj6-r89c), [Database groups](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-q5p9-f4x3-j7rr), [Block-level rules](https://github.com/siyuan-note/siyuan/security/advisories/GHSA-89j4-v2gp-27r5).
- **kicad-mcp-pro** — `run_erc` and schematic exports followed a sheet-file link outside the configured workspace root and disclosed the outside schematic; Low, CVSS 3.3; fixed in 4.39.0. [Advisory and reporter credit](https://github.com/oaslananka/kicad-mcp-pro/security/advisories/GHSA-mvh5-2m2x-cpw7).
- **Algernon** — two advisories: the hot-reload endpoint served protected and unpublished script files when a Lua server file published a directory with `servedir` (Medium, CVSS 5.9), and on macOS (APFS) alternative Unicode spellings of a path bypassed permission prefixes (Medium, CVSS 6.5); fixed in 1.19.4. Advisories with reporter credit: [Hot-reload endpoint](https://github.com/xyproto/algernon/security/advisories/GHSA-h5pw-m976-494c), [Unicode path spellings](https://github.com/xyproto/algernon/security/advisories/GHSA-w2gh-5hq7-5x4m).
- **Nezha** — an API token limited to selected servers could change shared notification channels and DDNS profiles and receive data of servers outside its list; Medium, CVSS 4.2; fixed in 2.14.0. [Advisory and reporter credit](https://github.com/nezhahq/nezha/security/advisories/GHSA-v6hw-5wg6-67rv).
- **Alerta** — the Telegram webhook created blackouts without a customer, so a customer user could suppress matching alerts of every other customer; Medium, CVSS 5.4; fixed in 9.3.1. [Advisory and reporter credit](https://github.com/alerta/alerta/security/advisories/GHSA-8w97-hj9p-vqhf).
- **rqlite** — a credential limited to queries could switch off the read-only setting on pooled read connections and change what other users read; Medium, CVSS 4.3; fixed in 10.11.1. [Advisory and reporter credit](https://github.com/rqlite/rqlite/security/advisories/GHSA-hpj9-5rhg-jrhw).

rqlite and Alerta checked 27 December 2026, Nezha and ClickOnSearch 26 December 2026, SiYuan, kicad-mcp-pro and Algernon 25 December 2026, the other sources 10 November 2026. Severity and impact follow the vendors' public assessments.

## Bugcrowd badges

[Bounty Bee Level 1 and Submission Shogun Level 1](https://bugcrowd.com/h/0xWaidwerk/achievements) were verified on 15 December 2026. Badges are counted separately from the seventeen credited findings across twelve projects.

## Site

Static HTML and CSS, no build step, tracking, cookies, or third-party assets.
Serve this directory with any static HTTP server. GitHub Pages can publish the root of `main`.

To add a finding, require a public vendor acknowledgment or published advisory identifying the reporter. Link the evidence, use the vendor's final severity, and check disclosure permission before adding details. Update the displayed count and verification date together.
