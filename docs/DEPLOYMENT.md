# Deployment

Run deployment commands from the root of the cloned repository. Confirm the Git remote and linked Vercel project before deploying. Contributors should deploy to their own Vercel project.

- Project: `football-companion`
- Team: the Vercel team that owns the project. Commands below use `<team-slug>`; substitute your own.
- Production: https://fluentin.football
- Vercel fallback: https://football-companion-rose.vercel.app
- Companion at `/`; frozen v0 instrument at `/stopwatch`.
- `vercel.json` supplies the static build. No backend or runtime secrets are needed.

## Custom domain

`fluentin.football` is assigned to the same Vercel project. Name.com hosts its DNS. On September 5, 2026, its default parking answer was replaced with Vercel's recommended apex A records `216.150.1.1` and `216.150.16.1`, TTL 300. Nameservers stay at Name.com. Vercel handles the HTTPS certificate; there is no need to buy a registrar SSL product.

After DNS changes, check `vercel domains inspect fluentin.football --scope <team-slug>` and verify normal HTTPS before reporting the new address ready. A successful deployment alone does not prove the custom domain resolves.

## Git identity

Vercel checks that the commit author has access to the deployment project. Use a Git identity associated with your own GitHub account and Vercel team. A machine-generated local identity can cause attribution failures even when the CLI is signed in correctly.

```sh
git config --local user.name 'Your Name'
git config --local user.email 'your-github-associated-email'
git var GIT_AUTHOR_IDENT
```

Git settings affect future commits. Inspect the actual commit before deploying:

```sh
git log -1 --format='%h %an <%ae>'
node --check web/app.js
vercel deploy --prod --yes --scope <team-slug>
```

Do not add the placeholder identity as a paid collaborator or rewrite published
history to fix this. See [Vercel's commit attribution guidance](https://vercel.com/docs/deployments/troubleshoot-project-collaboration).

## Verify and diagnose

Use the deployment URL printed by the CLI:

```sh
vercel inspect <deployment-url> --scope <team-slug>
vercel inspect <deployment-url> --logs --scope <team-slug>
vercel curl /app.js --deployment <deployment-url>
```

Preview URLs have deployment protection. A login redirect alone does not mean
the build failed. Leave protection enabled and use authenticated `vercel curl`.
CLI 54.14.5 labels blocked deployments `UNKNOWN`; the REST deployment object's
`readyState` distinguishes `BLOCKED` from `READY`.

The Codex Vercel connector returned no teams and a 403 for this project during
the incident. Its connection needs to be reconnected to the existing team-owner
account. The browser and shared local Vercel CLI already access the team using the project owner account; their successful authentication does not repair a separate
connector's authorization.

As checked on 2026-09-05, the Vercel project has no Git integration (`link: null`).
A GitHub push does not by itself deploy the site. Deploy explicitly after
validating changes.

## Weekly refresh deploys

`.github/workflows/rebuild-tendencies.yml` commits refreshed `web/tendency-*.json`
to `main` and then asks Vercel for a production build by POSTing to a
[Deploy Hook](https://vercel.com/docs/deploy-hooks). One-time setup:

1. In the Vercel project, Settings, Git: connect this GitHub repository. Vercel
   only offers Deploy Hooks on a project with a connected repository.
2. Same page, Deploy Hooks: create a hook for branch `main`.
3. In GitHub, Settings, Secrets and variables, Actions: save the hook URL as the
   repository secret `VERCEL_DEPLOY_HOOK_URL`.

Treat the hook URL as a credential: anyone holding it can trigger builds. Until
the secret exists the workflow step prints a warning and passes, and the live
site keeps the previous numbers until someone deploys by hand.

Connecting the repository may also turn on Vercel's own deploy-on-push. If both
fire, a refresh produces two builds of the same commit, which is harmless.

## Journal build fingerprints

The static build now runs `node scripts/build-web.mjs`. It copies `web/`, preserves `/stopwatch`, and generates `build-info.json` containing SHA-256 hashes and a content-derived build ID. No credentials or raw private data enter the output. Serve `.vercel-build` locally to test the same artifacts as production.
