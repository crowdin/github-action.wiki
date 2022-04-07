In case your action fails when a build is in progress (409 error code), you need to configure the workflow in a way to avoid parallel runs.

This is expected behavior. It happens when actions run concurrently since Crowdin API restricts concurrent builds.

Please check the [concurrency](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#concurrency) section of the Workflow syntax for GitHub Actions page.

Also, you could use the `max-parallel` [strategy](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstrategymax-parallel):

```
strategy:
  max-parallel: 1
```