# Notes for GitHub Actions

## Basics

GitHub Actions runs automated tasks (called workflows) in your repository. A workflow is a YAML file stored in `.github/workflows/`.

### Workflow file location
Every workflow lives in the `.github/workflows/` folder. The file must use `.yml` or `.yaml`.
```yaml
.github/workflows/ci.yml
```

### name
Gives the workflow a readable name shown in the Actions tab.
```yaml
name: CI
```

### on
Defines the event that triggers the workflow. Common events are `push`, `pull_request`, and `workflow_dispatch` (manual run).
```yaml
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:
```

### jobs
A workflow contains one or more jobs. Each job runs on its own runner and can run in parallel by default.
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
  test:
    runs-on: ubuntu-latest
```

### runs-on
Sets the type of machine (runner) that runs the job. Use `ubuntu-latest`, `windows-latest`, or `macos-latest`.
```yaml
runs-on: ubuntu-latest
```

### steps
A list of tasks that run in order inside a job. Each step either runs a command or uses an action.
```yaml
steps:
  - name: Checkout code
    uses: actions/checkout@v4
  - name: Run tests
    run: npm test
```

### name (step)
A readable label for a step, shown in the workflow run log.
```yaml
- name: Run tests
```

### uses
Runs a reusable action from the GitHub Marketplace or another repository.
```yaml
uses: actions/checkout@v4
```

### Checkout
Downloads your repository code into the runner so the job can work with your files. Almost every job starts with this step.
```yaml
- name: Get Code
  uses: actions/checkout@v4
```

### run
Runs a shell command on the runner.
```yaml
run: npm test
run: |
  echo "Hello"
  npm install
```

### needs
Makes one job wait for another job to finish before it starts. Otherwise, they all run in parallel.
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
  deploy:
    needs: build
    runs-on: ubuntu-latest
```

## Run order

Jobs run in parallel by default. Use `needs` to set the order in which jobs run.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
  test:
    needs: build
    runs-on: ubuntu-latest
  deploy:
    needs: test
    runs-on: ubuntu-latest
```

## Environment variables

### env
Sets environment variables available to steps or jobs.
```yaml
env:
  NODE_ENV: production
```

### Environment variable (example: dbt target)
An environment variable stores a value the job can use. You can set it for the whole workflow, one job, or one step. Here the dbt target comes from an environment variable.
```yaml
env:
  DBT_TARGET: dev
jobs:
  run-models:
    runs-on: ubuntu-latest
    steps:
      - name: Get Code
        uses: actions/checkout@v4
      - name: Run models
        env:
          DBT_TARGET: prod
        run: dbt run --target $DBT_TARGET
```

## Secrets

A secret stores sensitive values (passwords, tokens, keys) safely. GitHub encrypts them and hides them in logs.

**Add a secret in GitHub:**
1. Open your repository on GitHub.
2. Go to Settings → Secrets and variables → Actions.
3. Click "New repository secret".
4. Enter a name (for example `MONGODB_PASSWORD`) and the value, then save.

**Reference a secret in a workflow:**
```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Run app
        env:
          MONGODB_PASSWORD: ${{ secrets.MONGODB_PASSWORD }}
        run: echo "Password is set"
```

**Reference a secret in code:**
Read it from the environment variable you mapped above.
```js
const password = process.env.MONGODB_PASSWORD;
```

### Environment secrets
A repository secret is shared by every job. An environment secret is scoped to one named environment (for example `ci` or `test`). Use it when different environments need different values for the same secret name.

**Add an environment in GitHub:**
1. Open your repository on GitHub.
2. Go to Settings → Environments.
3. Click "New environment" and name it (for example `ci` or `test`).
4. Under "Environment secrets", click "Add secret" and enter the name and value.

**Use an environment in a workflow:**
Set `environment` on the job. The job then reads the secrets for that environment.
```yaml
jobs:
  run-ci:
    runs-on: ubuntu-latest
    environment: ci
    steps:
      - name: Get Code
        uses: actions/checkout@v4
      - name: Run dbt models (ci)
        env:
          DBT_PASSWORD: ${{ secrets.DBT_PASSWORD }}
        run: dbt run --target ci
  run-test:
    runs-on: ubuntu-latest
    environment: test
    steps:
      - name: Get Code
        uses: actions/checkout@v4
      - name: Run dbt models (test)
        env:
          DBT_PASSWORD: ${{ secrets.DBT_PASSWORD }}
        run: dbt run --target test
```

The same secret name (`DBT_PASSWORD`) can hold a different value in each environment. GitHub picks the value for the environment set on the job.

## Caching

### Cache dependencies
Saves downloaded dependencies so later runs are faster. Each job can use a cache step with a key. The cache only does real work the first time or when the dependency file changes. The key name is your choice and does not need to be unique, but jobs must use the same key to reuse the same cache.

```yaml
jobs:
  run-dev:
    runs-on: ubuntu-latest
    steps:
      - name: Get Code
        # Downloads your repository code into the runner.
        uses: actions/checkout@v4
      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: dbt_packages
          # The key name can be anything; it does not need to be unique.
          key: dbt-deps-${{ hashFiles('packages.yml') }}
      - name: Run models (dev)
        run: dbt run --target dev
  run-prod:
    runs-on: ubuntu-latest
    steps:
      - name: Get Code
        # Downloads your repository code into the runner.
        uses: actions/checkout@v4
      - name: Cache dependencies
        uses: actions/cache@v4
        with:
          path: dbt_packages
          # Use the same key so this job reuses the cached dependencies.
          key: dbt-deps-${{ hashFiles('packages.yml') }}
      - name: Run models (prod)
        run: dbt run --target prod
```

### Cache dbt dependencies
Caches the `dbt_packages` folder so `dbt deps` is skipped when nothing changed. The key uses `packages.yml`, so new packages trigger a fresh install. The `if` also skips the step completely when the cache hits.

```yaml
steps:
  - name: Get code
    uses: actions/checkout@v4
  - name: Cache dbt packages
    id: cache
    uses: actions/cache@v4
    with:
      path: dbt_packages
      key: dbt-deps-${{ hashFiles('packages.yml') }}
  - name: Install dependencies
    if: steps.cache.outputs.cache-hit != 'true'
    run: dbt deps
  - name: Run models
    run: dbt run
```

## Matrix

### Matrix strategy
Runs the same job many times with different combinations of values. Use `strategy.matrix` to list the values for each variable. Every combination becomes one job run. Read a value with `${{ matrix.<name> }}`.

```yaml
jobs:
  run-models:
    strategy:
      matrix:
        target: [dev, prod]
        python-version: ['3.9', '3.10']
    runs-on: ubuntu-latest
    steps:
      - name: Get Code
        uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - name: Run dbt models
        run: dbt run --target ${{ matrix.target }}
```

### exclude/inlude
Removes combinations from the matrix. Use it to skip combinations that do not make sense or are not supported. Same logic, but the other way around with include.

```yaml
jobs:
  run-models:
    strategy:
      matrix:
        target: [dev, prod, staging]
        python-version: ['3.9', '3.10']
        exclude:
          # Skip prod on the older Python version.
          - target: prod
            python-version: '3.9'
    runs-on: ubuntu-latest
    steps:
      - name: Get Code
        uses: actions/checkout@v4
      - name: Run dbt models
        run: dbt run --target ${{ matrix.target }}
```

### fail-fast
By default, when one combination fails, GitHub cancels the rest. Set `fail-fast: false` to let every combination finish.

```yaml
    strategy:
      fail-fast: false
      matrix:
        target: [dev, prod]
```

## Controlling workflow execution

### Run a step only after a failure
By default a step is skipped when a previous step fails. Use `failure()` to allow a step to run after a failure. Use `steps.<id>.outcome` to check which step failed.

- `failure()` is true when any previous step failed.
- `steps.run-tests.outcome == 'failure'` is true only when that specific step failed.

Combining them is useful: run the upload only after a failure, and only when the tests failed (not when lint or build failed).

```yaml
      - name: Upload test report
        if: failure() && steps.run-tests.outcome == 'failure'
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: test.json
```

### Continue on error
`continue-on-error: true` lets a step fail without failing the whole job. The job keeps running the next steps. The step's outcome is still `failure`, so you can react to it later. If only this step fails the job will be successful, so need to be careful with this.

```yaml
      - name: Run tests
        id: run-tests
        continue-on-error: true
        run: npm run test
      - name: Upload test report
        if: steps.run-tests.outcome == 'failure'
        uses: actions/upload-artifact@v4
        with:
          name: test-report
          path: test.json
```
