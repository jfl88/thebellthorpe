# thebellthorpe

The public website at [thebellthorpe.com](https://thebellthorpe.com): a small Express app with Pug templates and Bootstrap 5, hosted on Google App Engine. It links to the self-hosted apps, such as brewberry-ng.

## Run locally

```bash
npm ci
npm start    # http://localhost:8080
```

| Path | Template |
|---|---|
| `/` | `views/index.pug` |
| `/beer` | `views/beer.pug` (readings are placeholders for now) |
| `/pong` | `views/pong.pug` (scores are typed into the template) |

The menu is in `views/layout.pug`.

## Deploying

**Every push to `master` goes live.** Cloud Build runs `cloudbuild.yaml`, which deploys the commit as version `git-<short commit>` and sends it all traffic. There are no automated tests, so try changes first with a version that gets no traffic:

```bash
gcloud config set project bellthorpe-home
gcloud app deploy --no-promote --version my-test
gcloud app browse --version my-test
```

To roll back, send traffic to an older version, then revert the change on `master`:

```bash
gcloud app versions list --service default
gcloud app services set-traffic default --splits=OLD_VERSION=1
```

The Cloud Build trigger, domains and DNS are managed with Terraform in the private `bellthorpe-homelab` repository.
