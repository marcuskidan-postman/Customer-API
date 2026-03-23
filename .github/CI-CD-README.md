# CI/CD Configuration

This document describes the GitHub Actions workflow for running Postman collection tests.

## Workflow Overview

The workflow file `.github/workflows/postman-tests.yml` runs the Postman collection tests automatically on every push to the `main` branch (merge commits).

### What it does:
1. Checks out the repository
2. Installs Node.js 20
3. Installs the Postman CLI
4. Authenticates with Postman using your API key
5. Runs the **Customer API v1.0.1** collection tests
6. Uploads test results as an artifact

## Required GitHub Secrets

You must configure the following secrets in your GitHub repository settings:

| Secret Name | Description | Required |
|-------------|-------------|----------|
| `POSTMAN_API_KEY` | Your Postman API key for CLI authentication. Generate one at [Postman API Keys](https://go.postman.co/settings/me/api-keys). | **Yes** |
| `API_KEY` | The API key value used by the collection for `{{apiKey}}` variable (X-API-Key header authentication). | **Yes** |

### How to Add Secrets

1. Go to your GitHub repository
2. Navigate to **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Add each secret with the name and value

## Collection Details

- **Collection Path**: `postman/collections/Customer API v1.0.1`
- **Authentication**: API Key (X-API-Key header)
- **Variable Required**: `apiKey` - passed via `--env-var` flag

## Test Results

Test results are exported as JSON and uploaded as a GitHub Actions artifact named `postman-test-results`. Results are retained for 30 days.

## Customization

### Adding Environment Variables

To pass additional environment variables to the collection run, add more `--env-var` flags:

```yaml
postman collection run "postman/collections/Customer API v1.0.1" \
  --env-var "apiKey=${{ secrets.API_KEY }}" \
  --env-var "baseUrl=${{ secrets.BASE_URL }}" \
  --reporters cli,json \
  --reporter-json-export results.json
```

### Running Specific Folders

To run only specific folders within the collection:

```yaml
postman collection run "postman/collections/Customer API v1.0.1" \
  --folder "FolderName" \
  --env-var "apiKey=${{ secrets.API_KEY }}"
```

### Bail on First Failure

To stop execution on the first test failure (useful for CI):

```yaml
postman collection run "postman/collections/Customer API v1.0.1" \
  --bail \
  --env-var "apiKey=${{ secrets.API_KEY }}"
```

## Troubleshooting

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | All tests passed |
| 1 | Test failures occurred |
| 2 | Collection run error |
| 3 | Invalid input |

### Common Issues

- **Authentication failed**: Verify `POSTMAN_API_KEY` is correctly set in GitHub Secrets
- **Collection not found**: Ensure the collection path matches the directory structure
- **Variable undefined**: Add missing variables via `--env-var` or create an environment file
