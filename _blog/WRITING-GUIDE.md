# How to write a weekly blog post

Used by the weekly scheduled task. A person can follow it too.

## Where posts live
Posts are entries in the `POSTS` array in `index.html` (search for `const POSTS=[`).
Each entry: `{id:"post-short-name",tag:"Tag",title:"...",sum:"one-line summary",body:\`...html...\`}`.
**Add new posts at the top of the array** so the newest shows first on the Heat Pump Tips page.
Nothing else needs to change: the card grid and the post page are built from the array.
Also update `<lastmod>` in `sitemap.xml` to the publish date.

## Audience, tone and length
- Homeowners in the Rutland County / Poultney area of Vermont, mostly non-technical.
- Friendly, plain, practical. Short sentences. No jargon without a one-line explanation. No hype, no scare tactics.
- About 200 to 350 words. Match the existing posts: a 1 to 2 sentence intro `<p>`, then 2 to 4 `<h2>` sections with short `<p>` or `<ul><li>` lists.
- End with one short line inviting them to call or text (the page adds the phone button automatically; don't add another).
- Tags in use: Maintenance, Do it yourself, Winter, Summer, Samsung, Mitsubishi, Daikin, Industry news, Innovation, How it works. Pick one.
- Use only `<p>`, `<h2>`, `<ul>`, `<li>`, `<b>`. No images, no outside links. Escape any backtick; avoid `${`.

## Accuracy
- Search the web for anything factual that could have changed (regulations, model features, specs, rebates) and only state what current sources support.
- Don't name prices, rebate amounts or specific product models unless verified, and prefer to leave them out.
- Don't promise warranty terms; say "check your warranty" or "usually".
- Never invent customer stories, quotes or statistics.

## Each run
1. Take the first unchecked topic in `_blog/TOPICS.md`.
2. Write the post into `index.html` as above, update `sitemap.xml`.
3. Check the topic off in `TOPICS.md` with the date and post id.
4. Commit on a new branch `blog/<post-id>` and open a pull request to `main` titled `Blog: <title>` for Nick's review. Do not merge.
