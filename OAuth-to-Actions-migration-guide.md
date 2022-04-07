If you are using Crowdin's OAuth [GitHub integration](https://support.crowdin.com/github-integration/) feature to sync files between the Crowdin project and the GitHub repository and want to migrate to the Crowdin GitHub Action please make sure to do:

- If you're using a `crowdin.yml` file, you'll need to add `preserve_hierarchy: true` to keep the directory structure the same between Crowdin and GitHub (even if you weren't already using this setting in your existing OAuth integration) See the [comment](https://github.com/crowdin/github-action/issues/7#issuecomment-623151376)
- `localization_branch_name` should be set to the existing git branch name you're using for Crowdin PRs. See [#10](https://github.com/crowdin/github-action/issues/10)
- `crowdin_branch_name` should also be set

For example, if you have the following configuration file:
```yaml
files:
  - source: /**/*.txt
    translation: /**/%two_letters_code%.txt
```

add the credentials:
```yaml
project_id_env: CROWDIN_PROJECT_ID
api_token_env: CROWDIN_PERSONAL_TOKEN

files:
  - source: /**/*.txt
    translation: /**/%two_letters_code%.txt
```

Then create secrets `CROWDIN_PROJECT_ID` and `CROWDIN_PERSONAL_TOKEN` in your GitHub project: `Settings > Secrets`

And finally create the workflow:

```yaml
name: Crowdin Action

on:
  push:
    branches: [ master ]

jobs:
  synchronize-with-crowdin:
    runs-on: ubuntu-latest

    steps:

    - name: Checkout
      uses: actions/checkout@v2

    - name: crowdin action
      uses: crowdin/github-action@1.4.7 # Please specify the latest version
      with:
        upload_translations: true
        download_translations: true
        crowdin_branch_name: 'github_action'
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        CROWDIN_PROJECT_ID: ${{ secrets.CROWDIN_PROJECT_ID }}
        CROWDIN_PERSONAL_TOKEN: ${{ secrets.CROWDIN_PERSONAL_TOKEN }}
```

For more details see the discussions [here](https://github.com/crowdin/github-action/issues/11)