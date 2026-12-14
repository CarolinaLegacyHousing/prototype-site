# Legacy Housing website prototypes

Homepage design concepts for legacyhousing.com, all in one place.

**Live site:** https://carolinalegacyhousing.github.io/prototype-site/

Open the site to see the overview. Each tab shows one example live, and you can preview it at desktop, tablet or phone width.

| # | Example | File |
|---|---------|------|
| 1 | Legacy Blue | `examples/example-1.html` |
| 2 | Taller. Wider. Better. | `examples/example-2.html` |
| 3 | At home on your land. | `examples/example-3.html` |
| 4 | The Plan Book | `examples/example-4.html` |

Direct links to each example:
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-1.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-2.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-3.html
- https://carolinalegacyhousing.github.io/prototype-site/examples/example-4.html

## What's in the repo

```
index.html          Overview page with one tab per example
examples/           One HTML file per example
README.md           This file
.nojekyll           Tells GitHub Pages to publish the files exactly as they are
```

Every example is a single HTML file, and all of its photos, floorplans and logos are built into the file. There are no image folders to keep in sync. Every page has a "noindex" tag, so search engines won't list these concepts next to the real legacyhousing.com.

## Publish on GitHub Pages (one time)

1. Upload `index.html`, `README.md`, `.nojekyll` and the `examples` folder to the top level of this repository, on the `main` branch.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**.
4. After a minute or two, the site goes live at the address at the top of this file.

On a free GitHub plan, Pages only works on a public repository. Private repositories need a paid GitHub plan.

## Add a new example

1. Save the file as `examples/example-5.html` (then 6, 7, and so on).
2. In `index.html`, find the `EXAMPLES` list near the bottom and add one line for it:

   ```js
   {id:'example-5', name:'Your concept name', file:'examples/example-5.html', shot:null, date:'Dec 15, 2026',
    desc:'One or two sentences about the concept.', tags:['Tag one','Tag two']},
   ```

3. A new tab and an overview card appear on their own. `shot` can hold a screenshot as a data URI. If it's `null`, the card has no picture.
4. Upload both files. The live site updates within a minute or two.

## Notes

- These are concepts for review, not the live website. Forms don't send anything, and payment estimators are examples, not loan offers.
- Sizes, beds and baths that come from model numbers still need confirming before anything goes to customers.
