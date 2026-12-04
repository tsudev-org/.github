# KẾ HOẠCH - `tsumind-org/.github` (hồ sơ tổ chức TsuMIND)

- **Mục tiêu**: hồ sơ org và tệp cộng đồng mặc định đúng tên TsuMIND, an toàn, đạt bộ quy ước; workflow dùng chung được bảo trì.
- **Ràng buộc đã chốt với chủ dự án**: 04/12/2026 - đổi hết sang TsuMIND/`tsumind.com` (phiếu HD-0007.dotgithub, NAMING_CONVENTION 21);
  03/12/2026 - chi phí 0 (huy hiệu có phí ⇒ không áp dụng); 02/12/2026 - iOS/macOS/Linux DỪNG (ADR-0009).
- **Ngoài phạm vi**: website `tsumind.com` (repo `tsumind-org/tsumind`), gói cài (scoop-bucket/homebrew-tap/linux-packages).

## Phase TM - Dọn tên TsuMIND + nền bộ quy ước

**Nghiệm thu**: `./scripts/check-standards.sh` đạt; `NAMING_LEGACY=full NAMING_STRICT=1 .standards/scripts/check-naming.sh` thoát 0 và chạy
trong CI; PR gộp vào `main`.
**Mô hình**: Sonnet

- [x] Sync bộ quy ước `v13.28.0` (`.standards/`, `scripts/check-standards.sh`, `scripts/sync-standards.sh`)
- [x] Đổi tên + liên kết ở `profile/README.md`, README, SECURITY, SUPPORT, CONTRIBUTING, LICENSE, FUNDING, mẫu issue, chú thích workflow
      (mọi URL mới kiểm `200` ngày 04/12/2026)
- [x] Giữ `pkg.tsudev.com` kèm `TMNC-EXCEPTION` (host mới chưa chạy); `allowlist-legacy.txt` chỉ `^logs/`
- [x] Gỡ `apple-ios-testflight.yml` (ADR-0009, cổng 5g) - ADR-0001
- [x] Thêm `.gitignore`, `AGENTS.md`, `logs/STATE.md`, `logs/LOCKS.md`, `.github/workflows/ci.yml` (cổng quy ước + cổng tên)
- [x] RQ1: gom 2 PR Dependabot (#5, #8) bằng `cherry-pick -x`; `docs/THREAT_MODEL.md` rủi ro chấp nhận
- [x] PR #10 xanh, gộp 04/12/2026 (`9c56d3d`, ruleset chưa đòi người duyệt - Approve bằng `nguoi-duyet` bị lớp quyền chặn); dismiss 5 cảnh báo
      Scorecard có lý do; đóng PR Dependabot #5, #8
- [ ] Đổi liên kết kho APT/RPM sang `pkg.tsumind.com` khi host mới trả `200` (repo `linux-packages` dựng)

## Phase HH - Hồ sơ OpenSSF Best Practices (C1)

**Nghiệm thu**: `docs/certification/openssf-best-practices.{json,md}` đủ mọi tiêu chí MUST (trả lời đúng sự thật, `N/A` có lý do cho repo
không có mã), chạy thử `bp-wsl.cjs new` + `fill` (chưa `--submit`), id ghi vào bảng dưới. Nộp khi chủ dự án ủy quyền đúng repo này.
**Mô hình**: Sonnet

- [x] Soạn hồ sơ theo mẫu `.standards/docs/certification/` (47 Met, 16 N/A, 4 Unmet chỉ ở tiêu chí SUGGESTED)
- [x] Tạo hồ sơ 17469, chạy thử điền 100%, nộp 04/12/2026 ⇒ **passing**; huy hiệu gắn vào README

## Kế hoạch huy hiệu

| Mã | Huy hiệu | Trạng thái | Hồ sơ | Hạn | Người làm |
| --- | --- | --- | --- | --- | --- |
| C1 | OpenSSF Best Practices | **passing** ([17469](https://www.bestpractices.dev/projects/17469), 04/12/2026) ⇒ silver | `docs/certification/openssf-best-practices.md` | silver: 31/03/2027 | agent |
| C2 | OpenSSF Scorecard | đang chạy (`.github/workflows/scorecard.yml` ghim SHA); đích >= 7 | `docs/THREAT_MODEL.md` mục 2 | liên tục | agent |
| C3 | Chữ ký + chứng thực bản phát hành | không áp dụng: repo không có Release | - | - | - |
| C4 | Microsoft Store | không áp dụng: không phải app Windows | - | - | - |
| C5 | winget / Scoop | không áp dụng: không phải app Windows | - | - | - |
| C6 | Ký mã Windows (SignPath) | không áp dụng: không có `.exe` | - | - | - |
| C7 | Microsoft WDSI báo nhầm | không áp dụng: không có tệp Windows | - | - | - |
| C8 | Google Play Console | không áp dụng: không phải app Android | - | - | - |
| C9 | Search Console + Bing (Domain `tsumind.com`) | không áp dụng: không có website riêng (trang org trên GitHub) | - | - | - |
| C10 | Nhãn hiệu | không áp dụng: có phí (nguyên tắc chi phí 0) | - | - | - |
| C11 | Quyền tác giả | không áp dụng: có phí (nguyên tắc chi phí 0) | - | - | - |

## Việc cần chủ dự án (agent không tự làm được)

- [ ] Ruleset `main` đòi 1 người duyệt (ADR-0011) - phiên điều phối áp; agent không tự sửa ruleset (ADR-0014 2.3 điểm 4)
