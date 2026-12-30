# Legacy Housing website prototypes

Homepage design concepts for legacyhousing.com, all in one place.

**Live site:** https://carolinalegacyhousing.github.io/prototype-site/

Open the site to see the overview. Each tab shows one example live, and you can preview it at desktop, tablet or phone width. The arrows at the top step through the examples one at a time, which is handy in a meeting. The "At a glance" table at the bottom of the overview compares what each concept leads with.

| # | Example | Leads with | File |
|---|---------|------------|------|
| 1 | Legacy Blue | A dusk photo and the brand kit | `examples/example-1.html` |
| 2 | Taller. Wider. Better. | The tagline over a dusk photo | `examples/example-2.html` |
| 3 | At home on your land. | Full-screen photography | `examples/example-3.html` |
| 4 | The Plan Book | Floor plans | `examples/example-4.html` |
| 5 | Drawn to scale | The tagline, proven with measurements | `examples/example-5.html` |
| 6 | It starts on steel. | How a Legacy home is built | `examples/example-6.html` |
| 7 | Home in every season | The time of year | `examples/example-9.html` |
| 8 | The whole site | Every page of the site, not only the homepage | `examples/example-10.html` |
| 9 | This is Legacy. | The tagline and the catalog form on one screen | `examples/example-11.html` |
| 10 | Website Punch List | The corrections list and plan for the January 2027 update (a project document, not a concept) | `website-punch-list.html` |

The number is the example's place on the site. File names keep their original numbers, so links sent earlier still work. That is why Examples 7, 8 and 9 live in `example-9.html`, `example-10.html` and `example-11.html`.

Direct links to each example:
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-1.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-2.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-3.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-4.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-5.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-6.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-9.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-10.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-11.html
- https://carolinalegacyhousing.github.io/prototype-site/website-punch-list.html (Website Punch List)

## What's in the repo

```
index.html          Overview page with one tab per example
examples/           One HTML file per example
assets/             Photos, logos and fallback fonts shared by the pages
archive/            Retired prototypes, kept for the record and not shown on the site
README.md           This file
.nojekyll           Tells GitHub Pages to publish the files exactly as they are
```

Every example is one HTML file. Since the speed pass on December 23, 2026 its photos and floorplans live in the shared `assets/` folder and not inside the file, so the first screen opens fast and the rest loads as you scroll. Display fonts are still built into each file. Every page has a "noindex" tag, so search engines won't list these concepts next to the real legacyhousing.com.

The site only works when the `examples` and `assets` folders sit at the top level of the repository, next to `index.html`. If a tab is empty on the live site, check that `examples` is there. If photos are missing, check that `assets` is there.

## Speed

On December 23, 2026 every page was slimmed down. Photos moved out of the pages into `assets/`, pictures below the first screen load only when you scroll to them, the first-screen photo is fetched first, and Google Fonts was replaced by two small local files.

Measured on a simulated phone on a 4G connection (1.6 Mbps). "Ready" means the first screen is fully drawn and the page responds to taps. "First download" is what the phone has to fetch before that:

| Page | First screen ready, before | After | First download, before | After |
|------|----------------------------|-------|------------------------|-------|
| Overview | 2.9 s | 1.0 s | 0.7 MB | 143 KB |
| Example 1, Legacy Blue | 11.2 s | 1.3 s | 2.1 MB | 212 KB |
| Example 2, Taller. Wider. Better. | 12.5 s | 1.6 s | 2.4 MB | 374 KB |
| Example 3, At home on your land. | 19.3 s | 1.7 s | 3.6 MB | 276 KB |
| Example 4, The Plan Book | 20.6 s | 0.8 s | 3.8 MB | 161 KB |
| Example 5, Drawn to scale | 1.1 s | 1.0 s | 0.2 MB | 230 KB |
| Example 6, It starts on steel. | 1.9 s | 0.8 s | 0.5 MB | 211 KB |
| Example 7, Home in every season | 6.0 s | 1.4 s | 1.2 MB | 202 KB |
| Example 8, The whole site | 7.0 s | 0.9 s | 1.2 MB | 166 KB |
| Example 9, This is Legacy. | 1.6 s | 0.7 s | 0.3 MB | 102 KB |

Keep it fast when you change things:

- Put new photos in `assets/` and link to them (`../assets/name.webp` from an example). Do not build photos into the HTML file.
- Give every `<img>` below the first screen `loading="lazy"`.
- A new example that is still one big file with its photos built in will work, but it will load slowly until it is slimmed the same way.
- If another chat edits an example, it should start from the file that is on GitHub now, not from an older copy with the photos built in.

## Publish on GitHub Pages (one time)

1. Upload `index.html`, `README.md`, `.nojekyll` and the `examples` and `assets` folders to the top level of this repository, on the `main` branch. Drag the folders themselves onto the upload page so GitHub keeps them.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**.
4. After a minute or two, the site goes live at the address at the top of this file.

On a free GitHub plan, Pages only works on a public repository. Private repositories need a paid GitHub plan.

## Add a new example

1. Save the file as `examples/example-12.html` (then 13, 14, and so on). File numbers only count up and are never reused, so an old link never opens a different prototype.
2. In `index.html`, find the `EXAMPLES` list near the bottom and add one line for it:

   ```js
   {id:'example-12', name:'Your concept name', file:'examples/example-12.html', shot:null, date:'Dec 23, 2026',
    desc:'One or two sentences about the concept.', tags:['Tag one','Tag two']},
   ```

3. A new tab and an overview card appear on their own. `shot` is the path to a screenshot in `assets/` (about 960 × 600). If it's `null`, the card has no picture.
4. To include it in the "At a glance" table, add a line for it to the `GLANCE` list just below `EXAMPLES`.
5. Upload both files. The live site updates within a minute or two.

## Website Punch List (tab 10)

Added December 30, 2026. Tab 10 is the Website Punch List: the running list of corrections for legacyhousing.com and the plan for the January 2027 website update. It is a project document, not a homepage concept.

- In `index.html` its line in the `EXAMPLES` list carries `doc:true`. That keeps it out of the concept count ("9 complete homepage concepts") and out of the "At a glance" table, and labels its card "Project document".
- The page sits at the top level of the repository, next to `index.html`, with its card picture `website-punch-list.webp`. To update it, upload the new `website-punch-list.html` to the top level. The tab picks it up on its own.
- Like every page here it has a "noindex" tag, but the repository is public, so anyone with the link can read it.

## Retired prototypes

Two concepts were taken off the live overview on December 23, 2026. Their files are kept in `archive/` for the record.

| Was | Name | File |
|-----|------|------|
| Example 7 | Which one is yours? | `archive/example-7.html` |
| Example 8 | Come on in. | `archive/example-8.html` |

They still open by direct link:
- https://carolinalegacyhousing.github.io/prototype-site/archive/example-7.html
- https://carolinalegacyhousing.github.io/prototype-site/archive/example-8.html

`archive/README.md` explains how to bring one back.

## Notes

- These are concepts for review, not the live website. Forms don't send anything, and payment estimators are examples, not loan offers.
- Sizes, beds and baths that come from model numbers still need confirming before anything goes to customers.
- Example 5 uses the floor plan list read from the public catalog on December 17, 2026. Replace it with the approved lineup before launch.
- The construction details in Example 6 come from the features copy used in the other concepts. Confirm them with the plants before launch.
- Example 6's headline is the Taller, Wider, Better mantra. "Wider" is set in Archivo Expanded so it is the widest word, and "Better" is in Yellowtail, an open-source script picked as the closest match to the Legacy logo. If the brand team has the logo's own typeface, swap it in.
- Examples 2 and 5 use the same Yellowtail script for "Better." in their headlines, in white, so all three mantra headlines match.
- Example 7 (Home in every season) picks its season from today's month: winter is December to February, spring March to May, summer June to August and fall September to November. The note at the top and the "Preview a season" bar at the bottom are only for reviewing, and the live site would not have them. The bar's Hide button tucks it into one small button on phone and desktop.
- Example 7 has a link for each season. Add `#spring`, `#summer`, `#fall` or `#winter` to its direct link, for example `examples/example-9.html#fall`.
- Example 7's two fall photos (S-12x40-11RB and H-3272-43A) are existing photos recolored to fall foliage as stand-ins. Replace them with real fall photos before launch. Its feature lines come from the same features copy as the other concepts.
- Example 8 (The whole site) is a prototype of the whole website, not only the homepage. It has ten pages in one file: Home, Floorplans (with a page for each floorplan), Features, Financing, Find a dealer, For business, About, Support, Blog and Contact. It was built from the site diagnosis of December 22, 2026.
- Example 8's 107 floorplans and 89 dealers were read from the public Trove catalog and dealer locator on December 23, 2026. Replace them with the approved lists before launch.
- Example 8's yellow bar and its Presenter notes panel are only for reviewing, and the live site would not have them. The notes list what changed from the live site, and "Show me" jumps to each change.
- Example 8 has a link for each page. Add `#/homes`, `#/features`, `#/financing`, `#/dealers`, `#/business`, `#/about`, `#/support`, `#/blog` or `#/contact` to its direct link, for example `examples/example-10.html#/homes`.
- In Example 8, dashed boxes mark photos and files that still need to be added, and the payment estimator opens with sample numbers, not Legacy prices or rates.
- Example 9 (This is Legacy.) is a hybrid of Example 2 and Example 8, built to load fast. It keeps Example 2's look and tagline headline and Example 8's working pages, and puts the free catalog form on the first screen. Before the speed pass its file was 392 KB, against 3.2 MB for Example 2 and 1.8 MB for Example 8.
- Example 9 uses the same 107 floorplans and 89 dealers as Example 8, read from the public Trove catalog and dealer locator on December 23, 2026. Replace them with the approved lists before launch.
- Example 9's headline is a drawing, not live text, which keeps the file small. The script "Better." matches Examples 2, 5 and 6.
- Example 9 has a link for each page. Add `#/homes`, `#/features`, `#/dealers`, `#/support` or `#/contact` to its direct link, for example `examples/example-11.html#/homes`. `#/home/financing` and `#/home/catalog` jump to those parts of its homepage.
- In Example 9 the payment estimator opens with sample numbers, not Legacy prices or rates, and the catalog form doesn't send anything.
