---
name: ba-test-case-writer
description: |
  Sinh bộ Test Case chức năng để tester chạy tay và để AI viết kịch bản kiểm thử tự động, từ PRD, User Story, Acceptance Criteria, Use Case hoặc SRS. Dùng skill này khi người dùng yêu cầu viết, tạo, review, tối ưu, bổ sung hoặc chuyển đổi yêu cầu thành test cases, test scenarios, regression suite, smoke test, UAT checklist, hoặc test coverage matrix.
  KÍCH HOẠT khi: người dùng yêu cầu "viết test case", "tạo test cases", "test scenario", "UAT", "regression test", "smoke test", "kiểm thử chức năng", "coverage theo AC/FR/Use Case", hoặc dán User Story / Acceptance Criteria / Use Case / PRD / SRS để yêu cầu sinh test cases.
  KHÔNG DÙNG ĐỂ: viết User Story hoặc Acceptance Criteria (dùng ba-user-story-acceptance-criteria-writer), viết Use Case (dùng ba-use-case-writer), viết PRD (dùng ba-prd-writer), viết SRS (dùng ba-srs-writer), hoặc viết unit test / automation code kỹ thuật chi tiết.
---

# Test Case Writer

## Mục đích

Hỗ trợ QA / Tester / BA / PO chuyển yêu cầu nguồn thành bộ test case có thể thực thi, có traceability về FR / User Story / Acceptance Criteria / Use Case / SRS, và đủ bao phủ happy path, edge case, business rule validation, error path, permission, data, integration và regression.

Một bộ test case phục vụ hai người dùng: **tester chạy tay** theo từng bước, và **AI viết kịch bản tự động** chỉ từ tài liệu này. Nội dung tập trung vào kiểm chứng hành vi và kết quả mong đợi. Không viết code automation, không chọn test framework, không tự mở rộng scope ngoài yêu cầu nguồn.

## Phân biệt Test Case và tài liệu liên quan

|                  | Test Case                        | Acceptance Criteria        | Use Case                | SRS                     |
| :--------------- | :------------------------------- | :------------------------- | :---------------------- | :---------------------- |
| **Mục đích**     | Kiểm thử yêu cầu có đạt không    | Điều kiện nghiệm thu story | Tương tác actor-system  | Đặc tả kỹ thuật         |
| **Viết cho**     | QA / Tester / BA / PO            | BA / PO / Dev / QA         | BA / Dev / QA           | Dev / QA / Architect    |
| **Mức chi tiết** | Step, test data, expected result | Given-When-Then            | Main/alt/exception flow | Interface/data/contract |
| **Trace về**     | FR / US / AC / UC / SRS          | User Story                 | Goal/actor              | FR nguồn                |

**Quy tắc vàng:** Mỗi test case phải kiểm chứng một hành vi cụ thể, có dữ liệu kiểm thử, bước thực hiện, kết quả mong đợi, priority và traceability. Nếu nguồn không đủ rõ, đánh dấu `[CHƯA XÁC ĐỊNH: ...]` thay vì tự suy diễn.

## Tiêu chuẩn tài liệu

Tài liệu được người đọc lướt để ra quyết định, rồi được AI hoặc đội khác đọc từng chữ để làm bước tiếp theo. Dài thì người bỏ sót; mơ hồ thì AI phải đoán. Vì vậy:

- **Ngắn:** mỗi ý một câu, mỗi thông tin một nơi, chỗ khác dẫn mã. Bỏ câu dẫn, phần trống và nội dung chép lại. Chỉ viết dài khi người dùng yêu cầu "bản chi tiết".
- **Rõ:** nêu đủ ai, điều kiện, hành động, kết quả. Thay "phù hợp", "nhanh", "hợp lệ" bằng điều kiện kiểm tra được. Với giới hạn, nói rõ đúng mốc thì sao và kiểm tra tại thời điểm nào.
- **Dễ đọc trên Markdown:** ý chính lên trước; viết bằng tiêu đề và danh sách, **không dùng bảng**, kể cả cho dữ liệu test và độ bao phủ. Không dùng `<br>`, đường kẻ ngang trong thân bài, hay hai dòng in đậm liền nhau (sẽ bị dồn thành một dòng). Không giữ lời hướng dẫn của biểu mẫu.
- **Nhất quán:** một tên cho mỗi vai trò, đối tượng, trạng thái; mã ổn định để tài liệu sau dẫn lại.
- **Tách điều đã chốt và chưa chốt:** thông tin chưa có nguồn được đánh dấu tại chỗ, không viết như sự thật. Điều còn là câu hỏi mở thì mọi chỗ phụ thuộc vào nó đều dẫn mã câu hỏi; không để phần này hỏi mà phần khác đã chốt. Chỉ hỏi điều làm thay đổi hành vi hoặc phạm vi, câu quan trọng nhất đứng trước.
- **Soát như người chưa biết gì:** trước khi giao, đọc lại toàn bộ như một AI chỉ có tài liệu này. Sửa chỗ hai phần nói khác nhau, tình huống không thể xảy ra theo luồng đã viết, và chỗ phải đoán.
- **Kết quả tự kiểm tra gói trong một dòng** cùng các mục chưa đạt, gọi bằng tên thay vì số mục vì người đọc không có checklist; không in lại checklist.

## Quy trình thực hiện (Workflow)

### Bước 1: Xác định chế độ

- **Chế độ A (Viết mới):** Từ PRD / User Story / AC / Use Case / SRS → sinh bộ test case đầy đủ.
- **Chế độ B (Refine):** Đã có test case → review, tìm thiếu coverage, chuẩn hóa format.
- **Chế độ C (Augment):** Đã có một phần test case → bổ sung missing paths, test data, permission, negative case, regression.
- **Chế độ D (Độ bao phủ):** Người dùng chỉ cần danh sách truy vết giữa FR / US / AC / UC / SRS và test cases.

### Bước 2: Thu thập thông tin đầu vào

**Thu thập tối thiểu 5 thông tin trước khi viết test cases:**

1. **Tài liệu nguồn:** PRD, User Story + AC, Use Case, SRS, hoặc mô tả tính năng.
2. **Phạm vi kiểm thử:** Feature/module nào trong scope? Có out-of-scope không?
3. **Loại kiểm thử:** Functional, UAT, smoke, regression, integration, permission, data validation.
4. **Vai trò / actor:** Ai thực hiện hành động? Có role/phân quyền nào cần kiểm tra?
5. **Test data / môi trường:** Dữ liệu đầu vào, trạng thái hệ thống, tài khoản, cấu hình, dependency.

**Khi thiếu thông tin:**

- Có 0-1 thông tin: **ĐẶT CÂU HỎI LÀM RÕ** trước, ưu tiên hỏi tài liệu nguồn và phạm vi kiểm thử.
- Có 2-4 thông tin: Có thể viết bản nháp nếu người dùng muốn tiếp tục, nhưng đánh dấu `[CHƯA XÁC ĐỊNH: ...]` ở test data, precondition hoặc expected result còn thiếu.
- Có đủ 5 thông tin: Có thể viết test suite hoàn chỉnh.
- Không hỏi quá 5 câu/lượt. Nếu nguồn có Acceptance Criteria dạng Gherkin, dùng AC làm baseline coverage trước khi bổ sung edge/error/regression.

### Bước 3: Phân tích nguồn và lập chiến lược coverage

1. Trích xuất danh sách FR / US / AC / UC / SRS item từ tài liệu nguồn.
2. Với mỗi item, xác định coverage tối thiểu:
   - Happy Path
   - Edge Case / Business Rule Validation
   - Error Path
   - Permission / Role-based behavior nếu có role
   - Data Validation nếu có input
   - Gửi lại nếu thao tác tạo hoặc đổi dữ liệu: bấm hai lần liên tiếp và gửi lại sau khi mất kết nối. Đếm số bản ghi và số thông báo; nguồn chưa nêu kết quả thì ghi vào Câu hỏi và khoảng trống
   - Integration / State Transition nếu có hệ thống phụ thuộc
   - Regression impact nếu thay đổi ảnh hưởng luồng cũ
3. Gán priority:
   - **P0:** Critical path, money/data/security/compliance/blocker.
   - **P1:** Core feature path, common user flow.
   - **P2:** Edge/rare path, cosmetic/content fallback.
4. Gán test type: Functional / UAT / Smoke / Regression / Integration / Permission / Negative.

### Bước 4: Sinh Test Case Suite theo mẫu chuẩn

Dùng [test-case-template.md](./templates/test-case-template.md) làm cấu trúc.

Mỗi test case là một khối ngắn, viết để cả tester và AI làm theo được mà không phải đoán:

- **Chạy độc lập:** tự tạo dữ liệu của mình, không cần chạy test case khác trước. Kịch bản tự động có thể chạy song song hoặc chạy lại riêng lẻ.
- **Bước không rẽ nhánh:** mỗi bước một hành động, nêu ai, thao tác gì, trên nút hoặc ô nào, với giá trị nào. Không viết "nếu có"; điều chưa biết thì dẫn câu hỏi.
- **Dữ liệu không đụng nhau:** mỗi test case tạo riêng cả bản ghi gốc (tài khoản, bác sĩ, sách), đặt tên theo mã test case. Tách bằng bản ghi gốc chắc hơn tách bằng giờ: hai test dùng chung một bác sĩ rồi chọn giờ lệch nhau vẫn có thể trùng khung. Không lấy "cái trống đầu tiên". Dữ liệu phải tự khớp (đã gia hạn 1 lần thì hạn trả đã dịch theo). Dọn hết những gì đã tạo; test phải chỉnh giờ hệ thống thì chạy riêng và khôi phục giờ.
- **Không đạt giả:** test bị từ chối phải thực hiện tới bước gửi yêu cầu, và có bằng chứng yêu cầu đã tới hệ thống. Khi kết quả là "không thấy", kiểm tra trước rằng màn hình đó vẫn hiện được thứ cần thấy.
- **Quy tắc chặn quan trọng** (tiền, thời hạn, quyền): thêm một test gửi thẳng tới máy chủ, vì nút bị ẩn chưa chứng minh máy chủ có chặn. Chưa biết API thì ghi vào "Để tự động hóa còn cần".
- **Kết quả so sánh được:** gắn với số bước, nêu đối tượng, giá trị mong đợi và nơi quan sát. Viết đủ tại chỗ, không ghi "giống TC-001".
- **Thời gian là công thức**, ví dụ `bây giờ + 48 giờ`, để hôm nào chạy cũng đúng. Kiểm tra đúng mốc thì cần giữ cố định được giờ hệ thống, vì đồng hồ vẫn chạy trong lúc thao tác; không giữ được thì ghi là điều còn thiếu và test sát hai bên mốc.
- **Nhãn cách chạy:** `Tự động + Thủ công` là mặc định; `Thủ công` kèm lý do khi cần con người đánh giá (bố cục, cảm nhận); `Tự động` khi tay người không làm được (hai yêu cầu cùng lúc).
- **Không bịa chi tiết kỹ thuật:** địa chỉ, API, mã định danh phần tử chưa có trong nguồn thì ghi vào "Để tự động hóa còn cần". Tên nút lấy từ nguồn; tên tạm thì đánh dấu. Không ghi mật khẩu.

Dữ liệu dùng từ hai test case trở lên đặt ở mục Test Data và dẫn mã `TD-xx`; dữ liệu dùng một lần ghi ngay trong test case. Mỗi kết quả mong đợi nêu cả điều phải đổi và điều phải giữ nguyên khi hệ thống từ chối. Mỗi điều nêu trong kết quả mong đợi phải có bước để quan sát nó.

Dữ liệu phải chuẩn bị được thật: mốc thời gian tính từ lúc tạo dữ liệu, chừa khoảng dư cho thao tác tay, và nêu cách tạo (qua giao diện hay nạp thẳng). Nếu chưa biết hệ thống có cho tạo dữ liệu đó không, ví dụ giờ hẹn lẻ từng phút, thì đánh dấu.

Chỉ viết test case khác nhau về hành vi được kiểm chứng; các giá trị cùng một nhóm thì gộp bằng dữ liệu.

### Bước 5: Tự đánh giá theo checklist

Trước hết, đọc lại **từng test case** và sửa ngay nếu gặp:

- Chữ "giống TC-", "như TC-", "nếu có" trong bước hoặc kết quả.
- Hai test case dùng chung một bản ghi gốc mà cả hai đều làm thay đổi.
- Test bị từ chối nhưng thiếu một trong ba: yêu cầu đã gửi đi, trạng thái giữ nguyên, tài nguyên liên quan giữ nguyên.
- Test case ghi nguồn là một AC mà AC đó không nói tới; khi đó ghi nguồn là "Suy ra" hoặc dẫn câu hỏi.

Test case chỉ được tính là **chạy được ngay** khi không còn chờ câu hỏi nào và không thiếu môi trường, tài khoản hay cách tạo dữ liệu. Thiếu môi trường thì chặn mọi test case, và phải ghi như vậy.

Sau đó tự kiểm tra theo [quality-checklist-test-case.md](./checklists/quality-checklist-test-case.md). Các mục critical bắt buộc đạt:

- [ ] Mỗi test case có traceability về FR / US / AC / UC / SRS nguồn.
- [ ] Mỗi AC hoặc source scenario P0/P1 có ít nhất 1 test case.
- [ ] Có đủ happy path, edge/business validation và error path cho mỗi story/flow chính.
- [ ] Mỗi test case có preconditions, test data, steps và expected results rõ ràng.
- [ ] Không tự thêm scope hoặc requirement không có trong nguồn.
- [ ] Các thông tin chưa rõ được đánh dấu `[CHƯA XÁC ĐỊNH: ...]`.

### Bước 6: Trình bày kết quả

1. **Test Case Suite** — theo cấu trúc ở Bước 4.
2. **Độ bao phủ** — danh sách từ yêu cầu nguồn đến test case.
3. **Câu hỏi và khoảng trống** — requirement chưa rõ, dữ liệu, môi trường và điều còn thiếu để tự động hóa.
4. **Tự kiểm tra** — một dòng: số test case chạy được ngay, số đang chờ câu hỏi (dẫn mã), điểm tổng và các mục chưa đạt. Yêu cầu còn test case đang chờ thì độ bao phủ ghi "Một phần", không ghi "Đủ".

## Anti-Patterns

| Sai                                              | Đúng                                                                  |
| :----------------------------------------------- | :-------------------------------------------------------------------- |
| Viết test case không có traceability             | Mỗi test case gắn FR / US / AC / UC / SRS nguồn                       |
| Expected result mơ hồ: "hệ thống hoạt động đúng" | Expected result đo được: "trạng thái đơn hàng đổi sang Đã thanh toán" |
| Chỉ viết happy path                              | Bổ sung edge case, business validation, error path                    |
| Gộp nhiều mục tiêu vào một test case             | Mỗi test case kiểm chứng một hành vi chính                            |
| Tự tạo requirement mới khi nguồn thiếu           | Đánh dấu `[CHƯA XÁC ĐỊNH]` hoặc hỏi làm rõ                            |
| Viết unit test / automation code                 | Viết test case đủ rõ để AI chuyển thành kịch bản tự động; code nằm ở bước riêng |
| Test case phụ thuộc nhau, kết quả "giống TC khác" | Mỗi test case tự chuẩn bị dữ liệu và nêu đủ kết quả |

## Tài liệu tham khảo

- [test-case-template.md](./templates/test-case-template.md) — Template test case suite đầy đủ.
- [quality-checklist-test-case.md](./checklists/quality-checklist-test-case.md) — Checklist 20 điểm trước khi bàn giao.
- **RELATED SKILL:** `ba-user-story-acceptance-criteria-writer` — Dùng để tạo User Story / AC trước khi viết test cases.
  - Tham chiếu: [examples.md](../ba-user-story-acceptance-criteria-writer/references/examples.md) — 4 User Story mẫu (ProjectOS domain) — mỗi US có AC Given-When-Then có thể dùng làm test case trực tiếp.
- **RELATED SKILL:** `ba-use-case-writer` — Dùng khi cần làm rõ luồng actor-system trước khi viết test cases.
  - Tham chiếu: [examples.md](../ba-use-case-writer/references/examples.md) — 2 Use Case mẫu với alternate flows — map sang test case exception/sad path.
- **RELATED SKILL:** `ba-prd-writer` — Dùng khi thiếu PRD / FR nguồn.
  - Tham chiếu: [prd-template.md](../ba-prd-writer/references/prd-template.md) — FR trong PRD là input cho test case.
- **RELATED SKILL:** `ba-srs-writer` — Dùng khi cần contract kỹ thuật trước khi viết integration test cases.
  - Tham chiếu: [srs-template.md](../ba-srs-writer/references/srs-template.md) — Error codes + API contract là input cho integration test case.
