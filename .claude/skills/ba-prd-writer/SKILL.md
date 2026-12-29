---
name: ba-prd-writer
description: |
  Viết tài liệu PRD chuẩn cho BA/PM/PO — mô tả sản phẩm ở mức NGHIỆP VỤ và KẾT QUẢ.
  KÍCH HOẠT khi: người dùng muốn tạo mới PRD từ ý tưởng/BRD, hoặc muốn refine/bổ sung PRD đã có.
  KẾ TIẾP: User Stories → ba-user-story-acceptance-criteria-writer. SRS → ba-srs-writer. Use Case → ba-use-case-writer.
---

# Product Requirements Document Writer

## Mục đích

Hỗ trợ BA/PM/PO soạn thảo PRD chuẩn, rõ ràng, có thể truy xuất nguồn gốc, sẵn sàng bàn giao cho Dev và QA.

**Quy tắc vàng:** Mô tả **HÀNH VI** và **KẾT QUẢ** của hệ thống bằng ngôn ngữ nghiệp vụ. Chi tiết triển khai kỹ thuật thuộc phạm vi SRS.

## Phân biệt PRD và SRS

|              | PRD                                                 | SRS                                     |
| :----------- | :-------------------------------------------------- | :-------------------------------------- |
| **Mục đích** | Mô tả sản phẩm từ góc nhìn nghiệp vụ                | Mô tả hệ thống từ góc nhìn kỹ thuật     |
| **Viết cho** | BA / PM / PO                                        | Dev / QA                                |
| **Nội dung** | Nghiệp vụ, quy trình, kết quả mong đợi              | Hành vi, contract giao diện, dữ liệu    |
| **Ví dụ**    | "Hệ thống gửi email xác nhận khi đơn hàng được tạo" | "POST /api/orders → 200 + JSON payload" |

Tham khảo chi tiết: [prd-vs-srs.md](./references/prd-vs-srs.md).

---

## Tiêu chuẩn tài liệu

Tài liệu được người đọc lướt để ra quyết định, rồi được AI hoặc đội khác đọc từng chữ để làm bước tiếp theo. Dài thì người bỏ sót; mơ hồ thì AI phải đoán. Vì vậy:

- **Ngắn:** mỗi ý một câu, mỗi thông tin một nơi, chỗ khác dẫn mã. Bỏ câu dẫn, phần trống và nội dung chép lại. Chỉ viết dài khi người dùng yêu cầu "bản chi tiết".
- **Rõ:** nêu đủ ai, điều kiện, hành động, kết quả. Thay "phù hợp", "nhanh", "hợp lệ" bằng điều kiện kiểm tra được. Với giới hạn, nói rõ đúng mốc thì sao và kiểm tra tại thời điểm nào.
- **Dễ đọc trên Markdown:** ý chính lên trước. Bảng chỉ để so sánh các mục cùng loại, tối đa 6 cột, mỗi ô một ý ngắn; câu dài hoặc nhiều bước thì viết danh sách. Không dùng `<br>`, đường kẻ ngang trong thân bài, bảng một cột giá trị, hay hai dòng in đậm liền nhau (sẽ bị dồn thành một dòng). Không giữ lời hướng dẫn của biểu mẫu.
- **Nhất quán:** một tên cho mỗi vai trò, đối tượng, trạng thái; mã ổn định để tài liệu sau dẫn lại.
- **Tách điều đã chốt và chưa chốt:** thông tin chưa có nguồn được đánh dấu tại chỗ, không viết như sự thật. Điều còn là câu hỏi mở thì mọi chỗ phụ thuộc vào nó đều dẫn mã câu hỏi; không để phần này hỏi mà phần khác đã chốt. Chỉ hỏi điều làm thay đổi hành vi hoặc phạm vi, câu quan trọng nhất đứng trước.
- **Soát như người chưa biết gì:** trước khi giao, đọc lại toàn bộ như một AI chỉ có tài liệu này. Sửa chỗ hai phần nói khác nhau, tình huống không thể xảy ra theo luồng đã viết, và chỗ phải đoán.
- **Kết quả tự kiểm tra gói trong một dòng** cùng các mục chưa đạt, gọi bằng tên thay vì số mục vì người đọc không có checklist; không in lại checklist.

## Quy trình thực hiện (Workflow)

### Bước 1: Xác định chế độ

| Chế độ           | Điều kiện          | Hành vi                                                   |
| :--------------- | :----------------- | :-------------------------------------------------------- |
| **A — Viết mới** | Chưa có PRD        | Thu thập 6 inputs → sinh PRD hoàn chỉnh 10 phần           |
| **B — Refine**   | Đã có PRD          | Đánh giá theo checklist → cải thiện phần yếu              |
| **C — Augment**  | PRD thiếu vài phần | Xác định phần thiếu → bổ sung theo đúng cấu trúc template |

**Hoàn thành khi:** Xác định rõ chế độ A, B, hoặc C và thông báo cho người dùng.

### Bước 2: Thu thập thông tin đầu vào

**6 thông tin bắt buộc:**

1. **Tên sản phẩm / tính năng** — Tên chính xác.
2. **Mục đích sản phẩm** — Vấn đề gì cần giải quyết? Ai gặp?
3. **Đối tượng sử dụng chính** — Nhóm người dùng cốt lõi (End User, Admin, Manager...).
4. **Phạm vi trong (In-scope)** — Chức năng PHẢI có trong phiên bản này.
5. **Phạm vi ngoài (Out-of-scope)** — Chức năng KHÔNG thuộc phiên bản này (ngăn scope creep).
6. **Ràng buộc nghiệp vụ** — Quy định, quy trình, chính sách ảnh hưởng.

**Xử lý khi thiếu thông tin:**

| Số thông tin có | Hành động                                                                                             |
| :-------------- | :---------------------------------------------------------------------------------------------------- |
| 0–2             | Đặt câu hỏi làm rõ (tối đa 6 câu/lượt), ưu tiên đúng 6 thông tin trên                                 |
| 3–5             | Có thể viết bản nháp nếu người dùng đồng ý — ghi nội dung ở mục 7.2, tại chỗ dùng chỉ ghi `[GIẢ ĐỊNH: GĐ-01]` |
| 6               | Viết PRD hoàn chỉnh                                                                                   |

**Hoàn thành khi:** Có đủ 6 thông tin, hoặc người dùng chấp nhận bản nháp với `[GIẢ ĐỊNH]` đã đánh dấu.

### Bước 3: Xây dựng PRD (10 phần)

Dùng [prd-template.md](./references/prd-template.md) làm cấu trúc output.
Mỗi phần có tiêu chí hoàn thành riêng — kiểm tra trước khi chuyển sang phần tiếp.

**Viết gọn là mặc định.** "Viết đầy đủ" hay "viết luôn" nghĩa là hoàn thành đủ các phần, không phải viết dài.

- **Giữ đúng phạm vi nguồn.** Chỉ tạo FR cho chức năng người dùng đã nêu, hoặc chức năng mà thiếu nó thì FR đã nêu không thể hoạt động (ghi nguồn "Suy ra từ FR-xxx"). Ý tưởng khác, kể cả hữu ích như nhắc lịch hay báo cáo, đưa vào danh sách "Đề xuất bổ sung" ở mục 1.2, mỗi ý một dòng, không viết FR hay User Story.
- **Phân vai các phần.** FR giữ luồng và quy tắc; xử lý lỗi và trường hợp biên nằm trong AC; giả định nằm ở mục 7.2. Nơi khác chỉ dẫn mã.
- **Không lấp chỗ trống bằng số tự đặt.** Con số chưa có nguồn (thời hạn, giới hạn, uptime) ghi là câu hỏi cần xác nhận; chỉ đặt giả định khi thiếu nó thì không viết tiếp được.
- **Phần chưa có nội dung** ghi một dòng "Không áp dụng" hoặc "Chưa xác định" kèm lý do, giữ số mục để dễ tra cứu.

| #   | Phần                       | Tiêu chí hoàn thành                                                                                                                |
| :-- | :------------------------- | :--------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Tổng quan sản phẩm**     | Mục đích 2–4 câu (vấn đề + giá trị); In-scope/Out-of-scope; người dùng; "Đề xuất bổ sung" nếu có                                    |
| 2   | **Yêu cầu chức năng (FR)** | Mỗi FR có: mã `FR-[số]`, mô tả 1 câu, Actor, Trigger, luồng chính tối đa 6 bước, kết quả, ≥ 1 Business Rule; luồng thay thế chỉ khi vẫn thành công |
| 3   | **Yêu cầu phi chức năng**  | Một bảng gồm Hiệu suất, Bảo mật, Khả dụng; ngưỡng có nguồn, chưa có thì ghi "Cần xác nhận"                                          |
| 4   | **UX/UI Guidelines**       | Một luồng người dùng chính (text/ASCII); nguyên tắc giao diện và thông báo lỗi chỉ khi nguồn có yêu cầu                              |
| 5   | **Tích hợp hệ thống**      | Bảng: hệ thống, chức năng, dữ liệu nghiệp vụ, ràng buộc/SLA                                                                        |
| 6   | **Release Plan**           | Bảng Phase khi có hơn một đợt; một đợt thì ghi một dòng. Thời gian do đội ước lượng                                                 |
| 7   | **Rủi ro và giả định**     | Tối đa 5 rủi ro đáng kể có mức độ + giải pháp; mỗi giả định có mã `GĐ-[số]` và hậu quả nếu sai                                     |
| 8   | **RTM**                    | Đủ cột: FR, Tên, Nguồn, Ưu tiên, User Story, Phase                                                                                 |
| 9   | **User Stories**           | → Bước 4                                                                                                                           |
| 10  | **Phụ lục**                | Thuật ngữ người đọc có thể hiểu khác nhau; tài liệu nguồn                                                                          |

**Hành vi theo chế độ:**

- **Chế độ A:** Sinh đủ 10 phần theo thứ tự.
- **Chế độ B:** Đọc PRD hiện có → chấm điểm theo checklist → viết lại phần < ✅ → đánh dấu thay đổi `[CẬP NHẬT: mô tả]`.
- **Chế độ C:** Đối chiếu với 10 phần → liệt kê phần thiếu → bổ sung và đánh dấu `[BỔ SUNG: mô tả]`.

**Hoàn thành khi:** Tất cả 10 phần đạt tiêu chí (hoặc phần thiếu được đánh dấu `[CẦN BỔ SUNG: ...]` kèm lý do).

### Bước 4: Tạo User Stories tích hợp

**Sub-skill bắt buộc:** `ba-user-story-acceptance-criteria-writer`

Tạo User Story cho **mỗi FR P0 và P1**, liên kết với FR qua RTM (Section 8):

1. **FR thuộc đợt phát hành đầu tiên:** câu story và ≥ 3 Acceptance Criteria dạng Given-When-Then: Happy Path, Edge Case/Business Rule, Error Path. Thêm AC khi còn quy tắc nguồn chưa được bao phủ, không thêm để cho đủ.
2. **FR thuộc đợt sau:** chỉ câu story; AC viết khi đợt đó bắt đầu, vì lúc đó quy tắc mới chắc chắn. Bản chi tiết thì viết AC luôn.
3. Chỉ đưa vào PRD câu story và AC; metadata, bảng INVEST và ghi chú để cho tài liệu User Story riêng. Vẫn dùng INVEST để tự kiểm tra.
4. Đánh số `US-[mã]` — trùng mã FR khi có thể.

Tham khảo: [user-story-template-example.md](../ba-user-story-acceptance-criteria-writer/templates/user-story-template-example.md) | [invest-criteria.md](../ba-user-story-acceptance-criteria-writer/references/invest-criteria.md)

**Hoàn thành khi:** Mọi FR P0/P1 trong RTM có User Story tương ứng, mỗi US của đợt đầu có ≥ 3 AC Gherkin.

### Bước 5: Kiểm tra chất lượng & Trình bày

Soát chéo trước khi chấm điểm, vì đây là những lỗi khiến người làm tiếp phải đoán:

- Mỗi AC có xảy ra được theo luồng của FR không? (Luồng chỉ hiện ngày còn trống thì không thể có AC "chọn ngày đã kín".)
- Mỗi Business Rule có AC kiểm chứng, và quy tắc quyền có cả trường hợp bị từ chối?
- Quy tắc có đúng với mọi lý do kích hoạt FR không? (Huỷ vì bác sĩ vắng thì không mở lại khung giờ.)
- Dữ liệu tạo ra (mã, lý do, trạng thái) có được dùng, và tên có giống nhau ở mọi phần?
- Ngày đầu vận hành có đủ dữ liệu không (số dư, bản ghi đang dở từ cách làm cũ)? Hạn mức theo kỳ thì trường hợp vắt qua hai kỳ tính ra sao?
- Mỗi trạng thái có đường kết thúc? Có trường hợp nào không ai xử lý được, hoặc chỉ số cần theo dõi mà không có dữ liệu để đo?
- Ưu tiên khớp mức rủi ro: chức năng dùng để xử lý rủi ro Cao không xếp dưới P0 mà không giải thích.

Chấm điểm theo [quality-checklist-prd.md](./checklists/quality-checklist-prd.md) — 20 tiêu chí, ngưỡng bàn giao **≥ 18/20** và tất cả mục CRITICAL phải đạt.

Review nhanh: [quick-checklist-prd-1page.md](./checklists/quick-checklist-prd-1page.md).

**Trình bày kết quả theo thứ tự:**

1. **PRD hoàn chỉnh** — theo cấu trúc 10 phần.
2. **Tự kiểm tra** — một dòng: điểm tổng /20 và các mục chưa đạt kèm lý do.
3. **Cần xác nhận** — tối đa 5 câu hỏi có ảnh hưởng lớn nhất, dẫn mã GĐ; không chép lại toàn bộ giả định.

**Hoàn thành khi:** Điểm ≥ 18/20 VÀ tất cả CRITICAL đạt. Nếu < 18, quay lại Bước 3 sửa phần yếu.

---

## Anti-Patterns

| Thay vì                                       | Hãy                                                                 |
| :-------------------------------------------- | :------------------------------------------------------------------ |
| Mô tả kỹ thuật: "Gọi API MoMo qua HTTPS POST" | Mô tả nghiệp vụ: "Tạo yêu cầu thanh toán với mã giao dịch duy nhất" |
| FR quá lớn: "Quản lý toàn bộ đơn hàng"        | Tách nhỏ: "Tạo mới đơn hàng", "Xem chi tiết đơn hàng"               |
| Tự suy diễn khi thiếu thông tin               | Đặt câu hỏi hoặc ghi `[GIẢ ĐỊNH: ...]`                              |
| User Story đứng riêng, không gắn FR           | US liên kết FR trong RTM                                            |
| Out-of-scope để trống                         | Liệt kê rõ ràng ≥ 1 mục                                             |
| Thêm chức năng nguồn không nêu                | Ghi một dòng ở "Đề xuất bổ sung"                                    |
| Chép lỗi và giả định ở nhiều phần             | Ghi một nơi, nơi khác dẫn mã                                        |
| Bỏ qua ma trận truy xuất                      | RTM liên kết FR → User Story → Phase                                |

---

## Tài liệu tham khảo

**Templates & Reference:**

- [prd-template.md](./references/prd-template.md) — Biểu mẫu PRD đầy đủ 10 phần (dùng làm baseline).
- [prd-vs-srs.md](./references/prd-vs-srs.md) — Phân biệt chi tiết PRD và SRS với ví dụ song song.

**Checklists:**

- [quality-checklist-prd.md](./checklists/quality-checklist-prd.md) — 20 tiêu chí chất lượng trước bàn giao.
- [quick-checklist-prd-1page.md](./checklists/quick-checklist-prd-1page.md) — Checklist 1 trang, review nhanh.

**Skills liên quan:**

- **SUB-SKILL BẮT BUỘC:** `ba-user-story-acceptance-criteria-writer` — sinh User Stories + AC tích hợp trong PRD.
- **RELATED:** `ba-use-case-writer` — Use Case chuẩn tắc (Karl Wiegers) khi cần mô tả luồng tương tác chi tiết.
  - Tham chiếu: [examples.md](../ba-use-case-writer/references/examples.md)
