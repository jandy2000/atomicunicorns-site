# Deploy atomicunicorns.com (Play gate P3 + M8)

For the Principal. Built locally by Ross on 2026-11-12. Nothing has been pushed, and no DNS has changed.
Follows checklist C in `~/StudioOS/ops/gates/PLAY-GATE-FIXES-lunadoku-android-2026-11-12.md`.

Files in this folder: `index.html` (studio page), `app-ads.txt`, `CNAME` (`atomicunicorns.com`), `.nojekyll`, this file.

`app-ads.txt` holds one line. The publisher ID comes from the Lunadoku code (`~/LunadokuAndroid/app/build.gradle.kts:10`, `~/Lunadoku/Lunadoku/Ads/GoogleMobileAdsProvider.swift:10`) and matches the live `https://jandy2000.github.io/app-ads.txt`:

```
google.com, pub-5444028288471622, DIRECT, f08c47fec0942fa0
```

The page says "Atomic Unicorns", never "LLC". The LLC isn't filed yet (DEC-124). Add "LLC" only after it is filed.

## 1. Create the GitHub repo

1. GitHub, signed in as the studio account › **New repository**, name `atomicunicorns-site`.
2. Visibility: **Public**. GitHub Pages on a **private** repo needs a paid plan (Pro, Team or Enterprise). On the free plan the repo must be public (GitHub Docs, "What is GitHub Pages?", https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages, read 2026-11-12). Nothing in this folder is secret.
3. Don't add a README, licence or .gitignore (the repo must start empty).

Don't put this domain on the `jandy2000.github.io` user site repo. That would redirect every nexus-app-pages URL (privacy pages, iOS app-ads.txt) to the new domain.

## 2. Push

```sh
cd ~/AtomicUnicornsSite
git remote add origin https://github.com/<github-account>/atomicunicorns-site.git
git push -u origin main
```

## 3. Turn on Pages with the custom domain

1. Repo › **Settings › Pages** › Build and deployment › Source: **Deploy from a branch**. Branch `main`, folder `/ (root)` › **Save**.
2. Custom domain: `atomicunicorns.com` › **Save**. (The `CNAME` file already says this.)
3. Verify the domain so no one else can claim it: your profile › **Settings › Pages › Add a domain** › `atomicunicorns.com`. GitHub shows a TXT record (host `_github-pages-challenge-<github-account>`, a value to copy). Add it at Hover in step 4, then click **Verify**.

## 4. Hover DNS (atomicunicorns.com › DNS)

Source for the A and AAAA addresses: GitHub Docs, "Managing a custom domain for your GitHub Pages site", https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site (read 2026-11-12; the 8 addresses below were taken from that page that day).

Remove:
- Any parked or holding record for `@` (an A or CNAME pointing at Hover's parked page).
- Any Hover **forwarding** on the domain (turn it off).

Add:

| Type | Host | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `<github-account>.github.io` |
| TXT | `_github-pages-challenge-<github-account>` | the value GitHub showed in step 3.3 |

**Keep, don't touch:**
- The Titan **MX** records (`mx1.titan.email`, `mx2.titan.email`). Without them, mail to the domain stops.
- Any other Titan records (SPF/DKIM TXT) and the `google-site-verification` TXT record.

Don't add a wildcard (`*`) record: GitHub warns it lets others take over subdomains.

## 5. HTTPS

Wait for DNS (minutes to a few hours). Then repo › **Settings › Pages**: when the certificate is ready, tick **Enforce HTTPS**. If the box is greyed out, wait and reload. It can take up to 24 hours.

## 6. Verify P3 and M8 (no sign-in needed)

```sh
# DNS points at GitHub, MX still Titan
dig +short atomicunicorns.com A
dig +short atomicunicorns.com AAAA
dig +short atomicunicorns.com MX        # expect mx1/mx2.titan.email

# P3: the site is live over HTTPS
curl -sI https://atomicunicorns.com | head -1            # expect HTTP/2 200
curl -s https://atomicunicorns.com | grep -o '<title>[^<]*</title>'   # expect <title>Atomic Unicorns</title>
curl -sI http://atomicunicorns.com | grep -i '^location'  # expect https://atomicunicorns.com/

# M8: app-ads.txt at the root, plain text, the one line
curl -sI https://atomicunicorns.com/app-ads.txt | grep -iE '^(HTTP|content-type)'   # expect 200, text/plain
curl -s https://atomicunicorns.com/app-ads.txt
# expect exactly: google.com, pub-5444028288471622, DIRECT, f08c47fec0942fa0

# The old pages still work
curl -s -o /dev/null -w '%{http_code}\n' https://jandy2000.github.io/nexus-app-pages/lunadoku/privacy.html   # expect 200
curl -s -o /dev/null -w '%{http_code}\n' https://jandy2000.github.io/app-ads.txt                              # expect 200
```

When those pass, tell Ross: P3 flips to PASS on the code side.
M8 flips to PASS only after AdMob shows **Verified**: AdMob › Apps › Lunadoku (Android) › App settings › link to the Play listing (which names `https://atomicunicorns.com` as its website) › **app-ads.txt** tab › **Check for updates**. AdMob can take up to 24 hours to crawl. Send Ross a screenshot.
