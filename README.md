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

##### Files written before the transfer (opt-in)
Some files must reach the server without being committed, such as a `.env` written from `kv://` references. Three
inputs cover that:

* `pre_transfer_commands`: commands (bash) run on the runner in `local_dir`, after checkout and before the transfer.
* `upload_paths`: the files those commands write, always transferred, even when `exclude_paths` lists them. Keep them
  in `exclude_paths` as well: projects without `upload_paths` then never send or delete them.
* `kv_version`: installs kv on the runner (`esign/kv-action`), for commands that use it. `KV_APP_CLIENT_ID`,
  `AZURE_TENANT_ID` and `AZURE_CLIENT_ID` come from the organization's variables; the two secrets below are passed.

```yaml
jobs:
  deployment:
    uses: esign/.github/.github/workflows/deployment.yml@v2
    with:
      # ... the usual inputs ...
      kv_version: 0.2.1
      pre_transfer_commands: bash setup.sh staging
      upload_paths: .env auth.json .npmrc
    secrets:
      SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
      KV_APP_PRIVATE_KEY: ${{ secrets.KV_APP_PRIVATE_KEY }}
      AZURE_CLIENT_SECRET: ${{ secrets.AZURE_CLIENT_SECRET }}
```

A project without a `setup.sh` runs kv directly, e.g. `kv inject -i .env.staging -o .env`. Remove registry tokens
such as `auth.json` and `.npmrc` in the post-deploy script once Composer and npm are done. Without these inputs
nothing changes.
