# wavde.github.io

Source for my personal site: [wavde.github.io](https://wavde.github.io).

Plain HTML + CSS, no build step, no frameworks or external scripts. Edit
`index.html` or `styles.css` and push; GitHub Pages serves it automatically.

## Layout

- `index.html`: the home page, mobile-first. In order: an intro (headshot,
  full name, role, the point of view set large as a quote from
  *Which number supports which decision*, a short bio, profile links),
  **Writing** (three picks, then every essay in collapsible groups),
  **Selected work** (six cards), **More work** (every other project as a
  compact row, grouped by theme under the `#ai`, `#causal`, `#marketing`,
  `#forecasting` and `#product` anchors), **For fun** and **Contact**. Each
  card has one chart, a one-line context, a one-sentence takeaway whose numbers
  are quoted from that repo's README or results page, and links to the
  results, code and essay.
- `styles.css`: shared by both pages. Newsreader (serif) for names, headings
  and prose; Inter (sans) for labels, links and controls. Light and dark follow
  `prefers-color-scheme`; text meets WCAG AA in both. Links and buttons keep a
  44px touch target.
- `assets/fonts/`: self-hosted variable WOFF2 files, subset to Latin with
  `fontTools` (`pyftsubset`-style) from the
  [Google Fonts](https://github.com/google/fonts) sources. Inter is limited to
  weights 400 to 700 at its text optical size (31 KB); Newsreader roman keeps its
  optical-size axis with weights 400 to 600 (95 KB); Newsreader italic is a single
  400 weight (66 KB) and only loads where italics appear. Both families are
  under the SIL Open Font License 1.1; the licenses are in
  `assets/fonts/OFL-*.txt`.
- `demand-forecasting.html`: the long-form forecasting write-up.
- `assets/thumb-*.svg`: original thumbnails. Bar and line charts plot only
  numbers published in the linked repo; the rest are labelled illustrations.
  They follow `prefers-color-scheme` on their own. The six on the home page use
  12.5px+ type so they stay legible on a phone; the others are older and unused.
- `assets/demand-forecasting/`: figures copied from
  [wavde/demand-forecasting](https://github.com/wavde/demand-forecasting).
- `robots.txt`, `sitemap.xml`: update the URLs here if the domain changes.
- `.github/checks/consistency.py`: checks that the essay list and themes match
  [wavde/wavde](https://github.com/wavde/wavde/tree/main/writing), that every count
  quoted about another repo (case studies, SQL problems, games) and the PyPI version are
  current, that links resolve, and that no file has an em or en dash. It runs on every
  push and weekly; the same script runs in wavde/wavde.

`assets/headshot.jpg` is the intro photo and the social preview image: a
480×480 JPEG with its metadata stripped and everything outside the circle
filled with the light page background. To replace it, keep the same name and
size. `assets/headshot-round.png` is the same photo at 320×320 with a
transparent background outside the circle; the GitHub profile README
([wavde/wavde](https://github.com/wavde/wavde)) embeds it by URL so it looks
right in GitHub's light and dark themes. Keep that path stable.

`/games/` and `/curiosity-lab/` are served by the
[games](https://github.com/wavde/games) and
[curiosity-lab](https://github.com/wavde/curiosity-lab) repos' own Pages sites.
Don't add `games/` or `curiosity-lab/` folders here, or they will shadow them.

## Local preview

Open `index.html` directly in a browser, or run a one-liner server:

```powershell
python -m http.server 8000
# then visit http://localhost:8000
```

## Custom domain (wavde.sh, not set up yet)

The site is served at `wavde.github.io` until these steps are done. Don't add a
`CNAME` file or set a custom domain in Pages settings before step 1, or the
site will point at a domain that doesn't resolve.

DNS values below are from GitHub's docs,
[Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site),
checked in November 2026. Re-check them before you start.

1. **Buy the domain** (`wavde.sh`) from a registrar that sells `.sh`.
2. **Verify the domain with GitHub first**, to prevent takeover: GitHub
   profile **Settings → Pages → Add a domain**, enter `wavde.sh`, add the TXT
   record GitHub shows (`_github-pages-challenge-wavde.wavde.sh`) at your DNS
   provider, then click **Verify**. See
   [Verifying your custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages).
3. **Set the custom domain on this repo**: **Settings → Pages → Custom
   domain**, enter `wavde.sh`, **Save**. When publishing from a branch, this
   commits a `CNAME` file containing `wavde.sh` to the repo root (or add that
   file yourself). GitHub recommends adding the domain here before creating the
   DNS records.
4. **Create the DNS records** at your DNS provider. If the provider created
   default (parking) `A`, `AAAA`, `ALIAS`/`ANAME` or `www` records, remove those
   first; keep `NS`, `SOA`, `MX` and other `TXT` records. Don't use wildcard
   records.

   | Type | Name | Value |
   |---|---|---|
   | `A` | `@` | `185.199.108.153` |
   | `A` | `@` | `185.199.109.153` |
   | `A` | `@` | `185.199.110.153` |
   | `A` | `@` | `185.199.111.153` |
   | `AAAA` | `@` | `2606:50c0:8000::153` |
   | `AAAA` | `@` | `2606:50c0:8001::153` |
   | `AAAA` | `@` | `2606:50c0:8002::153` |
   | `AAAA` | `@` | `2606:50c0:8003::153` |
   | `CNAME` | `www` | `wavde.github.io` |

   If the provider supports `ALIAS` or `ANAME` at the apex, you can use a single
   `ALIAS`/`ANAME` record for `@` pointing to `wavde.github.io` instead of the
   `A` and `AAAA` records. The `www` CNAME must point to `wavde.github.io`, not
   to the apex and not to a repo path.
5. **Check DNS** (changes can take up to 24 hours):

   ```powershell
   Resolve-DnsName wavde.sh -Type A
   Resolve-DnsName wavde.sh -Type AAAA
   Resolve-DnsName www.wavde.sh -Type CNAME
   ```

6. **Enforce HTTPS**: once the certificate is issued, tick **Enforce HTTPS** in
   **Settings → Pages**. It can take a while to become available after DNS
   resolves.
7. **Update the site's own URLs** from `https://wavde.github.io/` to
   `https://wavde.sh/`: `canonical`, `og:url` and the JSON-LD `url` in
   `index.html`, the same tags in `demand-forecasting.html`, every `<loc>` in
   `sitemap.xml`, and the `Sitemap:` line in `robots.txt`.

Side effect to expect: a custom domain on a user site also applies to that
account's project sites that have no domain of their own, so the games and
curiosity-lab sites will be served at `wavde.sh/games/` and
`wavde.sh/curiosity-lab/`
([docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-a-custom-domain-across-multiple-repositories)).
After switching, check that the existing `wavde.github.io/...` links from other
repos still land on the right pages.
