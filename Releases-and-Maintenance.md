## Downloads

The [latest downloads](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/latest) are [v1.1.1](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/tag/v1.1.1). Use this page to choose the Home Assistant integration, Alexa skill files, and checksums. Each release has its own notes. When installing both components, use files from the same release.

| File | How to use it |
|---|---|
| `pentair_pool_control-<version>.zip` | Extract into the Home Assistant configuration directory |
| `pentair-alexa-lambda-<version>.zip` | Upload to the AWS Lambda function as code |
| `pentair-alexa-en-US-<version>.json` | Import in the Alexa Developer Console's interaction model JSON Editor |
| `pentair-pool-control-<version>-sha256.txt` | Verify the three downloaded installation files |

Follow [[Install Home Assistant Integration]] for the Home Assistant upgrade and [[Native Alexa Skill]] to update the skill. Confirm the existing aliases work in Home Assistant before testing Alexa.

## Verify the files

On Linux, place the checksum file alongside the other three downloads and run:

```bash
sha256sum -c pentair-pool-control-1.1.1-sha256.txt
```

On Windows, run `Get-FileHash -Algorithm SHA256 <file>` for each installation file and compare the output with its entry in the checksum file. Use the checksum filename for the release you downloaded.

The integration and Lambda archives contain the Python and JavaScript files used at runtime. The GitHub-generated source archives on this downloads repository contain its documentation snapshot. Use the named installation files in the table above.

## How releases publish

1. A version tag matching the integration version starts the release workflow. The `verify` job uses the self-hosted `cormier-runners` to test Home Assistant behavior, the Alexa handler, and release packaging rules.
2. After verification passes, the `publish` job runs on `cormier-runners`. It builds the files from the tested tag and records the internal release.
3. A GitHub App scoped to the public companion receives a short-lived token. The job uploads the approved files to a public draft and verifies their SHA-256 hashes before publishing. The public tag points to the companion's documentation commit. Development commits and Git history stay private.

A failed check stops publication. When the self-hosted runners are unavailable, the workflow waits for a runner.

## Project status

For v1.1.1, both jobs passed on the self-hosted runners. All four public downloads were retrieved and their SHA-256 hashes matched the internal release. Physical controller and Echo verification are tracked on the [public roadmap](https://github.com/orgs/Cormier-Solutions-LLC/projects/9). See [[Troubleshooting and Verification]] for the checks to run during installation.

[Report an installation or compatibility issue](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/issues)
