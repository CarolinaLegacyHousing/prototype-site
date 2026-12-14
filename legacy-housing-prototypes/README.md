# Legacy Housing website prototypes

Homepage design concepts for legacyhousing.com, all in one place.

Open `index.html` to see the overview. Each tab shows one example live, and you can preview it at desktop, tablet or phone width.

## What's in the repo

```
index.html          Overview page with one tab per example
examples/
  example-1.html    Example 1: Legacy Blue (images built in)
  example-2.html    Example 2: Taller. Wider. Better. (images built in)
README.md
```

Every example is a single HTML file, and all of its photos and logos are built into the file as data URIs. Each file works when you open it from disk, attach it to an email or host it on GitHub Pages, with no image folders to keep in sync.

## Add a new example

1. Save the file as `examples/example-3.html` (then `example-4.html`, and so on).
2. In `index.html`, find the `EXAMPLES` list near the bottom and add one line for it:

   ```js
   {id:'example-3', name:'Your concept name', file:'examples/example-3.html', shot:null, date:'Dec 14, 2026',
    desc:'One or two sentences about the concept.', tags:['Tag one','Tag two']},
   ```

3. A new tab and an overview card appear on their own. `shot` can hold a screenshot as a data URI. If it's `null`, the card has no picture.

When an example's `file` is `null`, its tab shows a "not added yet" note in place of the page.

## Publish on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. The site goes live at `https://<your-account>.github.io/<repository-name>/`.

## Notes

- Example 1's sizes, beds and baths come from each model number. Confirm them before any example goes public.
- The forms in the examples don't send anything yet. They're concepts.
