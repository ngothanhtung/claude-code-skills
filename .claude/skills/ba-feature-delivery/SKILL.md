---
name: ba-feature-delivery
description: |
  Dùng TRƯỚC KHI lập trình hoặc kiểm tra code dựa trên tài liệu yêu cầu (PRD, User Story, AC, Use Case, SRS, Test Case, thư mục docs/). Giúp không code phần còn câu hỏi chưa chốt, viết test theo mã yêu cầu, và kết luận từng yêu cầu Đạt / Lệch / Chưa làm / Chưa kiểm chứng kèm bằng chứng.
  KÍCH HOẠT khi: "code tính năng theo tài liệu", "code theo docs/...", "triển khai theo PRD / SRS / User Story", "làm từ tài liệu đến code", "đối chiếu code với tài liệu", "code đã đúng tài liệu / đúng yêu cầu chưa", "yêu cầu đổi rồi, cập nhật tài liệu và code", hoặc hỏi quy trình vừa viết tài liệu vừa để AI lập trình. Dùng cả khi yêu cầu có vẻ nhỏ.
  KHÔNG DÙNG ĐỂ: chỉ viết một loại tài liệu (dùng skill ba- tương ứng), sửa lỗi không liên quan tài liệu yêu cầu, hoặc review code thuần kỹ thuật.
---

# Feature Delivery: từ tài liệu đến code

## Nguyên tắc

Tài liệu là đầu vào của AI, test là thước đo, người chốt các quyết định nghiệp vụ. AI lập trình nhanh nhưng sẽ âm thầm đoán khi tài liệu thiếu, nên quy trình này tập trung vào một việc: **không để điều phải đoán lọt vào code**.

- **Làm theo lát:** mỗi lát là một phần người dùng dùng được, có code và test. Không viết xong cả bộ tài liệu rồi mới code.
- **Tài liệu đi trước:** yêu cầu đổi thì sửa tài liệu, rồi test, rồi code.
- **Mọi điều báo cáo đều có bằng chứng:** chỉ nói "đạt" khi đã chạy test trong phiên này.

Skill này chỉ điều phối. Nội dung tài liệu do các skill `ba-` khác viết; không chép lại quy tắc của chúng.

Trả lời và báo cáo bằng ngôn ngữ người dùng đang dùng; không rõ thì theo ngôn ngữ của tài liệu yêu cầu.

## Chọn nhánh

- **Làm tính năng:** đi từ Bước 1 đến Bước 5.
- **Chỉ đối chiếu code với tài liệu:** Bước 1, rồi Bước 5. Chỉ báo cáo, không sửa.
- **Yêu cầu thay đổi:** xem mục "Khi yêu cầu thay đổi".
- **Chỉ hỏi về quy trình:** trả lời ngắn dựa trên tài liệu này, không tạo tệp.

## Bước 1: Đọc hiện trạng

Đọc tài liệu yêu cầu, hướng dẫn của dự án (`CLAUDE.md`, `AGENTS.md`, README) và phần code liên quan. Xác định cách chạy test, quy ước thư mục và mẫu code sẵn có, rồi chạy bộ test hiện tại một lần để biết trạng thái trước khi sửa.

Tài liệu lưu theo quy ước của repo; chưa có thì dùng `docs/features/<tên-tính-năng>/`.

**Xong khi:** biết yêu cầu nằm ở đâu, code sẽ sửa ở đâu, test chạy bằng lệnh nào và đang đạt hay trượt.

## Bước 2: Đủ tài liệu chưa

Chọn mức thấp nhất vẫn đủ rõ. Viết thừa làm chậm và tạo thêm chỗ mâu thuẫn.

- **Rủi ro thấp** (hiển thị, sửa nội dung, form đơn giản): User Story + AC.
- **Nhiều nhánh hoặc nhiều vai trò:** thêm Use Case.
- **Tiền, đặt chỗ, tồn kho, phân quyền, dữ liệu cá nhân, tích hợp:** thêm SRS cho đúng phần đó.
- **Thêm hoặc đổi bảng dữ liệu:** rà bằng `ba-rdbms-integrity-reviewer`.

Tài liệu còn thiếu thì dùng skill tương ứng: `ba-prd-writer`, `ba-user-story-acceptance-criteria-writer`, `ba-use-case-writer`, `ba-srs-writer`, `ba-test-case-writer`.

**Cổng câu hỏi:** gom câu hỏi mở và giả định chưa xác nhận từ mọi tài liệu, chia hai loại.

- **Chặn:** câu trả lời làm đổi hành vi, dữ liệu lưu, tiền, quyền, hoặc khó sửa sau khi đã có dữ liệu thật. Hỏi người dùng, tối đa 4 câu mỗi lượt, kèm phương án đề xuất. Không code phần phụ thuộc vào câu này.
- **Không chặn:** dễ đổi về sau, như câu chữ thông báo hay giá trị cấu hình. Chọn giá trị tạm, đặt ở một chỗ dễ sửa và ghi vào nhật ký.

Câu hỏi chỉ chặn một phần thì vẫn làm phần còn lại, nhưng không để người dùng đi vào trường hợp đang chờ với kết quả dở dang. Ví dụ chưa chốt cách hoàn tiền thì tạm từ chối huỷ lịch đã thanh toán, có thông báo rõ và test, thay vì cho huỷ mà không hoàn tiền; nêu việc tạm chặn này trong báo cáo. Không hạ một câu hỏi xuống "không chặn" để được đi tiếp.

**Xong khi:** mỗi yêu cầu trong lát sắp làm không còn câu hỏi chặn, hoặc đã được đưa ra khỏi lát.

## Bước 3: Kế hoạch

**Tính năng vừa một lát** (vài AC, sửa một hai tệp): không tạo tệp kế hoạch; đi thẳng Bước 4 và đưa kết quả vào báo cáo cuối.

**Từ hai lát trở lên:** tạo tệp `delivery.md` theo [biểu mẫu](./templates/delivery-template.md), cạnh tài liệu của tính năng. Tệp này để phiên làm việc sau hoặc người khác tiếp tục được.

Chia lát theo hành vi người dùng, không theo tầng kỹ thuật ("làm hết database trước"). Lát đầu là luồng chính mỏng nhất chạy được từ đầu đến cuối; quy tắc và lỗi thêm ở các lát sau. Mỗi lát ghi mã yêu cầu, test sẽ có và phần code dự kiến đụng tới.

Trình bày kế hoạch ngắn và chờ người dùng đồng ý, trừ khi họ đã yêu cầu làm luôn.

## Bước 4: Làm từng lát

1. **Viết test trước** từ AC hoặc Test Case, tên hoặc chú thích có mã yêu cầu (`AC-02`, `SRS-04`). Chạy để thấy test trượt đúng lý do.
2. **Code vừa đủ** để test đạt, theo mẫu code sẵn có của dự án. Hành vi tài liệu không nêu nhưng buộc phải có (như mã không tồn tại) thì chọn cách an toàn nhất và nêu trong báo cáo.
3. **Chạy toàn bộ test liên quan**, gồm cả test cũ.
4. **Cập nhật `delivery.md`** nếu có: trạng thái, kết quả chạy, điều phát hiện.

Khi đang code mà gặp điều tài liệu không nói hoặc nói mâu thuẫn, xét theo cổng câu hỏi ở Bước 2. Câu chặn thì dừng phần đó và hỏi; không chọn thay rồi chỉ nhắc ở cuối.

Test trượt thì tìm nguyên nhân. Không sửa kết quả mong đợi cho khớp code, trừ khi tài liệu đã đổi. Chỉ commit, push hoặc triển khai khi người dùng yêu cầu.

## Bước 5: Đối chiếu

Đọc lại tài liệu và code như người chưa tham gia, theo hai chiều:

- **Từ tài liệu sang code:** mỗi AC, quy tắc và kết quả lỗi được làm ở đâu, test nào chứng minh?
- **Từ code sang tài liệu:** hành vi nào của tính năng có trong code mà không tài liệu nào nêu?

Mỗi yêu cầu nhận một kết quả:

- **Đạt:** có code và có test đã chạy đạt trong phiên này.
- **Lệch:** code làm khác tài liệu. Nêu cả hai bên, kèm tệp và dòng.
- **Chưa làm:** không tìm thấy trong code.
- **Chưa kiểm chứng:** có code nhưng không có test, hoặc không chạy được test.

Code lệch tài liệu chưa chắc code sai. Nêu bên nào có vẻ đúng và để người dùng quyết định.

**Báo cáo ngắn:** kết luận một câu; danh sách Lệch, Chưa làm, Chưa kiểm chứng; hành vi thừa; lệnh test đã chạy và kết quả; câu hỏi còn chờ. Yêu cầu đã đạt chỉ cần gộp mã vào một dòng.

## Khi yêu cầu thay đổi

1. Ghi thay đổi và người quyết định vào tài liệu nguồn; giữ nguyên mã cũ, mã bỏ thì đánh dấu ngừng dùng.
2. Tìm mọi chỗ dẫn mã đó: tài liệu khác, test, code.
3. Nêu tác động trước khi sửa, nhất là với dữ liệu đã lưu.
4. Sửa tài liệu, rồi test, rồi code; sau đó làm Bước 5 cho phần bị ảnh hưởng.

## Lỗi thường gặp

- Tự chọn đáp án cho câu hỏi chặn "để tiếp tục", rồi nhắc ở cuối báo cáo.
- Báo "hoàn thành" khi test chưa chạy hoặc chỉ chạy test mới.
- Test chép lại logic của code, nên luôn đạt dù sai yêu cầu.
- Dẫn mã yêu cầu ở khắp code. Chỉ cần ở test và chỗ có quy tắc khó hiểu.
