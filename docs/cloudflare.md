# Deploy on Cloudflare Workers

This fork runs on Cloudflare Workers through the OpenNext adapter
(`@opennextjs/cloudflare`). Next.js was bumped to 16.4.6 because the
adapter requires `>=16.4.5`.

## One-time setup (dashboard, no terminal)

1. Cloudflare dashboard → **Workers & Pages → Create → Import a repository**
   → pick this repo.
2. Build settings:
   - Build command: `npx opennextjs-cloudflare build`
   - Deploy command: `npx opennextjs-cloudflare deploy`
3. **Variables** — add these as BOTH build variables and runtime
   variables/secrets (`NEXT_PUBLIC_*` are baked in at build time):
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `NEXT_PUBLIC_SITE_URL` (e.g. https://crm.example.com)
   - `SUPABASE_SERVICE_ROLE_KEY` (secret)
   - `ENCRYPTION_KEY` (secret)
   - `META_APP_SECRET` (secret)
4. Deploy. Add a custom domain under the Worker's **Settings → Domains**.

The Workers Paid plan is recommended (larger CPU-time and bundle limits).

## Terminal alternative

```bash
npm run cf:preview   # run locally in workerd
npm run cf:deploy    # build + deploy with wrangler
```
