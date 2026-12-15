# Mnemo 7.1 website review · 15 December 2026

[English product page](https://lottermosermax.github.io/Mnemo/app/en/) · [US listing](https://apps.apple.com/us/app/id6761850184) · [Developer directory](https://lottermosermax.github.io/)

## Positioning and evidence

Lead with answering a question in the time it takes to glance at a Home Screen. Interactive review is easier to demonstrate than a general claim about learning faster. For longer sessions, connect each card format to a task. No comparative or learning outcome claims.

| Published claim | Evidence checked | Boundary |
| --- | --- | --- |
| Flip, answer multiple choice and rate recall | MnemoWidget.swift, FlipCardIntent, SelectMCOptionIntent and RateCardIntent, US listing | iPhone and iPad Home Screen. Free sample decks, personal widgets with Pro |
| Two decks of up to 25 cards each | LimitGuard.swift and ProStoreComparison.swift | One-time Pro unlock for unlimited decks and cards and adaptive FSRS review |
| Anatomy labels, contextual vocabulary, formula practice | Store description and original screenshot set, app project map | Examples of image occlusion, cloze and LaTeX |
| Bring existing material | ContentView.swift import preview and field mapping | Compatible .apkg, CSV and JSON. User checks output from any external AI tool |
| Companion and progress | Store listing and GameKitGameCenterClient.swift | Activity scores and achievements separate from review intervals |

## Published changes

- [Mnemo changes](https://github.com/LottermoserMax/Mnemo/commit/93df26d91b12abc0a7272d995981a08d5f9b6ac6) include five US App Store screenshots and icon hosted locally. The English page uses its own stylesheet, a working reveal exercise tested in Safari, seven guide links, a free and Pro comparison and five FAQ entries.
- English and German support and privacy pages explain widget visibility, screen sharing and deletion of copies outside the app. Existing disclosures on iCloud, Game Center and external AI were retained. This is a product review, not legal certification.
- [Directory changes](https://github.com/LottermoserMax/lottermosermax.github.io/commit/1226a0062805b3717285d4326dd30ca2e91341e7) link the overview and add eight URLs to the central sitemap. Both llms.txt files give product context. Existing legal notice exclusions remain in place.

## Public checks

The [central sitemap](https://lottermosermax.github.io/sitemap.xml) has 21 entries and the [app sitemap](https://lottermosermax.github.io/Mnemo/sitemap.xml) has 35. Both parsed successfully and include the canonical English URL. All 35 app entries returned HTTP 200 without a noindex directive in the checked HTML. The CSS and six JPEGs were reachable. SoftwareApplication and FAQPage JSON parsed successfully. The page has one H1 and 18 alternate language references.

## Search visibility snapshot

Both webmaster accounts list the root site. Both URL inspections reported the English product URL as unknown at inspection time. Bing fetched it live and reported no SEO/GEO issues. Bing's last successful central sitemap report was 14 URLs on December 14, before the new deployment. Google reported a failed central sitemap fetch on December 15 despite successful independent HTTP and XML checks.

The central sitemap served HTTP 200 with application/xml. Google’s live test confirmed that the English product URL is available and can be indexed. Check the next successful sitemap read date, the number of discovered URLs and each engine’s URL inspection separately. Technical availability does not guarantee inclusion in a search index or citation by an AI service.
