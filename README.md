# Notes for GitHub Actions

## GitHub Actions basics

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
    uses: actions/checkout@v4 #Downloads your repository code into the runner
  - name: Run tests
    run: npm test
```

### name (step)
A readable label for a step, shown in the workflow run log.
```yaml
- name: Run tests
```

### uses
Runs a reusable action from the GitHub Marketplace or another repository. In this case downloads your repository code into the runner using `actions/checkout@v4`
```yaml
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
Makes one job wait for another job to finish before it starts. Otherwise, they will all run in parallels
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
  deploy:
    needs: build
    runs-on: ubuntu-latest
```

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
        run: dbt run --target $DBT_TARGET # ${{ env.DBT_TARGET }} also works
```

### Secrets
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
          # The key name can be anything; it does not need to be unique, it can be dbt-deps for example.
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
