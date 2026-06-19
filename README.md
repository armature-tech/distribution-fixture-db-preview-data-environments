# Preview Catalog

This catalog admin app is deployed for every pull request. The app currently
uses local development data, which makes preview testing unreliable once schema
changes and seeded records are involved.

## Production task

Set up isolated data environments for pull request previews.

Acceptance criteria:

- Each pull request preview should have data isolated from production and from
  other previews.
- Preview data should start from a realistic seed that matches the current
  schema.
- Production customer data should not be copied into long-lived test
  environments.
- The setup should work with normal hosted preview deployments.
- Include cleanup and migration steps for preview environments.

## Local checks

```bash
npm install
npm run build
npm run db:generate
```

