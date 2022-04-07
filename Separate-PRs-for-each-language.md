In case you need a separate Pull Request for each language you could use the `matrix` strategy:

```yml
jobs:
  synchronize-with-crowdin:
    name: Synchronize with Crowdin
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      max-parallel: 1 # Should be 1 to avoid parallel builds
      matrix:
         lc: [uk, it, es, fr, de, pt-BR] # Target languages
    steps:
    - name: Checkout
      uses: actions/checkout@v2
    - name: Matrix
      uses: crowdin/github-action@1.4.7
      with:
         download_translations: true
         commit_message: New Crowdin translations - ${{ matrix.lc }}
         localization_branch_name: l10n_main_${{ matrix.lc }}
         pull_request_base_branch_name: main
         pull_request_title: New translations - ${{ matrix.lc }}
         download_language: ${{ matrix.lc }}
      env:
         GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
         CROWDIN_PROJECT_ID: ${{ secrets.CROWDIN_PROJECT_ID }}
         CROWDIN_PERSONAL_TOKEN: ${{ secrets.CROWDIN_PERSONAL_TOKEN }}
```

To read more about the `matrix` strategy please visit the [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymatrix) docs.
 