# ADR-0001 - Gỡ workflow dùng chung `apple-ios-testflight.yml`

- **Trạng thái**: ĐÃ CHẤP NHẬN - 04/12/2026
- **Căn cứ**: bộ quy ước ADR-0009 mục 2.2 điểm 4 ("Workflow của nền tảng đã dừng: XOÁ") + cổng `check-standards.sh` 5g.

## Bối cảnh

Từ 02/12/2026 iOS/macOS/Linux DỪNG (ADR-0009, trừ Lotus Share Linux). Repo này giữ workflow dùng chung ký "Apple Distribution" +
tải lên TestFlight (phiếu 20261125-AP2). Đo 04/12/2026: không repo nào trên máy gọi workflow này (chỉ `virustotal.yml` được gọi,
ghim SHA `8a393eb`).

## Quyết định

Xoá `.github/workflows/apple-ios-testflight.yml`. Không giữ dạng "chỉ chạy tay" vì vẫn phải bảo trì (Dependabot, cổng 5g).
Repo gọi cũ (nếu có) đã ghim SHA nên SHA cũ vẫn chạy được tới khi đổi ghim.

## Khôi phục khi chủ dự án ấn định lịch iOS

```bash
git show 179e771:.github/workflows/apple-ios-testflight.yml > .github/workflows/apple-ios-testflight.yml
```

Rồi đổi tên cũ còn trong tệp sang TsuMIND, ghi `Lịch nền tảng (ADR-0009): iOS từ DD/MM/YYYY` vào `docs/ARCHITECTURE.md` (cổng 5g),
và mở PR riêng.
