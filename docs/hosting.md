# Website hosting

[aljazkovac.com](https://aljazkovac.com/) is a static Jekyll site hosted on GitHub Pages. The [Build and Deploy workflow](../.github/workflows/pages-deploy.yml) builds, checks, and deploys changes pushed to `main`.

## Domain and DNS

The repository's GitHub Pages settings use `aljazkovac.com` as the custom domain and enforce HTTPS. The Jekyll [site configuration](../_config.yml) uses `https://aljazkovac.com` for generated URLs.

Cloudflare hosts DNS for the domain.

| Type | Name | Value and purpose |
| --- | --- | --- |
| A | `@` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. Each address has its own DNS-only record for the root domain. |
| CNAME | `www` | `aljazkovac.github.io`, DNS only. GitHub Pages redirects `www.aljazkovac.com` to the root domain. |
| TXT | `_github-pages-challenge-aljazkovac` | The GitHub-issued ownership verification value. Keep the record in Cloudflare to retain verification. |

GitHub Pages handles the legacy `aljazkovac.github.io` redirects. Keep published article paths stable so old links continue to reach the corresponding pages.

## Migration history

### 4 December 2026

Moved the site to `aljazkovac.com` on the existing GitHub Pages deployment. Verified domain ownership, configured Cloudflare DNS, enabled HTTPS enforcement, and updated the site URL used in canonical links, the sitemap, and the feed.

The existing homepage and all 16 article links reached the corresponding pages on the new HTTPS domain. All article links redirected directly. The old homepage took an extra hop through a cached HTTP redirect before upgrading to HTTPS.

[Linear issue AK-5](https://linear.app/aljazkovac/issue/AK-5/move-website-to-aljazkovaccom) · [Migration PR #12](https://github.com/aljazkovac/aljazkovac.github.io/pull/12) · [Successful deployment](https://github.com/aljazkovac/aljazkovac.github.io/actions/runs/47428215372)
