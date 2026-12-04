# THREAT_MODEL.md - `tsumind-org/.github`

## 1. Tài sản và bề mặt

| Tài sản | Rủi ro chính | Biện pháp |
| --- | --- | --- |
| `profile/README.md` (trang org công khai), tệp cộng đồng mặc định | Liên kết bị tráo sang trang lừa đảo, lệnh cài độc | Chỉ liên kết `https://tsumind.com`/`tsumind-org`; lệnh cài trỏ script có `.sha256` công khai; PR qua CI + người duyệt |
| `.github/workflows/virustotal.yml` (workflow dùng chung) | Repo gọi bị chèn mã qua workflow dùng chung | Repo gọi ghim SHA đầy đủ; `permissions: {}` ở gốc, job chỉ `contents: write`; action ghim SHA; Dependabot nâng SHA |
| `scorecard.yml` | Token ghi SARIF bị lạm dụng | Chỉ `security-events: write` + `id-token: write` ở job, chạy trên `main`/lịch |

Không có mã chạy được, không phát hành, không dữ liệu người dùng, không bí mật trong repo (gitleaks + tsuguard toàn lịch sử: 0, đo 04/12/2026).

## 2. Rủi ro chấp nhận (cảnh báo Scorecard không sửa được ở mức repo)

Đo 04/12/2026 bằng `.standards/scripts/gh-ra-quet.sh --sau` (phiếu RQ1). Mỗi dòng dưới đây là lý do dismiss "won't fix" trên tab Code scanning.

| Cảnh báo | Lý do chấp nhận | Xem lại khi |
| --- | --- | --- |
| CITests | Repo không có mã chạy được nên không có test; CI chạy cổng quy ước + cổng tên (`ci.yml`) | Repo có mã chạy được |
| Fuzzing | Không có mã xử lý dữ liệu không tin cậy | Như trên |
| SAST | CodeQL default setup đã bật (ngôn ngữ `actions`); Scorecard tính trên 30 commit gần nhất nên điểm tự lên dần | Sau 30 commit có CodeQL |
| Maintained | Repo hồ sơ ít thay đổi theo bản chất; Dependabot và cổng định kỳ vẫn chạy | Không |
| CIIBestPractices | Chưa có huy hiệu OpenSSF Best Practices - đang lập theo Kế hoạch huy hiệu (C1, `docs/PLAN.md`) | Khi có huy hiệu C1 |

KHÔNG dismiss: **Code-Review**, **Branch-Protection** - phiên điều phối áp ruleset 1 người duyệt theo ADR-0011 (bộ quy ước).
