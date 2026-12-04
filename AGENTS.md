# AGENTS.md - `tsumind-org/.github`

Repo hồ sơ tổ chức TsuMIND: trang hồ sơ org (`profile/README.md`), tệp cộng đồng mặc định (CODE_OF_CONDUCT, CONTRIBUTING,
SECURITY, SUPPORT, mẫu issue/PR, FUNDING) và workflow dùng chung `virustotal.yml`. Không có mã chạy được, không phát hành.
Bản sao thư mục trên máy: `~/projects/tsudev-org-dotgithub` (tên thư mục cũ, đổi theo ADR-0010 của bộ quy ước). <!-- TMNC-EXCEPTION: đường dẫn thư mục máy, phiên điều phối đổi theo ADR-0010 -->

## Bắt buộc đọc

1. `.standards/AGENTS.md` - quy tắc chung mọi repo (bộ quy ước ghim ở `.standards-version`).
2. `logs/STATE.md` (vị trí hiện tại) → `docs/PLAN.md` (Phase còn `- [ ]`) → phiếu `MỞ` trong `logs/handover/`.
3. `logs/LOCKS.md` trước khi sửa tệp.

## Quy tắc riêng của repo

- Tên: chỉ TsuMIND / `tsumind.com` / `tsumind-org` (`NAMING_CONVENTION.md` mục 21). Cổng CI:
  `NAMING_LEGACY=full NAMING_STRICT=1 .standards/scripts/check-naming.sh`; chỗ còn tên cũ hợp lệ khai `TMNC-EXCEPTION` hoặc
  `allowlist-legacy.txt`. Mở địa chỉ mới thấy `200` rồi mới đổi liên kết.
- `virustotal.yml` là workflow DÙNG CHUNG: các repo app gọi bằng SHA ghim, nên sửa ở đây không tự lan sang repo gọi. Đổi đầu vào/đầu ra
  ⇒ phiếu `HD` tới mọi repo gọi (`grep -rn "\.github/workflows/virustotal.yml@" ~/projects/*/.github`).
- Không thêm workflow của nền tảng đang DỪNG (Linux/macOS/iOS, ADR-0009).
- `profile/README.md` hiển thị công khai trên trang org: mỗi sản phẩm mới/đổi tên/đổi URL cập nhật ở đây cùng đợt với phiếu `WEB`.
- PR của máy: tự làm trọn theo `.standards/docs/AGENT_PROTOCOL.md` mục 6.3.1 + ADR-0014 (kiểm `kiem-tai-khoan-may.sh`, Approve bằng
  nhãn `nguoi-duyet`, gộp không `--admin`). PR/push từ tài khoản ngoài máy ⇒ báo chủ dự án, không tự gộp.

## Lệnh kiểm

```bash
./scripts/check-standards.sh
./scripts/sync-standards.sh --check
NAMING_LEGACY=full NAMING_STRICT=1 .standards/scripts/check-naming.sh
```
