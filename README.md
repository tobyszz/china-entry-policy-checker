# China Entry Checker v0.2.0
Standalone English tourism and transit checker from China Hike Travel; official policy snapshot **2026-11-20**. This is a public beta for trip planning, not immigration approval.

## Open and try
Download or unzip, then open **index.html in a web browser** (not the download or chat preview). No server or internet is needed to use the form. Official external links open separately. On the page choose **Visit China** (ordinary passport country and local arrival/departure dates) or **Transit to a third place** (240-hour branch: additional ports, areas, tickets and timing). Both modes offer sample data. No name, passport number, account, tracking or upload.

## What it covers
- Tourism for ordinary passports, the 50-country published unilateral list, two bilateral examples (Singapore and Kazakhstan), and official manual guidance for other agreements. Dates are interpreted using the policy snapshot; known sunsets are respected but later entry decisions cannot be guaranteed.
- The 57-country 240-hour transit list. The port and region menus are a verified **subset**, now including Beijing Capital/Daxing, Guangzhou Baiyun, Shenzhen Bao'an and selected Shanghai, Yunnan and Sichuan ports. Anything outside the menu is a manual check, not proof of ineligibility. A return directly to the same country/region is not a third-place transit.
- Lijiang’s developed Longpan visitor site and Shangri-La’s Diqing site are separate geography options. The first can satisfy a geographic condition, the second is outside the published 240-hour area; independently verify the full itinerary and any local restrictions. This does not assess permit issuance or imply the High/Middle trails are open.

Source IDs, official links and checked date are in **policies.json**, also embedded in the standalone page. Use the official source links presented alongside each result. To validate on Node: **node tests.cjs**. A true mobile browser and the attachment-delivery workflow should be checked separately. Suggested citation: China Hike Travel. (2026). *China Entry Checker* (v0.2.0, official rules checked 2026-11-20). When citing a specific rule, link to the official source and use a GitHub commit permalink to identify the policy snapshot.

