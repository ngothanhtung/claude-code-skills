# Biểu mẫu Use Case

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]`, bỏ mục không có nội dung và mọi lời hướng dẫn. Viết tiếng Việt, chỉ giữ thuật ngữ chuyên ngành. Cách điền từng trường: [template-guide.md](../references/template-guide.md); bài mẫu: [examples.md](../references/examples.md).
>
> **Mã:** Use Case `UC-[mô-đun]-[số]`, quy trình thay thế `.TT.[số]`, ngoại lệ `.NL.[số]`, vấn đề mở `CĐ-[số]`.
>
> **Phân biệt:** quy trình thay thế là đường khác vẫn đạt mục tiêu; ngoại lệ là lỗi hoặc từ chối khiến mục tiêu chưa đạt.

---

## UC-[mô-đun]-[số]: [Động từ + đối tượng]

[2–3 câu: vì sao tác nhân cần làm, hệ thống làm gì, kết thúc với kết quả nào.]

- **Tác nhân chính:** [Một vai trò cụ thể]
- **Tác nhân phụ:** [Hệ thống hoặc người hỗ trợ]
- **Mức ưu tiên:** [Cao / Trung bình / Thấp], [lý do]
- **Tần suất sử dụng:** [Số lần / thời gian; lúc cao điểm]
- **Người tạo:** [Tên, vai trò], [YYYY-MM-DD] | **Cập nhật:** [Tên], [YYYY-MM-DD]

### Điều kiện tiên quyết

1. [Điều kiện hệ thống kiểm tra được trước khi bắt đầu]

### Điều kiện kết quả

1. [Dữ liệu hoặc trạng thái đã thay đổi khi thành công]

### Quy trình chính

1. [Tác nhân] [hành động].
2. Hệ thống [phản hồi].

### Quy trình thay thế

**UC-[mô-đun]-[số].TT.1: [Tên]**. Tại bước [n], nếu [điều kiện]:

1. [Bước thực hiện]
2. Quay lại bước [m].

### Ngoại lệ

**UC-[mô-đun]-[số].NL.1: [Tên]**

- **Kích hoạt:** Tại bước [n], [điều kiện].
- **Phản hồi:** [Hệ thống làm gì, người dùng thấy gì]
- **Trạng thái cuối:** [Dữ liệu nào đổi, dữ liệu nào giữ nguyên; người dùng làm gì tiếp]

### Bao gồm

- UC-[mô-đun]-[số]: [Tên], gọi tại bước [n]

### Yêu cầu đặc biệt

- **[Hiệu suất / Bảo mật / Độ tin cậy / Tuân thủ]:** [Chỉ nhóm có căn cứ]

### Giả định

1. [Điều đang tin là đúng nhưng chưa xác nhận]

### Vấn đề mở

- **CĐ-1:** [Câu hỏi] | Người trả lời: [vai trò]
