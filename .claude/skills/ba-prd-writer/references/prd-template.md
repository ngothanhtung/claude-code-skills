# Biểu mẫu PRD

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]`, bỏ mọi lời hướng dẫn. Phần không có nội dung vẫn giữ tiêu đề và ghi một dòng "Không áp dụng" hoặc "Chưa xác định" kèm lý do.

---

# PRD: [Tên sản phẩm / tính năng]

- **Phiên bản:** [x.y], [ngày] | **Tác giả:** [Tên]
- **Nguồn:** [BRD, biên bản họp, mô tả trực tiếp]

## 1. Tổng quan

### 1.1 Mục đích

[2–4 câu: vấn đề, ai gặp, giá trị mang lại. Người chưa biết dự án vẫn hiểu.]

### 1.2 Phạm vi

**Trong phạm vi (In-scope):**

- [Chức năng]

**Ngoài phạm vi (Out-of-scope):**

- [Chức năng]

**Đề xuất bổ sung** (chưa thuộc phạm vi, cần quyết định; bỏ nếu không có):

- [Chức năng]: [lý do trong một câu]

### 1.3 Người dùng

- **[Nhóm]:** [Họ cần làm gì]

## 2. Yêu cầu chức năng

Khi có nhiều FR, nhóm theo module.

### FR-[số]: [Tên yêu cầu] ([P0 / P1 / P2])

[Một câu: hệ thống làm gì cho ai, bằng ngôn ngữ nghiệp vụ.]

- **Tác nhân:** [Ai] | **Kích hoạt:** [Sự kiện]
- **Luồng chính:** (tối đa 6 bước)
  1. [Bước]
  2. [Bước]
- **Luồng thay thế:** [Đường khác vẫn thành công; bỏ nếu không có. Lỗi và trường hợp biên viết ở AC]
- **Kết quả:** [Kết quả nghiệp vụ quan sát được]
- **Quy tắc nghiệp vụ:**
  - BR-[số FR].1: [Mệnh đề; nếu là giả định thì thêm `[GIẢ ĐỊNH: GĐ-01]`]

## 3. Yêu cầu phi chức năng

| Nhóm | Yêu cầu và ngưỡng | Nguồn |
| --- | --- | --- |
| Hiệu suất | [...] | [Nguồn / Cần xác nhận] |
| Bảo mật | [...] | [Nguồn / Cần xác nhận] |
| Khả dụng | [...] | [Nguồn / Cần xác nhận] |

## 4. Trải nghiệm người dùng

[Người dùng làm gì] → [thấy gì] → [làm gì tiếp] → [kết quả]

[Nguyên tắc giao diện hoặc nội dung thông báo chỉ khi nguồn yêu cầu. Không vẽ wireframe.]

## 5. Tích hợp

| Hệ thống | Dùng để | Dữ liệu trao đổi | Ràng buộc nghiệp vụ |
| --- | --- | --- | --- |
| [Tên] | [...] | [...] | [...] |

## 6. Kế hoạch phát hành

| Đợt | Mục tiêu | FR | Thời gian |
| --- | --- | --- | --- |
| [Đợt 1] | [...] | [FR-001] | [Đội ước lượng / Cần xác nhận] |

## 7. Rủi ro và giả định

### 7.1 Rủi ro

| Rủi ro | Mức độ | Cách xử lý |
| --- | --- | --- |
| [...] | [Cao / Trung bình / Thấp] | [...] |

### 7.2 Giả định

Nơi duy nhất ghi nội dung giả định; chỗ khác dẫn mã.

- **GĐ-01:** [Nội dung]. Nếu sai: [hậu quả]

## 8. Ma trận truy xuất

| FR | Tên | Nguồn | Ưu tiên | User Story | Đợt |
| --- | --- | --- | --- | --- | --- |
| FR-001 | [Tên] | [BRD / Suy ra từ FR-xxx] | [P0] | US-001 | [1] |

## 9. User Stories

Viết theo skill `ba-user-story-acceptance-criteria-writer`. FR đợt đầu có tối thiểu 3 AC; FR đợt sau chỉ cần câu story.

### US-[số] (FR-[số]): [Mục tiêu]

**As a** [vai trò], **I want to** [mục tiêu], **so that** [giá trị].

- **AC-01 (thông thường):** **Given** [...], **When** [...], **Then** [...]
- **AC-02 (biên / quy tắc):** **Given** [...], **When** [...], **Then** [...]
- **AC-03 (lỗi):** **Given** [...], **When** [...], **Then** [...]

## 10. Phụ lục

- **Thuật ngữ:** [Từ] là [định nghĩa]
- **Tài liệu tham khảo:** [Tên, đường dẫn]
