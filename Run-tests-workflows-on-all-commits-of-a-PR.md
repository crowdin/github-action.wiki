**Problem**

Every time the job runs and there is already a PR, all checks will be invalidated and not run again (because the action will force pushes even if the translation has not changed).

[#34](https://github.com/crowdin/github-action/issues/34), [#142](https://github.com/crowdin/github-action/issues/142)

**Solution**

Add a custom PAT to the checkout action:

```yml
- name: Checkout
  uses: actions/checkout@v4
  with:
    token: ${{ secrets.GHA_CUSTOM_PAT }}
```

custom PAT is also passed into each Crowdin GitHub Action invocation.