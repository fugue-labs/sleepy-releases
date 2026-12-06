# sleepy

> Point the Sleepy worker at benchmarked code and get a verified faster version.

Sleepy is an evolutionary code-optimization service with a code-blind hosted
control plane. The service keeps durable run commands, leases, quotas, and
source-free progress. The companion client on your machine owns the search
engine, model session, source, candidates, evaluator, and raw evidence.

The trust boundary is the product:

- The hosted service never receives or executes your source code.
- Your model credentials and provider payloads stay in the client-owned worker.
- Candidate execution and evaluation happen locally in a pinned, fail-closed
  OCI sandbox.
- Every benchmark is guarded by the project's correctness tests, and the final
  champion is re-verified immediately before it can be written.
- The provider-neutral executor/job protocol is the supported product contract.
  The hosted MCP endpoint is for source-free inspection only.

This public repository distributes the proprietary companion client. Binaries
are licensed under the [Sleepy Binary License Agreement](EULA.md).

## Verify a Go patch offline

Already have a candidate? With Sleepy 0.8.7 or later, start with:

```bash
sleepy verify --help
```

Run from the root of a flat, standard-library-only Go module. Supply the
target file, a replacement outside the checkout, one exact benchmark, and an
existing local Docker Unix socket. See the [offline verifier guide](https://sleepy.run/llms.txt)
for the supported toolchain and evaluator image.

Verification does not need a Sleepy account, workspace key, or model provider.
It returns a machine-readable verdict and does not apply the patch.

## Quick start

Follow the [first-run guide](https://sleepy.run/start) to install the CLI, connect
a model provider, and try a disposable Go sample. The guide supplies the target
and benchmark for the project check and worker. You can run the sample’s tests
and benchmark without a Sleepy account or Docker.

To optimize changed benchmarked Go files and open an evidence-bearing,
policy-gated pull request through your authenticated GitHub CLI:

```bash
gh auth status
sleepy ci --server https://sleepy.run --base origin/main --create-pr
```

`sleepy ci --create-pr` applies only re-verified wins, commits only those target
files, runs tests and static checks, evaluates API/dependency/unsafe/diff-size/
licensing/provenance gates, pushes once, and opens a PR with measurement and
replay evidence.

## Install

Choose an approved version from [Releases](https://github.com/fugue-labs/sleepy-releases/releases),
download the installer sealed with that exact release, inspect it, and run it:

```bash
version='<reviewed-version>'
curl --proto '=https' --tlsv1.2 -fsSLo install.sh \
  "https://github.com/fugue-labs/sleepy-releases/releases/download/v${version}/install.sh"
less install.sh
SLEEPY_VERSION="${version}" sh install.sh
```

Release archives support macOS (Apple Silicon and Intel) and Linux (amd64 and
arm64). Verify the archive against the checksum file attached to the release.

## Observe and audit

```bash
sleepy watch <run-id> --server https://sleepy.run
sleepy status <run-id> --server https://sleepy.run
sleepy export <run-id> --lineage
sleepy export <run-id> --pareto
```

Run exports on the executor that ran the campaign; the hosted service does not
receive raw evidence.

Cancellation is distinct from convergence: a cancelled run remains available
for export but never auto-applies its current champion.

## Telemetry

The client collects anonymous operational metrics such as command, evaluator
type, language, provider name, duration, and generation count. It does not send
source, local paths, prompts, provider payloads, keys, or raw benchmark output.
Disable telemetry with `SLEEPY_NO_TELEMETRY=1`, `--no-telemetry`, or
`sleepy config set telemetry false`.

## Support and policies

- Start: https://sleepy.run/start
- Status: https://sleepy.run/status
- Support: https://sleepy.run/support
- Privacy: https://sleepy.run/privacy
- Terms: https://sleepy.run/terms

Open public bugs and questions in this repository's issue tracker. Never attach
source code, API keys, OAuth tokens, private run exports, or proprietary
benchmark output to a public issue.
