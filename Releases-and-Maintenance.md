## Downloads

The [latest downloads](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/latest) are [v1.2.0](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/releases/tag/v1.2.0). Choose Home Assistant or the local Docker bridge for Alexa and use the Lambda ZIP and interaction model from the same release.

| File | How to use it |
|---|---|
| `pentair_pool_control-<version>.zip` | Extract into the Home Assistant configuration directory |
| `pentair-alexa-lambda-<version>.zip` | Upload to the AWS Lambda function as code |
| `pentair-alexa-en-US-<version>.json` | Import in the Alexa Developer Console's interaction model JSON Editor |
| `pentair-alexa-bridge-<version>.zip` | Build the standalone Docker bridge using the ScreenLogic or IntelliCenter configuration example |
| `pentair-pool-control-<version>-sha256.txt` | Verify the four installation files |

Follow [[Standalone Alexa Bridge]] for the Docker setup, or [[Install Home Assistant Integration]] and [[Native Alexa Skill]] for the Home Assistant setup.

## Verify the files

On Linux, place the checksum file alongside all four installation files and run:

```bash
sha256sum -c pentair-pool-control-1.2.0-sha256.txt
```

On Windows, run `Get-FileHash -Algorithm SHA256 <file>` for each installation file and compare the output with its entry in the checksum file. Use the checksum filename for the release you downloaded.

The named installation ZIPs contain the files needed to install or build each component. The GitHub-generated source archives on this downloads repository contain its documentation snapshot. Use the named installation files in the table above.

## How releases publish

1. A version tag matching the integration version starts the release workflow. The `verify` job uses the self-hosted `cormier-runners` to test Home Assistant behavior, the Alexa handler and release packaging rules, and to build and test the Docker bridge.
2. After verification passes, the `publish` job runs on `cormier-runners`. It builds the files from the tested tag and records the internal release.
3. A GitHub App scoped to the public companion receives a short-lived token. The job uploads the approved files to a public draft and verifies their SHA-256 hashes before publishing. The public tag points to the companion's documentation commit. Development commits and Git history stay private.

A failed check stops publication. When the self-hosted runners are unavailable, the workflow waits for a runner.

## Project status

For v1.2.0, both jobs passed on the self-hosted runners. All five public downloads were retrieved and their SHA-256 hashes matched the internal release. Physical controller and Echo verification are tracked on the [public roadmap](https://github.com/orgs/Cormier-Solutions-LLC/projects/9). See [[Troubleshooting and Verification]] for the checks to run during installation.

[Report an installation or compatibility issue](https://github.com/Cormier-Solutions-LLC/Pentair-Pool-Control-Releases/issues)
