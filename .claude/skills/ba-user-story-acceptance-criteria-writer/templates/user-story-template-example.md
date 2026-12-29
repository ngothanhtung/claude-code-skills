# Ví dụ đã điền: User Story và Acceptance Criteria (ProjectOS)

> **Bài tập giả lập**, không phải yêu cầu thật. Không lấy ưu tiên, số liệu hay trạng thái ở đây làm dữ liệu dự án; khi viết thật dùng [biểu mẫu trống](./user-story-template-blank.md).
>
> **Nguồn giả lập BT-01:** Quản lý có quyền tạo dự án với tên và khoảng thời gian dự kiến để nhóm có không gian làm việc chung. Ngày kết thúc được trùng ngày bắt đầu nhưng không được sớm hơn. Người không có quyền tạo bị từ chối. Mời thành viên và phân công công việc nằm ngoài story này.

---

### US-PROJ-001: Tạo dự án với khoảng thời gian dự kiến

**As a** quản lý dự án có quyền tạo dự án trên ProjectOS, **I want to** tạo dự án với tên và khoảng thời gian dự kiến, **so that** nhóm có không gian làm việc chung và biết thời gian dự kiến của dự án.

**Nguồn:** BT-01 | **Ưu tiên:** Cần xác nhận | **Trạng thái:** Draft

#### AC-01: Tạo dự án thành công — Happy path

- **Given** quản lý có quyền tạo dự án và chuẩn bị tên "Chương trình mùa hè", ngày bắt đầu 01/07/2026, ngày kết thúc 30/09/2026.
- **When** quản lý gửi yêu cầu tạo dự án với thông tin đó.
- **Then** dự án được tạo với đúng tên và khoảng thời gian đã cung cấp.
- **And** quản lý nhận được xác nhận tạo thành công và có thể xem thông tin dự án.

#### AC-02: Hai ngày trùng nhau — Edge case

- **Given** quản lý có quyền tạo dự án và chuẩn bị dự án "Ngày hội nhóm" bắt đầu và kết thúc cùng ngày 01/07/2026.
- **When** quản lý gửi yêu cầu tạo dự án với thông tin đó.
- **Then** dự án được tạo với ngày bắt đầu và ngày kết thúc đều là 01/07/2026.

#### AC-03: Ngày kết thúc không hợp lệ — Validation/Error

- **Given** quản lý có quyền tạo dự án và chuẩn bị dự án "Chương trình mùa hè" bắt đầu 30/09/2026, kết thúc 01/07/2026.
- **When** quản lý gửi yêu cầu tạo dự án với thông tin đó.
- **Then** yêu cầu bị từ chối với lý do ngày kết thúc sớm hơn ngày bắt đầu.
- **And** dự án mới không được tạo.

#### AC-04: Không có quyền tạo dự án — Error/Negative

- **Given** thành viên không có quyền tạo dự án, dù tên và khoảng thời gian dự kiến đều hợp lệ.
- **When** thành viên gửi yêu cầu tạo dự án.
- **Then** yêu cầu bị từ chối với lý do thiếu quyền tạo dự án.
- **And** dự án mới không được tạo.

**INVEST:** N, V, T đạt. Cần xác nhận: I (tài khoản và quyền tạo đã có sẵn chưa), E và S (đội chưa đánh giá).

**Câu hỏi mở:**

- Mức ưu tiên của story là gì? | Người trả lời: người phụ trách sản phẩm
- Phạm vi đã đủ để ước lượng và vừa một đợt làm việc chưa? | Người trả lời: đội thực hiện

---

**Vì sao là Draft:** các AC đã bao phủ quy tắc BT-01, nhưng ưu tiên, ước lượng và ba tiêu chí INVEST còn chờ người có trách nhiệm. Tài liệu đạt checklist cũng không có nghĩa là tính năng đã chạy đúng.
