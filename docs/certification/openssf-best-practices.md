# OpenSSF Best Practices - `tsumind-org/.github`

Hồ sơ tự chứng nhận mức _passing_ trên [bestpractices.dev](https://www.bestpractices.dev/) theo `CERTIFICATION.md` (ADR-0012) của bộ quy ước.
Nguồn sự thật: [`openssf-best-practices.json`](openssf-best-practices.json) (công cụ `bp-wsl.cjs` điền từ tệp này); tệp này là bản cho người đọc.
Mỗi `Met` có bằng chứng kiểm được trên `main`; chỗ không áp dụng ghi `N/A` kèm lý do, chỗ chưa có ghi `Unmet`.

_English: self-certification answers for the OpenSSF Best Practices passing level; every `Met` links to evidence on `main`._

- Hồ sơ: [17469](https://www.bestpractices.dev/projects/17469) (chủ hồ sơ: GitHub `tsumind-tsudev`) <!-- TMNC-EXCEPTION: tên tài khoản GitHub hiện có -->
- Đối chiếu: 04/12/2026, bộ quy ước 13.28.0
- **Kết quả**: NỘP 04/12/2026 ⇒ được cấp **passing** (100%; silver 15%). Unmet chỉ ở tiêu chí SUGGESTED: `version_semver`, `version_tags`, `dynamic_analysis`, `dynamic_analysis_enable_assertions`

| Tiêu chí | Trạng thái | Bằng chứng / justification |
| --- | --- | --- |
| `description_good` | Met | README.md states in English what the repository provides: the TsuMIND organization profile, the community health files GitHub applies to every repository without its own copy, and a reusable VirusTotal workflow: https://github.com/tsumind-org/.github/blob/main/README.md |
| `interact` | Met | README.md explains how to use the reusable workflow (uses: ...@<SHA>); CONTRIBUTING.md and the issue forms explain how to report problems and contribute: https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md |
| `contribution` | Met | CONTRIBUTING.md (section Pull requests) describes the process: open an issue first, one change per pull request, Conventional Commits, green CI: https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md |
| `contribution_requirements` | Met | CONTRIBUTING.md lists the acceptance requirements: one change per PR, existing style, Conventional Commits, CI green, tests where the repository has tests: https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md |
| `floss_license` | Met | MIT License: https://github.com/tsumind-org/.github/blob/main/LICENSE |
| `floss_license_osi` | Met | MIT is OSI approved; GitHub detects the license as MIT. |
| `license_location` | Met | The license is in the standard location LICENSE at the repository root: https://github.com/tsumind-org/.github/blob/main/LICENSE |
| `documentation_basics` | Met | README.md documents what each file is for and how to call the reusable workflow; the workflow header documents inputs, secrets and behaviour: https://github.com/tsumind-org/.github/blob/main/.github/workflows/virustotal.yml |
| `documentation_interface` | Met | The only external interface is the reusable workflow; its inputs, outputs, secrets and permissions are documented in the header of https://github.com/tsumind-org/.github/blob/main/.github/workflows/virustotal.yml and in README.md. |
| `sites_https` | Met | The project home is the GitHub repository https://github.com/tsumind-org/.github (HTTPS only); the ecosystem site https://tsumind.com is HTTPS only. |
| `discussion` | Met | GitHub Issues and pull requests are public, searchable, URL-addressable and open to anyone with a GitHub account: https://github.com/tsumind-org/.github/pulls?q=is%3Apr |
| `english` | Met | README.md, CONTRIBUTING.md, SECURITY.md, SUPPORT.md and the issue forms are in English (with short Vietnamese notes); reports are accepted in English. |
| `maintained` | Met | Actively maintained: pull requests merged in December 2026, Dependabot updates for pinned actions, weekly OpenSSF Scorecard runs: https://github.com/tsumind-org/.github/commits/main |
| `repo_public` | Met | Public git repository on GitHub: https://github.com/tsumind-org/.github |
| `repo_track` | Met | git records who changed what and when; changes go through pull requests: https://github.com/tsumind-org/.github/commits/main |
| `repo_interim` | Met | All work, including interim versions, is pushed to branches in the public repository and merged through pull requests: https://github.com/tsumind-org/.github/pulls?q=is%3Apr |
| `repo_distributed` | Met | git (a distributed version control system) on GitHub. |
| `version_unique` | Met | The repository is consumed by git commit: callers pin the reusable workflow to a full 40-character commit SHA (README.md, workflow header), which uniquely identifies every version used. |
| `version_semver` | Unmet | No numbered releases are published; consumers pin a full commit SHA instead. |
| `version_tags` | Unmet | No release tags; consumers pin a full commit SHA instead. |
| `release_notes` | N/A | No releases are published (consumers pin commit SHAs); every change is described in its merged pull request: https://github.com/tsumind-org/.github/pulls?q=is%3Apr+is%3Amerged |
| `release_notes_vulns` | N/A | No releases and no publicly known vulnerability has been fixed in this repository. |
| `report_process` | Met | Problems are reported through GitHub Issues using the bug report form: https://github.com/tsumind-org/.github/issues/new/choose |
| `report_tracker` | Met | GitHub Issues with bug report and feature request forms: https://github.com/tsumind-org/.github/issues |
| `report_responses` | Met | No external bug report has been filed so far; the maintainer reads every issue and acknowledges reports within days. |
| `enhancement_responses` | Met | No external enhancement request has been filed so far; the feature request form routes requests to the maintainer, who answers each one. |
| `report_archive` | Met | GitHub Issues are public and searchable: https://github.com/tsumind-org/.github/issues?q=is%3Aissue |
| `vulnerability_report_process` | Met | SECURITY.md describes how to report vulnerabilities privately: https://github.com/tsumind-org/.github/blob/main/SECURITY.md |
| `vulnerability_report_private` | Met | GitHub private vulnerability reporting is enabled: https://github.com/tsumind-org/.github/security/advisories/new |
| `vulnerability_report_response` | Met | No vulnerability report was received in the last 6 months; SECURITY.md commits to a first reply within 7 days. |
| `build` | N/A | Nothing is built: This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `build_common_tools` | N/A | Nothing is built: This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `build_floss_tools` | N/A | Nothing is built: This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `test` | Met | The FLOSS check suite in the repository runs automatically in CI on every pull request and push to main (https://github.com/tsumind-org/.github/blob/main/.github/workflows/ci.yml): scripts/check-standards.sh, scripts/sync-standards.sh --check and the naming gate validate the published content; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `test_invocation` | Met | The checks are invoked with standard commands documented in AGENTS.md: ./scripts/check-standards.sh, ./scripts/sync-standards.sh --check, .standards/scripts/check-naming.sh: https://github.com/tsumind-org/.github/blob/main/AGENTS.md |
| `test_most` | Met | All repository content is covered: the gates check file conventions, sensitive files, workflow rules (pinned actions, platform policy) and naming on every file tracked by git. |
| `test_continuous_integration` | Met | GitHub Actions runs the checks on every pull request and on main: https://github.com/tsumind-org/.github/blob/main/.github/workflows/ci.yml |
| `test_policy` | Met | CONTRIBUTING.md: CI must be green and new behaviour needs a test where the repository has tests: https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md |
| `tests_are_added` | Met | The most recent major change (December 2026, PR #10) added the CI checks together with the change: https://github.com/tsumind-org/.github/pull/10 |
| `tests_documented_added` | Met | CONTRIBUTING.md (Pull requests, item 4) documents that CI must pass and new behaviour needs a test: https://github.com/tsumind-org/.github/blob/main/CONTRIBUTING.md |
| `warnings` | Met | Workflows are analysed by CodeQL (GitHub Actions language, default setup) on every push and pull request; the repository gates fail the CI on any rule violation. |
| `warnings_fixed` | Met | No open CodeQL alert; gate failures block merging. |
| `warnings_strict` | Met | Gates run in strict mode (NAMING_STRICT=1) and any finding fails CI: https://github.com/tsumind-org/.github/blob/main/.github/workflows/ci.yml |
| `know_secure_design` | Met | The maintainer applies the TsuMIND security baseline (least privilege, pinned dependencies, no secrets in repositories, signed releases): workflows use permissions: {} at top level, per-job minimal permissions and actions pinned by full SHA. |
| `know_common_errors` | Met | The maintainer knows the common errors for GitHub Actions (script injection from untrusted inputs, pull_request_target, over-broad GITHUB_TOKEN permissions, unpinned actions) and avoids them; the threat model lists the mitigations: https://github.com/tsumind-org/.github/blob/main/docs/THREAT_MODEL.md |
| `crypto_published` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_call` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_floss` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_keylength` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_working` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_weaknesses` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_pfs` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_password_storage` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `crypto_random` | N/A | N/A: the repository implements no cryptography; This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `delivery_mitm` | Met | Content is delivered only through GitHub over HTTPS; callers reference the workflow by full commit SHA, which also protects against tampering. |
| `delivery_unsigned` | Met | No hashes are retrieved over HTTP; the workflow talks to the VirusTotal API over HTTPS only. |
| `vulnerabilities_fixed_60_days` | Met | No unpatched vulnerability: 0 open Dependabot alerts, 0 open code scanning security alerts (December 2026). |
| `vulnerabilities_critical_fixed` | Met | No critical vulnerability has been reported. |
| `no_leaked_credentials` | Met | No credentials in the repository: secret scanning with push protection is enabled and gitleaks over the full history reports 0 findings; secrets are passed by callers via GitHub Secrets. |
| `static_analysis` | Met | CodeQL default setup analyses the GitHub Actions workflows on every push and pull request: https://github.com/tsumind-org/.github/security/code-scanning |
| `static_analysis_common_vulnerabilities` | Met | CodeQL actions queries detect common workflow vulnerabilities (code injection, untrusted checkout, excessive permissions). |
| `static_analysis_fixed` | Met | No medium or higher severity static analysis finding is open. |
| `static_analysis_often` | Met | CodeQL runs on every push to main and on every pull request. |
| `dynamic_analysis` | Unmet | No dynamic analysis tool is run: This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). Accepted risk recorded in docs/THREAT_MODEL.md (Fuzzing). |
| `dynamic_analysis_unsafe` | N/A | No C/C++ or other memory-unsafe code. |
| `dynamic_analysis_enable_assertions` | Unmet | Not applicable in practice (no executable program), and the form does not accept N/A: This repository contains no executable program: it holds the organization profile, default community health files and one reusable GitHub Actions workflow (virustotal.yml). |
| `dynamic_analysis_fixed` | N/A | No dynamic analysis findings; no executable program. |
