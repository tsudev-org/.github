# STATE - `tsumind-org/.github`

## Chờ chủ dự án

- [OWNER] Ruleset `main` đòi 1 người duyệt (ADR-0011) - hiện 0; phiên điều phối `tsumind-standards` áp (agent không tự sửa ruleset).
- [OWNER] Phase HH (C1 OpenSSF Best Practices): đăng nhập bestpractices.dev khi agent chạy thử điền; nộp khi ủy quyền đúng repo này.

## Vị trí hiện tại (04/12/2026)

- Phase TM (dọn tên TsuMIND, phiếu HD-0007.dotgithub) + RQ1: nhánh `tm/hd-0007-doi-ten-tsumind`, xem `docs/PLAN.md`.
- Bộ quy ước ghim `v13.28.0`. Cổng: `./scripts/check-standards.sh`, `NAMING_LEGACY=full NAMING_STRICT=1 .standards/scripts/check-naming.sh`.

## Bước tiếp

1. Phase HH - hồ sơ C1 OpenSSF Best Practices (`docs/PLAN.md`).
2. Khi `pkg.tsumind.com` trả `200`: đổi liên kết kho APT/RPM trong `profile/README.md`, bỏ `TMNC-EXCEPTION`.

## Nhật ký

- 04/12/2026 - HD-0007: sync `v13.28.0`; đổi tên/liên kết sang TsuMIND; gỡ workflow iOS (ADR-0001); thêm CI cổng tên; RQ1 kiểm kê
  (0 bí mật, 0 Dependabot alert, 7 cảnh báo Scorecard quy trình, 2 PR Dependabot gom vào PR của máy).
