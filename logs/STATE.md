# STATE - `tsumind-org/.github`

## Chờ chủ dự án

- [OWNER] Quy tắc quyền cho `gh pr review --approve` bằng nhãn `nguoi-duyet` (ADR-0014 2.4) - hiện bị lớp quyền chặn; chủ dự án tự thêm qua `/permissions` nếu muốn agent tự Approve.

- [OWNER] Ruleset `main` đòi 1 người duyệt (ADR-0011) - hiện 0; phiên điều phối `tsumind-standards` áp (agent không tự sửa ruleset).
- [OWNER] Phase HH (C1 OpenSSF Best Practices): đăng nhập bestpractices.dev khi agent chạy thử điền; nộp khi ủy quyền đúng repo này.

## Vị trí hiện tại (04/12/2026)

- Phase TM (dọn tên TsuMIND, phiếu HD-0007.dotgithub) + RQ1: XONG - PR #10 gộp 04/12/2026 (`9c56d3d`). Còn mục chờ `pkg.tsumind.com`.
- Kế tiếp: Phase HH (hồ sơ C1 OpenSSF Best Practices).
- Bộ quy ước ghim `v13.28.0`. Cổng: `./scripts/check-standards.sh`, `NAMING_LEGACY=full NAMING_STRICT=1 .standards/scripts/check-naming.sh`.

## Bước tiếp

1. Phase HH - hồ sơ C1 OpenSSF Best Practices (`docs/PLAN.md`).
2. Khi `pkg.tsumind.com` trả `200`: đổi liên kết kho APT/RPM trong `profile/README.md`, bỏ `TMNC-EXCEPTION`.

## Nhật ký

- 04/12/2026 - HD-0007: sync `v13.28.0`; đổi tên/liên kết sang TsuMIND; gỡ workflow iOS (ADR-0001); thêm CI cổng tên; RQ1 kiểm kê
  (0 bí mật, 0 Dependabot alert, 7 cảnh báo Scorecard quy trình, 2 PR Dependabot gom vào PR của máy).
- 04/12/2026 - PR #10 (làn B, đã rà: ci.yml chỉ đọc, 2 SHA action đã dùng, chú thích workflow, LICENSE đổi tên chủ thể, script đồng bộ khớp MANIFEST);
  gộp không Approve vì ruleset đòi 0 người duyệt và lệnh Approve `nguoi-duyet` bị lớp quyền Claude Code chặn. Sau RQ1: code scanning mở 2
  (Code-Review, Branch-Protection - chờ ruleset ADR-0011), PR Dependabot 0. Phiếu gửi: KN-0015 (tsumind-standards), LO-0008 (linux-packages).
