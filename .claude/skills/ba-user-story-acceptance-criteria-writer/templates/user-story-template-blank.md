# Biểu mẫu User Story và Acceptance Criteria

> **Cách dùng:** chép phần "Bản gọn" cho mỗi story, thay `[...]`, bỏ mục không có nội dung và mọi lời hướng dẫn. Điều chưa biết ghi `[CẦN XÁC NHẬN: ...]`. Chỉ thêm "Phần hồ sơ" khi cần phê duyệt hoặc người dùng muốn bản chi tiết. Điều kiện đạt theo [checklist](../checklists/quality-checklist.md); bài mẫu ở [ví dụ đã điền](./user-story-template-example.md).

---

## Bản gọn (mặc định)

### US-[TÍNH_NĂNG]-[SỐ]: [Mục tiêu nghiệp vụ]

**As a** [vai trò và hoàn cảnh], **I want to** [điều muốn làm], **so that** [giá trị nhận được].

**Nguồn:** [FR hoặc mô tả] | **Ưu tiên:** [Theo nguồn / Cần xác nhận] | **Trạng thái:** [Draft / Review / Approved]

#### AC-01: [Tình huống thông thường]

- **Given** [vai trò, trạng thái và dữ liệu ban đầu]
- **When** [một sự kiện]
- **Then** [kết quả quan sát được]

#### AC-02: [Tình huống biên hoặc quy tắc nghiệp vụ]

- **Given** [điều kiện biên]
- **When** [một sự kiện]
- **Then** [kết quả theo quy tắc]

#### AC-03: [Tình huống lỗi hoặc bị từ chối]

- **Given** [điều kiện gây lỗi]
- **When** [một sự kiện]
- **Then** [lý do người dùng nhận được]
- **And** [dữ liệu giữ nguyên hay thay đổi]

**INVEST:** [Đạt cả 6 / tiêu chí chưa đạt hoặc cần xác nhận, kèm lý do]

**Câu hỏi mở:**

- [Câu hỏi] | Người trả lời: [vai trò]

---

## Phần hồ sơ (khi cần phê duyệt)

- **Phạm vi:** [Bao gồm / Không bao gồm]
- **Phụ thuộc:** [US hoặc điều kiện]
- **Giả định:** [Chưa xác nhận]
- **Ước lượng:** [Do đội cung cấp]
- **Definition of Done:** [Dẫn thỏa thuận của đội]
- **Phiên bản:** [x.y], [ngày] | **Phê duyệt:** [Chưa có / người, ngày, phiên bản]
- **Thay đổi:** [Nội dung; mã cũ → mã mới]

| INVEST | Kết quả | Căn cứ hoặc việc cần làm |
| --- | --- | --- |
| Independent | [Đạt / Cần cải thiện / Cần xác nhận] | [...] |
| Negotiable | [...] | [...] |
| Valuable | [...] | [...] |
| Estimable | [...] | [...] |
| Small | [...] | [...] |
| Testable | [...] | [...] |

---

## Truy vết (một bảng cho cả bộ, khi có nhiều FR hoặc tách story)

| Nguồn / US cũ | US | Bao phủ | Câu hỏi hoặc lý do |
| --- | --- | --- | --- |
| [FR-001] | [US-...] | [Đủ / Một phần / Chưa] | [...] |
