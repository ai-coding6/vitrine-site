# Add new Movement — URBAN REVIVO, Senayan City (August 2026)

One new Movement entry for the running record. It follows the established Movement pattern, matching the editorial register, HTML structure and styling of the existing Movement pages exactly. Use the **Marimekko** page as the template, because it is a recent Movement that already has a hero photo with a Wikimedia Commons credit.

Checked against the live repo (`ai-coding6/vitrine-site`, last commit f50d722, 10 Oct 2026) on 10 Dec 2026.

---

## Editor's notes — read before launching (don't paste these into the site)

1. **Operator.** No source names an Indonesian distributor or PT entity. The brand announces the opening in its own name, quoting its founder and its international CEO. The copy says only that "no Indonesian distributor appears in the announcement", which is accurate. If you want to name the operating entity, confirm with URBAN REVIVO Indonesia PR first.
2. **Primary verification line.** The Sources block says "Primary verification by Vitrine, December 2026" to match house style. Only keep it if you (or someone at Vitrine) have checked the store or the release yourselves.
3. **Where it sits.** The site's Movements, newest first, are: Charlotte Tilbury (Sep 2026), MCM (Sep 2026), Marimekko (Summer 2026), COS, Golden Goose, Armani Beauty (Apr 2026), Frank & co. (Mar 2026), Byredo (Feb 2026). URBAN REVIVO opened on 21 August 2026, so it goes **after MCM and before Marimekko** on the listing page. On the homepage it replaces Marimekko as the third entry (see Step 5). If you'd rather show it first because it's the newest piece published, tell Claude Code at Step 2.
4. **Photos.** Both photos are from Wikimedia Commons and both are **CC0 1.0** (public domain): free to use, including commercially, with no attribution legally required. The captions credit the photographers anyway, in the same style as the Marimekko caption.
   - Lead: by **BDKOWM mICeZ 528**, taken 15 Aug 2024 at DaXin Metro Mall, Zhongshan. https://commons.wikimedia.org/wiki/File:GD_%E5%BB%A3%E6%9D%B1_Guangdong_%E4%B8%AD%E5%B1%B1_Zhongshan_%E7%9F%B3%E6%AD%A7_Shiqi_%E8%93%AE%E5%93%A1%E6%9D%B1%E8%B7%AF_LianYuan_East_Road_%E5%A4%A7%E4%BF%A1%E6%96%B0%E9%83%BD%E5%8C%AF%E5%95%86%E5%A0%B4_DaXin_Metro_Mall_clothing_shop_Urban_Revivo_August_2024_R12S.jpg
   - Body: by **Romanic Mira Angela**, taken 7 Jun 2024 at Yanlord Dream Centre, Longgang, Shenzhen. https://commons.wikimedia.org/wiki/File:SZ_%E6%B7%B1%E5%9C%B3_Shenzhen_%E9%BE%8D%E5%B4%97_Longgang_%E4%BB%81%E6%81%86%E5%A4%A2%E4%B8%AD%E5%BF%83_Yanlord_Dream_mall_clothing_shop_Urban_Revivo_June_2024_R12S_01.jpg
5. **Neither photo is the Senayan City store.** Both captions say where they were taken, so readers aren't misled. Swap either one for a Senayan City photo if you get one.
6. **Image files.** Save both into the `vitrine-site` folder next to this brief before launching. Claude Code moves them to the right place in Step 3.
   - `urban-revivo-zhongshan-2024.jpg`: 1600 × 1116 px, about 210 KB (lead)
   - `urban-revivo-shenzhen-window-2024.jpg`: 1600 × 1136 px, about 240 KB (body)

---

## How to launch Claude Code (Mac Terminal, site on the Lexar SSD)

1. In Finder, save this file **and both images** straight into the `vitrine-site` folder on the Lexar drive (the folder with `index.html`, `sitemap.xml` and the `movements` folder in it).
2. Open **Terminal** and go to the site folder:

```bash
cd "/Volumes/Lexar SSD/Projects/Vitrine Asia/Website/vitrine-site"
ls        # should list index.html, sitemap.xml, movements, and the 3 new files
claude
```

3. Once Claude Code launches, paste:

```
Read claude-code-add-movement-urban-revivo.md and proceed.
```

Keep the Lexar drive plugged in the whole time Claude Code and `npm run dev` are running.

---

## Editorial register reminder

The Vitrine Movement voice (matching the existing Movement pages):

- Opens with the surface story (the press-release reading)
- Pivots to the structural story (operator / format / portfolio architecture)
- Names actors precisely (brand names, mall names with floor levels)
- Has one pull quote that sums up the structural argument
- Closes with a forward-looking line on what it means for the market
- Ends with `— V` endmark
- Includes verified Sources block at the bottom

The piece below has been written in this register.

---

## STEP 1 — Survey existing Movements files

Before writing anything, view these files so you understand the exact pattern to match:

1. `/movements/index.html`: the listing page. Confirm the order is Charlotte Tilbury, MCM, Marimekko, COS, Golden Goose, Armani Beauty, Frank & co., Byredo.
2. `/movements/marimekko-plaza-senayan-first-store/index.html`: **the structural template**. Note the `<figure class="article__hero">` block at the top of `.article__body`, the `article__hero-caption` with its inline photo credit, the `has-drop-cap` first paragraph, the pull quote, endmark, sources block and related-movements section.
3. `/sitemap.xml`: the existing Movement entry pattern.
4. `/index.html`: the homepage "From the floor" section (currently Charlotte Tilbury, MCM, Marimekko).
5. `/assets/movements/`: the image folders (one per Movement, e.g. `marimekko/`). Check the Marimekko image is actually there. If any image in `/assets/movements/` is missing, **STOP and tell me**: the folder copy is incomplete.
6. Check that `urban-revivo-zhongshan-2024.jpg` and `urban-revivo-shenzhen-window-2024.jpg` are in the `vitrine-site` root.

Report what you find. **STOP.** Wait for my OK to continue.

---

## STEP 2 — Add to /movements/index.html listing page

The entries are in reverse order by event date. Insert the new entry **between the MCM entry (September 2026) and the Marimekko entry (Summer 2026)**. Match the existing markup pattern exactly.

```html
<li>
  <a href="/movements/urban-revivo-senayan-city-flagship" class="movement">
    <div class="movement__meta">
      <span class="movement__date">August 2026</span>
      <span class="movement__category">Brand Entry · Contemporary Fashion</span>
    </div>
    <div class="movement__body">
      <h2 class="movement__headline">URBAN REVIVO enters Indonesia with a 3,000-square-metre flagship at Senayan City</h2>
      <p class="movement__dek">The Guangzhou fashion house skips the test store. Its first Indonesian door is one of the largest it runs in Southeast Asia, and it completes the brand's presence across the region's six major markets.</p>
      <span class="movement__read">Read the note →</span>
    </div>
  </a>
</li>
```

**Show me the diff** of the listing page before saving. **STOP.**

---

## STEP 3 — Create detail page: /movements/urban-revivo-senayan-city-flagship/index.html

Copy the Marimekko page exactly, then swap content as below. Do not change the styling, layout classes, breadcrumb structure, `og:image` (keep the Vitrine wordmark, as on every other Movement), sources block format, related-movements section, or `— V` endmark.

**Content to populate:**

- **Page title:** `URBAN REVIVO enters Indonesia with a 3,000-square-metre flagship at Senayan City — Vitrine`
- **Meta description:** `URBAN REVIVO opens its first Indonesian flagship on Senayan City Level 2: 3,000.95 square metres, one of the brand's largest stores in Southeast Asia, and its largest investment in Indonesia to date.`
- **OG title:** `URBAN REVIVO enters Indonesia with a 3,000-square-metre flagship at Senayan City`
- **OG description:** Same as meta description
- **`article:published_time`:** `2026-08-21`
- **Canonical URL:** `https://vitrineasia.com/movements/urban-revivo-senayan-city-flagship`
- **Breadcrumb current:** `URBAN REVIVO at Senayan City`
- **Article meta date:** `August 2026`
- **Article meta categories (split):** `Brand Entry` · `Contemporary Fashion`
- **Article title (`<h1>`):** `URBAN REVIVO enters Indonesia with a 3,000-square-metre flagship at Senayan City`
- **Article dek:** `The Guangzhou fashion house skips the test store. Its first Indonesian door is one of the largest it runs in Southeast Asia, and it completes the brand's presence across the region's six major markets.`
- **Byline:** `By <strong>Vitrine Editorial</strong> · Filed from Jakarta`

**Images.** Create the folder `/assets/movements/urban-revivo/` and move both image files into it from the `vitrine-site` root.

**Lead photo**: replaces the Marimekko hero, in the same position (top of `.article__body`, before the drop-cap paragraph), with the same markup:

```html
<figure class="article__hero">
  <img
    src="/assets/movements/urban-revivo/urban-revivo-zhongshan-2024.jpg"
    alt="Entrance and window display of an URBAN REVIVO store in a shopping mall, with the brand name lit above the doorway"
    width="1600"
    height="1116"
    loading="eager"
  >
  <figcaption class="article__hero-caption">
    An URBAN REVIVO store at DaXin Metro Mall, Zhongshan, Guangdong, in August 2024; the Senayan City flagship is not pictured. Photo: BDKOWM mICeZ 528, via Wikimedia Commons, CC0 1.0.
  </figcaption>
</figure>
```

**Body** (the first paragraph keeps `class="has-drop-cap"` like the template; the rest are plain `<p>`):

```
URBAN REVIVO, the Guangzhou-founded fashion brand, opened its first Indonesian flagship on the second floor of Senayan City on 21 August 2026. The store measures 3,000.95 square metres, among the largest in the brand's Southeast Asian network, and brings womenswear, menswear, denim and accessories together under one roof. The company calls it its largest investment in Indonesia to date. Founder and chief executive Leo Li described Senayan City as "a new benchmark" for how the brand welcomes customers.

The structural point is the order of operations. URBAN REVIVO did not open a test store. Indonesia was the last of Southeast Asia's six major markets to receive the brand. It already trades in Singapore, Malaysia, Thailand, Vietnam and the Philippines, and added nine stores across those five markets in 2024 alone. When it finally came to Jakarta, it did not start small: the first door is one of the biggest rooms it runs in the region. No Indonesian distributor appears in the announcement. The opening is presented in URBAN REVIVO's own name, with its founder and Vivian Chen, chief executive of its international business unit, as the voices of the launch.
```

**Pull quote** (same `<blockquote class="article__pullquote">` markup as the template):

```
Indonesia was the gap in the map, and URBAN REVIVO closed it with one of the largest stores it runs in the region instead of a test store.
```

**Closing paragraph 1** (after the pull quote):

```
The store is laid out as a series of rooms rather than a single floor. A curved, woven-textured façade with backlit gold lighting and a sculptural UR monogram leads to colour-blocked womenswear fixtures, a cobalt-blue denim room under a glowing tiled ceiling, a softer wood-slatted youth section, and a menswear area finished in raw-edged travertine-look stone and walnut. Inside the retail floor there is an ice cream corner by Carnival, and there are separate fitting-room lounges for women and men. These features are built to keep customers in the store, not to move them through it quickly.
```

**Body photo** (between closing paragraph 1 and closing paragraph 2). Reuse the same `article__hero` classes so it picks up the existing styles; no new CSS is needed:

```html
<figure class="article__hero">
  <img
    src="/assets/movements/urban-revivo/urban-revivo-shenzhen-window-2024.jpg"
    alt="Shop window with three mannequins in pink and purple summer prints, set against large sand-coloured fan-shaped sculptures"
    width="1600"
    height="1136"
    loading="lazy"
  >
  <figcaption class="article__hero-caption">
    A window display at the URBAN REVIVO store in Yanlord Dream Centre, Longgang, Shenzhen, in June 2024; not the Jakarta store. Photo: Romanic Mira Angela, via Wikimedia Commons, CC0 1.0.
  </figcaption>
</figure>
```

**Closing paragraphs 2 and 3:**

```
For Senayan City, the flagship gives the mall a destination-scale international fashion tenant at a moment when Plaza Indonesia has drawn much of the year's luxury attention. It is a reminder that Jakarta's malls are competing for international names at the contemporary tier as well as at the top.

The open question is what follows the flagship. A first store of 3,000 square metres sets the benchmark every later Indonesian door will be measured against. It also signals that the Chinese contemporary brands now going global intend to compete in Jakarta on space and experience, not only on price.
```

**Endmark:** `— V` (same `.article__endmark` markup as the template)

**Sources block** (same `.article__sources` markup):

```
What's New Indonesia (24 August 2026); Popbela; Sugar &amp; Cream (27 August 2026); Retail Insight Network (6 January 2025); URBAN REVIVO opening statements. Primary verification by Vitrine, December 2026.
```

**Related movements section** (same markup as the template): link to **COS** (April 2026 · Brand Entry · Contemporary Fashion) and **MCM** (September 2026 · Brand Format · Luxury Fashion), copying their titles, dates and categories exactly from the listing page.

**Show me the diff** before saving. **STOP.**

---

## STEP 4 — Update /sitemap.xml

Add one new URL after the MCM entry and before the Marimekko entry, matching the existing Movement entries:

```xml
<url>
  <loc>https://vitrineasia.com/movements/urban-revivo-senayan-city-flagship</loc>
  <lastmod>2026-12-10</lastmod>
  <changefreq>monthly</changefreq>
  <priority>0.7</priority>
</url>
```

Also update the `/movements` listing URL's `<lastmod>` to `2026-12-10`. **Show me the diff. STOP.**

---

## STEP 5 — Update homepage "From the floor" section

The section shows 3 entries, in the same order as the listing page. Currently: Charlotte Tilbury, MCM, Marimekko.

After the update:

1. **Charlotte Tilbury** (September 2026)
2. **MCM** (September 2026)
3. **URBAN REVIVO** (August 2026): replaces Marimekko

Use the homepage's own markup (it uses `<h3 class="movement__headline">`, not `<h2>`), with the same date, category, headline and dek as Step 2. Marimekko drops off the homepage but stays on the /movements listing page.

**Show me the diff. STOP.**

---

## STEP 6 — Local verification

After all files are saved, run `npm run dev` and check:

1. **Listing page:** `http://localhost:8080/movements`. The new entry sits between MCM and Marimekko with the correct date, category and dek.
2. **Detail page:** `http://localhost:8080/movements/urban-revivo-senayan-city-flagship`. The full article renders, the breadcrumb works, the first paragraph has its drop cap, the pull quote is styled correctly, and the sources block and related movements are at the bottom.
3. **Lead photo:** it loads above the first paragraph in the same style as the Marimekko hero, and the caption reads correctly.
4. **Body photo:** it sits between the design paragraph ("The store is laid out…") and the Senayan City paragraph, styled the same way as the lead photo, and doesn't break the text column on mobile.
5. **Homepage:** `http://localhost:8080/`. "From the floor" shows Charlotte Tilbury, MCM, URBAN REVIVO.
6. **Sitemap:** `http://localhost:8080/sitemap.xml`. The new URL is present.
7. **Click-through and cross-links:** the new card opens the detail page, and the related-movements links go to COS and MCM.
8. **Character check:** `&amp;` renders as "&" in the Sources block.

**STOP** for my final OK before commit.

---

## STEP 7 — Commit message proposal

When I OK the verification, propose this commit message for GitHub Desktop:

> Add Movement: URBAN REVIVO Senayan City flagship (August 2026), with photos

The commit should include: the new page, the two images in `/assets/movements/urban-revivo/`, `movements/index.html`, `index.html` and `sitemap.xml`. Leave the two `.jpg` files out of the site root (they'll have been moved) and don't commit `.DS_Store` files.

Wait for my explicit OK before I commit and push via GitHub Desktop. **Don't run any git commands yourself.**

---

## Rules

- Match the Marimekko page exactly for HTML structure, classes, hero figure, drop cap, pull quote styling, sources block format, endmark, and related-movements section
- Don't reorder or restyle existing Movements
- Don't change the editorial register of the body copy supplied. Paste it as-is; the only HTML needed is wrapping each paragraph in `<p>` tags, the pull quote in `<blockquote class="article__pullquote">`, and the two `<figure>` blocks exactly where Step 3 places them
- Show me the diff at every STOP marker
- Don't push without my explicit OK

---

## Fact sheet (for the editor, not for the page)

| Claim in copy | Source |
|---|---|
| Opened 21 Aug 2026, Senayan City 2nd floor, 3,000.95 sqm | What's New Indonesia; Popbela; Sugar & Cream |
| Among UR's largest in Southeast Asia; largest investment in Indonesia to date | What's New Indonesia; Popbela |
| Womenswear, menswear, denim, accessories; youth section | What's New Indonesia; Sugar & Cream |
| Leo Li (founder and CEO): "a new benchmark" | What's New Indonesia |
| Vivian Chen, CEO of International Business Unit | Popbela; Sugar & Cream |
| Already in Singapore, Malaysia, Thailand, Vietnam, the Philippines; 500+ stores globally | Popbela |
| Nine new stores across those five markets in 2024 | Retail Insight Network (6 Jan 2025) |
| Façade, cobalt denim room, travertine-look/walnut menswear, navy/olive/mustard palette | What's New Indonesia; Sugar & Cream; Popbela |
| Carnival ice cream corner; separate fitting-room lounges for women and men | What's New Indonesia; Sugar & Cream; Popbela |
| No local distributor named | None of the four sources names one (see note 1) |
| Guangzhou-founded | Brand HQ listed in Guangzhou (Fashion Model Directory); widely reported |
| Lead photo: URBAN REVIVO, DaXin Metro Mall, Zhongshan, 15 Aug 2024; by BDKOWM mICeZ 528; CC0 1.0 | Wikimedia Commons file page, checked 10 Dec 2026 |
| Body photo: URBAN REVIVO window, Yanlord Dream Centre, Longgang, Shenzhen, 7 Jun 2024; by Romanic Mira Angela; CC0 1.0 | Wikimedia Commons file page, checked 10 Dec 2026 (image matched to the attachment) |
