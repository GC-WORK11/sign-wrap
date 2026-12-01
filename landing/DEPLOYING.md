# Deploying the landing page — read this before touching anything

The landing page is served by **two** Vercel projects, both canonical:

| hostname | project | projectId |
|---|---|---|
| `signflow-landing.vercel.app` | signflow-landing | `prj_4gDLuBLAOJNh1JFYtWq0rDbUDwsH` |
| `sign-flow-eight.vercel.app` | sign-flow-eight | `prj_vQEpk11VZd3ci0TN7w0428scYp1A` |

They must serve **byte-identical** output. On 2026-12-01 they were found
diverged: sign-flow-eight was a stale twin serving pre-fix bytes. Both were
redeployed from current source and verified identical by md5.

## Why two projects

History. One was the original, the other a later twin, and both hostnames
are in the canonical registry. Until an owner decision converts one into a
pure alias of the other, treat them as a pair.

## How to deploy (the twin dance)

Vercel project membership is set by `.vercel/project.json`. To deploy to
both:

```sh
cd landing
npm run build   # or: node node_modules/astro/astro.js build

# 1. deploy to signflow-landing (the linked project)
vercel deploy --prod --yes --prebuilt

# 2. swap the project id, deploy to sign-flow-eight, restore
python - <<'PY'
import json
p = '.vercel/project.json'
d = json.load(open(p))
d['projectId'] = 'prj_vQEpk11VZd3ci0TN7w0428scYp1A'
d['projectName'] = 'sign-flow-eight'
json.dump(d, open(p, 'w'))
PY
vercel deploy --prod --yes --prebuilt
git checkout .vercel/project.json   # restore — never commit the swap

# 3. alias both deployments to their canonical hostnames
vercel alias set <deployment-url-1> signflow-landing.vercel.app
vercel alias set <deployment-url-2> sign-flow-eight.vercel.app
```

(These projects have `autoAssignCustomDomains` off — the alias step is
mandatory, not optional.)

## Verify before walking away

```sh
curl -s https://signflow-landing.vercel.app/?cb=$(date +%s) | md5sum
curl -s https://sign-flow-eight.vercel.app/?cb=$(date +%s) | md5sum
# both hashes must match dist/index.html — and each other
```
