# Biểu mẫu Test Case

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]`, bỏ mục không có nội dung và mọi lời hướng dẫn. Không dùng bảng. Mỗi test case phải đủ để tester làm tay và để AI viết kịch bản tự động mà không phải hỏi thêm. Điều chưa biết ghi `[CHƯA XÁC ĐỊNH: Q1]`.

---

# Test Case: [Tên tính năng]

- **Phiên bản:** [x.y], [ngày]
- **Nguồn:** [PRD / US / AC / UC / SRS, phiên bản]
- **Trong phạm vi:** [...]
- **Ngoài phạm vi:** [...]

## 1. Chuẩn bị chung

- **Môi trường:** [UAT / Staging], [địa chỉ hoặc nơi lấy địa chỉ]
- **Vai trò và tài khoản:** [A: bệnh nhân; B: bệnh nhân khác. Ghi nơi lấy mật khẩu, không ghi mật khẩu]
- **Tạo dữ liệu:** [Qua giao diện / API / nạp thẳng]
- **Thời gian:** [Giờ dùng để tính, múi giờ; có chỉnh được giờ hệ thống không]
- **Phụ thuộc:** [SMS, thanh toán: dùng thật hay giả lập; xem kết quả ở đâu]

**Dữ liệu dùng chung:**

- **TD-01:** [Giá trị cụ thể; thời gian viết theo công thức, ví dụ `bây giờ + 48 giờ`]

## 2. Test case

### TC-001: [Một hành vi được kiểm chứng]

`AC-01` · `P0` · `Functional` · `Tự động + Thủ công`

**Chuẩn bị:**

- [Trạng thái ban đầu và dữ liệu riêng của test case này, TD-01]

**Bước:**

1. [Ai] [hành động] "[tên nút, ô hoặc thao tác]" [với giá trị cụ thể]
2. [...]

**Kết quả mong đợi:**

- **Sau bước 1:** [Đối tượng] = "[giá trị]", xem ở [màn hình / phản hồi API / dữ liệu]
- **Sau bước 2:** [Điều phải giữ nguyên] vẫn = "[giá trị]"

**Dọn dẹp:** [Dữ liệu cần xóa hoặc trả lại; bỏ nếu không cần]

## 3. Độ bao phủ

- **AC-01** ([kịch bản]): TC-001, TC-002. [Đủ / Một phần, chờ Q1 / Chưa có, vì ...]

## 4. Câu hỏi và khoảng trống

- **Q1:** [Câu hỏi] | Chặn: [TC nào] | Người trả lời: [vai trò]
- **Để tự động hóa còn cần:** [Điều chưa có: địa chỉ, cách tạo dữ liệu, cách đọc SMS, mã định danh phần tử]
