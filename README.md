# Esign/.github

## Workflows
### Deployment
#### v1
This first version of the deployment workflow clones your repository to the runner, then rsyncs the entire contents,
except for a list of exclude paths, to the remote.

Caveats:
* Every path that exists on the remote, but also exists in the repository will always be overridden when the workflow
runs
* For non-empty folders on the remote that also exist in the repo, their contents will be cleared when the workflow
runs

#### v2
The second version of the deployment workflow addresses the v1 issues. This workflow no longer syncs the entire
contents, but only paths that have change between revisions. At the end of every workflow run, the currently deployed
revision SHA is written to the remote at .githubactionsrevision.
To accommodate full redeploys, a "Deploy from scratch" toggle was added. This mimics v1 behaviour.

##### Environment files with kv (opt-in)
Set `kv_environment` to have the workflow write a project's environment files before the transfer. The project
commits templates with `kv://` references (`.env.staging`, `.env.production`, `auth.json.example`, `.npmrc.example`)
and a `setup.sh` that runs `kv inject` on them for the environment it is given. The workflow installs kv
(`esign/kv-action`), runs `bash setup.sh <kv_environment>` in `local_dir`, and uploads the `.env`, `auth.json` and
`.npmrc` it wrote to `remote_dir` over SSH. Keep these three files in `exclude_paths`, so the transfer never touches
them, and remove `auth.json` and `.npmrc` in the post-deploy script once Composer and npm are done.

```yaml
jobs:
  deployment:
    uses: esign/.github/.github/workflows/deployment.yml@v2
    with:
      # ... the usual inputs ...
      kv_environment: staging
    secrets:
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      KV_APP_PRIVATE_KEY: ${{ secrets.KV_APP_PRIVATE_KEY }}
      AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
```

`KV_APP_CLIENT_ID`, `AZURE_TENANT_ID` and `AZURE_CLIENT_ID` are read from the organization's variables. `kv_version`
pins the kv release (default `0.2.1`). Without `kv_environment` nothing changes.
