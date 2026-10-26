## Hosting: Cloudflare Worker (moved off Vercel, 2026-10-26)
- Runtime: Worker via OpenNext (`@opennextjs/cloudflare` 1.20.x, next 15.5.x); worker name `solace-2025-landing-page`; bindings: ASSETS, IMAGES (`images.binding`); incremental cache: `static-assets-incremental-cache` (all pages static, no revalidate). No crons, no server secrets.
- Hostnames (production, all under zone `solace.com.tr`): `www.solace.com.tr` (served by the Worker), `solace.com.tr` (308 to www, as on Vercel). Worker URL for testing: https://solace-2025-landing-page.lumiostudio.workers.dev.
- Status 2026-10-26: Worker deployed and verified on workers.dev (/tr, /en, robots, sitemap, 404 behave like production). The zone `solace.com.tr` is PENDING in our Cloudflare (nameservers julissa/lou), so DNS is NOT cut over. Production still resolves through Vercel DNS until the owner switches the nameservers.
- CUTOVER (run once the zone is ACTIVE; the script skips hosts on non-active zones, so it is safe to run early):
  `python3 -I ~/dev/work/lumio-studio/scripts/cf-migrate/cutover.py solace-2025-landing-page www.solace.com.tr solace.com.tr=www.solace.com.tr`
  Then verify: `curl --resolve www.solace.com.tr:443:104.16.0.1 https://www.solace.com.tr/tr` returns the title "Ana Sayfa | Konuşma Kolaylığında Teknoloji"; `curl -I --resolve solace.com.tr:443:104.16.0.1 https://solace.com.tr/` returns a 301 to www. Allow ~1 min (421/522 meanwhile). Rollback per host: detach the custom domain and re-add the Vercel record (CNAME `cname.vercel-dns.com`, DNS-only).
- Deploy: `CI=1 pnpm exec opennextjs-cloudflare build </dev/null` then `CI=1 pnpm exec opennextjs-cloudflare deploy </dev/null` (pnpm; Cloudflare account m.semihbabacan@gmail.com). Deploying updates production once the hostnames are attached.
- Secrets: none required. `NEXT_PUBLIC_APP_URL` is only read by the unused `absoluteUrl()` helper in `src/lib/utils.ts`.
- og:image: `SITE_URL = 'https://www.solace.com.tr'` + `metadataBase` in `src/app/[locale]/layout.tsx` (without it Next fell back to `http://localhost:3000`).
- Rollback of the whole move: point DNS back to Vercel; the Vercel project still exists until the owner deletes it.
- Vercel is gone: never deploy there (Vercel Analytics was removed from the code).
- Do not: runtime fs reads or `new Function` on Workers; firebase-admin / `@google-cloud/*` on Workers; Next 16.4.x with OpenNext 1.20.x (pin 16.3.8); remove the IMAGES binding; remove `metadataBase`.
