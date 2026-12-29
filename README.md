# Orbitech SBOM Vulnerability and License Check

Add software supply chain security checks to your GitHub workflows. SbomShield reads **CycloneDX** and **SPDX** software bills of materials (SBOMs), finds known vulnerabilities in your dependencies using OSV data, and evaluates their licenses against your policy. It also checks **NTIA SBOM** completeness, scoring which **NTIA minimum elements** are present in your file. This score is not NTIA certification or endorsement.

**Automatic SBOM export** retrieves an SPDX file from your repository's GitHub dependency graph if you don't provide your own SBOM.

**Free trial:** Each GitHub owner (user or organization) gets **25 free checks as a lifetime total**, shared across both Orbitech Actions. No card or signup required. These free checks do not cover Supplier Check.

**Upgrade this action:** Buy one-time prepaid credits: [1,000 credits for $29](https://api.orbitechllc.com/buy/sbom-shield/starter?src=gh-sbom), [5,000 for $99](https://api.orbitechllc.com/buy/sbom-shield/pro?src=gh-sbom), or [20,000 for $299](https://api.orbitechllc.com/buy/sbom-shield/scale?src=gh-sbom).

**Separate product:** [Supplier Check](https://api.orbitechllc.com/supplier-check) combines sanctions screening, business verification and domain security (when a domain is provided) in one API call. Monthly plans: [1,000 checks for $49/month](https://api.orbitechllc.com/buy/supplier-check/monthly-1000?src=gh-sbom) or [4,000 checks for $149/month](https://api.orbitechllc.com/buy/supplier-check/monthly-4000?src=gh-sbom).

See all APIs and documentation at [https://api.orbitechllc.com](https://api.orbitechllc.com).

Related action: [Orbitech Domain Security Scanner](https://github.com/marketplace/actions/orbitech-domain-security-scanner).

## Quick start with the free trial

Save this as `.github/workflows/sbom-security.yml` in your repository. Then commit it and run the workflow from the **Actions** tab.

```yaml
name: SBOM vulnerability and license check
on:
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  sbom:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - name: Check dependencies
        uses: orbitechllc/github-action-orbitech-compliance@v1
```

Each GitHub user or organization gets **25 free checks in total**, shared across all of that owner's repositories and both Orbitech Actions. No card, signup, or repository secret is needed. GitHub provides a short-lived identity token, which Orbitech exchanges for a temporary API key that expires after one hour. The action masks both in the logs.

The automatic export requires GitHub's **Dependency graph**. If it is off, enable it in your repository under **Settings → Advanced Security** (called **Code security** on some accounts), or supply your own file with `sbom-path`.

## Automatic SBOM export or supplied CycloneDX and SPDX files

When `sbom-path` is empty, the action asks GitHub to export an SPDX 2.3 report using its current asynchronous dependency graph API. GitHub's dependency graph describes the repository's **default branch**, so it may not include dependency changes made only in a pull request or another branch.

To check the exact dependencies of a pull request, generate or commit a CycloneDX (1.4–1.6) or SPDX (2.2–2.3) JSON SBOM for that commit, add `actions/checkout@v7`, and set:

```yaml
with:
  sbom-path: sbom.cyclonedx.json
```

See [the example SBOM](examples/sbom.cyclonedx.json). A supplied file always takes precedence.

## What gets sent to Orbitech

When you supply `sbom-path`, the **entire contents of that SBOM file** are sent to `https://api.orbitechllc.com` for analysis, along with your chosen license policy. In automatic mode, the action sends GitHub's exported SPDX report: the repository name, SBOM metadata, package names, versions, package identifiers, licenses, suppliers, checksums, and dependency relationships. Copyright notes in the automatic export are removed before sending.

**Do not send real patient data** or other sensitive personal information. Remove secrets from files before sending them. The action does not upload your source code.

During the free trial, the action also sends GitHub's OIDC identity token to Orbitech to verify which GitHub account or organization is running the workflow. That token identifies the repository and workflow run. Your workflow's GitHub token is used only with GitHub's API and is never sent to Orbitech.

The free trial accepts SBOM requests up to 2 MB.

## Sample report

![Sample data: example SBOM report in the Orbitech workflow summary format](examples/sample-report.png)

*Sample data, generated in the tool's actual workflow summary format for illustration. This is not a customer report.*

## Results and code review

Every run adds a readable report to the workflow run's **Summary** page. Completed checks also create GitHub annotations and a **SARIF 2.1.0** file, available through the `sarif-path` output. SARIF includes vulnerabilities, license violations, and a note when the SBOM fails NTIA completeness checks.

To publish results to GitHub code scanning and keep one updated comment on each pull request, enable the optional features below.

```yaml
name: Dependency security on pull requests
on:
  pull_request:
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  sbom:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - name: Check dependencies
        id: security
        uses: orbitechllc/github-action-orbitech-compliance@v1
        with:
          api-key: ${{ secrets.ORBITECH_API_KEY }}
          sbom-path: sbom.cyclonedx.json
          fail-on: high
          upload-sarif: 'true'
          pr-comment: 'true'
```

Replace `sbom.cyclonedx.json` with your file. To use the free trial instead, remove `api-key` and add `id-token: write` to the job permissions. Remove either optional feature and its permission if you do not need it.

- **Code scanning:** set `upload-sarif: 'true'`. Alternatively, keep this off and pass `sarif-path` to another SARIF upload step; use the `always()` condition if you want to upload results after a failed threshold. Findings are attached to the supplied SBOM or, in automatic mode, a detected dependency file. Use `report-location` to choose a different file after checking out the repository.
- **Pull request comments:** set `pr-comment: 'true'`. The action creates one comment and updates that same comment on later runs. Use different `comment-id` values if several steps use this action in the same pull request.
- Pull requests from forks normally receive read-only GitHub tokens and cannot request OIDC tokens. If an optional upload or comment cannot be published, the action warns you and keeps the results in the job summary. Do not run untrusted pull request code with elevated permissions to work around this.

Without failure thresholds, findings are reported without failing the job. Invalid inputs and API errors always fail the job.

## Permissions

| Use | Minimum job permissions |
| --- | --- |
| Free trial with automatic SBOM | `contents: read`, `id-token: write` |
| Free trial with a supplied SBOM | `contents: read` (for checkout), `id-token: write` |
| Paid key with automatic or supplied SBOM | `contents: read` |
| Optional code scanning | `security-events: write` |
| Optional pull request comment | `pull-requests: write` |

The `v1` tag follows compatible version 1 releases. To pin an exact version, use a full release tag or commit SHA instead.


## Pricing

| Pack | Credits | Price | Buy |
| --- | --- | --- | --- |
| Free trial | 25 lifetime checks per GitHub owner | Free | No card required |
| Starter | 1,000 | $29 | [Buy Starter](https://api.orbitechllc.com/buy/sbom-shield/starter?src=gh-sbom) |
| Pro | 5,000 | $99 | [Buy Pro](https://api.orbitechllc.com/buy/sbom-shield/pro?src=gh-sbom) |
| Scale | 20,000 | $299 | [Buy Scale](https://api.orbitechllc.com/buy/sbom-shield/scale?src=gh-sbom) |

Each SBOM audit uses 1 credit. Paid packs are one-time prepaid purchases through Stripe. One key works across all eight Orbitech APIs, and paid credits do not expire. See [Orbitech pricing](https://api.orbitechllc.com/sbom-shield#pricing) for current details.

After payment, copy your key from the confirmation page. The key is shown only once, so save it immediately. In your repository, open **Settings → Secrets and variables → Actions** and add a repository secret named `ORBITECH_API_KEY`.

```yaml
name: SBOM check with paid credits
on:
  workflow_dispatch:
  push:
    branches: [main]

permissions: {}

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: orbitechllc/github-action-orbitech-compliance@v1
        with:
          api-key: ${{ secrets.ORBITECH_API_KEY }}
          fail-on: high
```

If you supply an invalid or expired API key, the action reports an error; it does not switch to the free trial.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `api-key` | Free trial | Optional Orbitech API key from a repository secret. Leave empty to use the free trial (requires id-token: write). |
| `sbom-path` | Empty | Path to a CycloneDX or SPDX JSON SBOM in the workspace. Leave empty to export from GitHub's dependency graph. Each audit uses 1 credit. |
| `auto-sbom` | `auto` | Export an SPDX SBOM from GitHub's dependency graph when sbom-path is empty. Options: auto, true, false. auto exports unless only a legacy domain check is requested. |
| `license-policy` | `strict-commercial` | SBOM license policy. Leave empty to use the API default (strict-commercial). Options are strict-commercial, enterprise-saas, and permissive-only. |
| `fail-on` | `none` | Fail if the SBOM contains a vulnerability at or above this severity. Options are none, critical, high, medium, and low. |
| `fail-on-verdict` | `false` | Fail if the SBOM audit returns an overall FAIL verdict, including license or completeness failures. |
| `github-token` | `${{ github.token }}` | Workflow token used to read from and report to this GitHub repository. Never sent to Orbitech. |
| `upload-sarif` | `false` | Upload findings to GitHub code scanning. Requires security-events: write. A SARIF file is generated even when this is false. |
| `report-location` | Empty | Workspace file to attach code scanning findings and annotations to. Defaults to a relevant dependency file or README. |
| `pr-comment` | `false` | Create or update one pull request comment with the results. Requires pull-requests: write. |
| `comment-id` | `default` | Optional identifier to keep separate pull request comments when using this action more than once. |

`fail-on` can be `none`, `critical`, `high`, `medium`, or `low`. Vulnerabilities with unknown severity produce a warning.

## Outputs

| Output | Description |
| --- | --- |
| `sbom-verdict` | Overall SBOM audit verdict. |
| `sbom-vulnerabilities` | Total number of vulnerabilities found in the SBOM. |
| `sbom-critical` | Number of critical SBOM vulnerabilities. |
| `sbom-high` | Number of high-severity SBOM vulnerabilities. |
| `sbom-completeness-score` | NTIA completeness score of the SBOM. |
| `threshold-exceeded` | true if any configured threshold was exceeded; otherwise false. |
| `report-path` | Path to a temporary JSON file containing the full reports. |
| `sarif-path` | Path to a temporary SARIF 2.1.0 file for GitHub code scanning. |
| `sarif-upload-id` | GitHub code scanning upload ID, when SARIF upload is enabled and accepted. |
| `trial-remaining` | Free trial checks remaining, updated after checks when the API reports the remaining amount. |

## Existing workflows and domain checks

For a new domain security workflow, use `orbitechllc/github-action-orbitech-domain-security@v1`. Existing workflows that use the `domain` and `domain-min-score` inputs in this action continue to work and retain the older domain outputs. If such a workflow provides only `domain`, this action checks only that domain and does not use an extra credit. Set `auto-sbom: 'true'` alongside `domain` to run both checks.

Versions pinned to `v1.0.0` or `v1.0.1` remain unchanged.

## Tests

```sh
node --test tests/*.test.js
```

If this action helped you, please consider giving this repository a star.

## Terms and disclaimer

Use of this action and of the Orbitech API is governed by the [Orbitech Terms of Service](https://api.orbitechllc.com/terms), which are the end user agreement for this product, and by the [Orbitech Privacy Policy](https://api.orbitechllc.com/privacy). The action's own code is provided under the MIT License.

Results are informational software outputs. They are not legal, security-certification or compliance advice, and they do not certify compliance with any law or standard. Review findings before acting on them. Do not send real patient data or protected health information; Orbitech does not offer a HIPAA business associate agreement.

## Links

- [API documentation and pricing](https://api.orbitechllc.com)
- [Orbitech Domain Security Scanner on GitHub Marketplace](https://github.com/marketplace/actions/orbitech-domain-security-scanner)
- [Privacy policy](https://api.orbitechllc.com/privacy)
- [Terms of service](https://api.orbitechllc.com/terms)

Check your remaining credits with `GET https://api.orbitechllc.com/v1/billing/balance`.

Publisher: Orbitech LLC. Support: support@orbitechllc.com.

License: [MIT](LICENSE).
