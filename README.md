# tsumind-org/.github

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17469/badge)](https://www.bestpractices.dev/projects/17469)

Organization-wide defaults for [tsumind-org](https://github.com/tsumind-org) (TsuMIND): the profile shown on the organization page
(`profile/README.md`) and the community health files (code of conduct, contributing guide, security policy, support,
issue and pull request templates, funding link) that GitHub applies to every repository without its own copy.

## Workflow dùng chung

| Tệp | Việc | Cách gọi |
| --- | --- | --- |
| `.github/workflows/virustotal.yml` | Quét tệp của một Release trên VirusTotal, ghi link báo cáo vào Release notes, có engine gắn cờ ⇒ Release về nháp (`DISTRIBUTION_TRUST.md` mục 3). Chưa có `VT_API_KEY` ⇒ bỏ qua, không chặn. | `uses: tsumind-org/.github/.github/workflows/virustotal.yml@<SHA>` - ví dụ đầy đủ ở đầu tệp |

Workflow ký iOS + TestFlight (`apple-ios-testflight.yml`) đã gỡ ngày 04/12/2026 vì iOS/macOS đang DỪNG theo ADR-0009 của bộ quy ước;
cách khôi phục ở [`docs/adr/0001-go-workflow-ios-testflight.md`](docs/adr/0001-go-workflow-ios-testflight.md).

Quy tắc làm việc cho lập trình viên/agent: [`AGENTS.md`](AGENTS.md).
