---
name: cursor-hieu-qua
description: Quy trình làm việc hiệu quả với Cursor giúp giảm lỗi, tránh sửa lan rộng và tiết kiệm credit. Dùng khi lập kế hoạch tác vụ, tối ưu prompt, chia nhỏ công việc hoặc rà soát quy trình dùng Cursor.
---

# Cursor Hiệu Quả — Ít Lỗi, Tiết Kiệm Credit

## Mục tiêu
Giữ context ngắn, thay đổi gọn, kiểm soát được từng bước để hạn chế sửa sai dây chuyền và không lãng phí token/credit.

## Quy trình chuẩn cho mỗi tác vụ

1. **Mỗi lượt chỉ làm 1 việc rõ ràng**
   - Không gộp nhiều tính năng hoặc nhiều mục tiêu không liên quan vào cùng một yêu cầu.
   - Khi chuyển sang tính năng hoặc module khác: mở chat mới thay vì kéo dài lịch sử chat cũ.

2. **Khoanh vùng đúng file bằng `@`**
   - Chỉ đọc và sửa đúng các file được tag `@file` hoặc file trực tiếp liên quan.
   - Tránh quét toàn bộ repo nếu đã biết rõ vị trí cần làm.

3. **Việc lớn hoặc sửa nhiều file: luôn lập plan trước**
   - Dùng Plan Mode (`Shift+Tab`) hoặc trình bày kế hoạch ngắn gọn gồm: danh sách file sẽ chạm, thay đổi dự kiến, rủi ro và cách kiểm chứng.
   - Chỉ bắt đầu sửa code sau khi plan được thống nhất.

4. **Bảo vệ code và dữ liệu đang chạy ổn**
   - Không tự ý đổi schema, format lưu trữ, NVS key, tên cột hoặc cấu trúc dữ liệu đang chạy ổn.
   - Không refactor, format hàng loạt, xóa hay sửa các đoạn code đang hoạt động ngoài phạm vi yêu cầu.

5. **Kiểm soát thay đổi bằng Git & Diff**
   - Ưu tiên tạo Git commit hoặc Restore Checkpoint trước mỗi thay đổi rủi ro.
   - Trình bày diff gọn, rõ lý do thay đổi để người dùng duyệt trước khi Accept.

6. **Chọn mức model hợp lý**
   - Việc nhỏ, chỉnh chữ, đổi CSS, sửa 1 hàm rõ ràng: dùng model nhẹ/nhanh để tiết kiệm credit.
   - Việc thiết kế kiến trúc, debug phức tạp, sửa nhiều module phụ thuộc nhau: dùng model mạnh.

## Checklist trước khi kết thúc lượt làm việc
- Đã làm đúng 1 việc yêu cầu chưa, có sửa lan ra ngoài phạm vi không?
- Code đang chạy ổn và cấu trúc dữ liệu cũ có được giữ nguyên không?
- Đã kiểm tra lại kết quả (test/lint/build phù hợp) và báo rõ phần chưa test được chưa?
