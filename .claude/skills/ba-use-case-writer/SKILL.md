---
name: ba-use-case-writer
description: |
  Sinh đặc tả Use Case theo template 13 trường chuẩn Karl Wiegers / IIBA. Kích hoạt khi: "write a use case", "viết use case", "Use Case specification", "split into Use Cases", "review Use Case", dán BRD/PRD yêu cầu chuyển thành Use Case. Tuân thủ Cockburn's guidelines (coffee-break test, goal levels) + checklist 20 điểm. Kết quả: Markdown 13 trường bằng tiếng Việt (hoặc ngôn ngữ người dùng yêu cầu). KHÔNG dùng cho Agile User Story, PRD/SRS, hay UML diagram.
---

# Use Case Writer

Giúp IT Business Analyst phân tích và viết Use Case theo template 13 trường chuẩn
**Karl Wiegers / IIBA**, tham chiếu Alistair Cockburn's "Writing Effective Use Cases".

---

## Khi nào dùng

- Viết Use Case mới từ feature description, BRD, PRD
- Review / refine Use Case có sẵn
- Tách feature lớn thành danh sách Use Case
- Viết một phần cụ thể: Normal Course, Alternative Course, Exceptions

## Nguyên tắc output

1. **Định dạng**: Markdown theo `templates/use-case-template.md`: bảng 2 cột cho phần thông tin chung, các mục riêng cho quy trình.
2. **Chế độ**: Tuần tự — viết **từng nhóm 1**, **dừng và hỏi người dùng xác nhận** trước khi tiếp. Không dump full Use Case cùng lúc trừ khi người dùng yêu cầu.
3. **Ngôn ngữ**: Mặc định viết tiếng Việt, chỉ giữ thuật ngữ chuyên ngành tiếng Anh. Nếu người dùng yêu cầu ngôn ngữ khác thì theo người dùng. Một số tài liệu tham khảo có ví dụ tiếng Anh; chỉ lấy quy tắc, không lấy ngôn ngữ của ví dụ.
4. Tránh viết tắt.
5. Thông tin chưa có nguồn thì ghi vào "Ghi chú và vấn đề mở" dạng `[CĐ-N]`, không tự đặt số liệu hay quy tắc.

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

## Quy trình 4 bước

```text
Bước 1: CLASSIFY → xác định chế độ (A/B/C/D)
Bước 2: SCOPE    → áp dụng 4 rule + coffee-break test
Bước 3: WRITE    → điền 13 trường, theo nhóm
Bước 4: VALIDATE → chạy checklist 20 điểm
```

---

## Bước 1 — Classify và xác định chế độ

| Chế độ | Dấu hiệu nhận biết | Hành động |
|---------|---------------------|-----------|
| **A: Viết mới** | Dán feature/BRD/PRD, "write Use Case for X" | → Bước 2 → Bước 3 |
| **B: Tách feature** | "split into Use Case list", "how many Use Cases", PRD lớn | → Bước 2 kỹ hơn → output **danh sách Use Case** → hỏi viết Use Case nào trước |
| **C: Review Use Case** | Dán Use Case có sẵn, "review this", "what's missing" | → Bước 4 (validate checklist) |
| **D: Viết 1 phần** | "write Normal Course", "add Exceptions" | → Đọc context → nhảy đến phần liên quan trong Bước 3 |

**Nguyên tắc quan trọng**: Đầu vào mơ hồ (1 dòng) → **HỎI trước**. Tối đa 3 câu hỏi:

1. Primary actor là ai? (role cụ thể)
2. Actor muốn đạt được gì?
3. Use Case thuộc system/module nào?

---

## Bước 2 — Xác định phạm vi Use Case

**Đây là bước quan trọng nhất, dễ sai nhất.**

### 4 nguyên tắc xác định phạm vi

### Rule 1 — Coffee-break test (Cockburn)

Sau khi hoàn thành Use Case, actor có thể nghỉ giải lao mà không cảm thấy việc còn dở? NO → Use Case quá chi tiết (sub-function), gộp lại. YES → phạm vi vừa đúng (user-goal level).

### Rule 2 — Goal Level (3 cấp độ)

| Cấp độ | Mô tả | Nên viết? |
|---------|-------|-----------|
| Summary (cloud) | Use Case trải nhiều session | ❌ Gộp nhiều Use Case |
| **User-goal (sea)** ✅ | 1 actor, 1 session, 1 business goal | ✅ Đúng |
| Sub-function (fish) | 1 bước nhỏ trong Use Case khác | ❌ Gộp vào Use Case cha hoặc làm Includes |

### Rule 3 — 1 Actor, 1 Goal, 1 Session

Mỗi Use Case đúng: 1 primary actor + 1 business goal + hoàn thành trong 1 continuous session. Thấy 2 goal → tách 2 Use Case.

### Rule 4 — System Boundary

Use Case mô tả **tương tác** giữa actor và system, KHÔNG phải nội bộ system. Mỗi step phải là:

- Actor → System (đầu vào)
- System → Actor (đầu ra)

Nếu step không có actor lẫn UI → đó là design detail, không thuộc Use Case.

### 3 kỹ thuật tách Use Case (cho chế độ B)

1. **Goal-driven (top-down)**: Mỗi goal của mỗi actor = 1 Use Case
2. **Event-driven**: External (click, submit, cron) + Internal (batch process) → mỗi event = 1 Use Case
3. **CRUD-driven**: Mỗi business entity (Project, Task, Team Member…) → kiểm tra Create/Read/Update/Delete → mỗi thao tác = 1 Use Case

### Kết quả đầu ra của Bước 2

- **Chế độ A**: Xác nhận phạm vi bằng 1 câu, hỏi người dùng xác nhận trước Bước 3
  > "Phạm vi: mức mục tiêu người dùng. Tác nhân chính: [X]. Mục tiêu: [Y]. Ranh giới hệ thống: [Z]. Bạn xác nhận để tôi viết tiếp?"
- **Chế độ B**: Danh sách Use Case, nhóm theo tác nhân chính:

```markdown
**Quản lý dự án**

- **UC-PROJ-01:** Tạo dự án mới (ưu tiên Cao)
- **UC-TASK-01:** Giao công việc (ưu tiên Cao)
```

→ Hỏi: "Bạn muốn viết chi tiết Use Case nào trước?"

---

## Bước 3 — Viết Use Case (13 trường, theo nhóm)

Đọc và sao chép cấu trúc từ `templates/use-case-template.md`. Use Case viết bằng tiêu đề và danh sách, không dùng bảng: các bước và ngoại lệ là văn bản đọc theo thứ tự, đưa vào ô bảng sẽ khó đọc. Biểu mẫu là nguồn duy nhất cho tên trường, bố cục và quy ước mã, để mọi Use Case trong cùng dự án có hình thức giống nhau.

13 trường nội dung: Tác nhân, Mô tả, Điều kiện tiên quyết, Điều kiện kết quả, Mức ưu tiên, Tần suất sử dụng, Quy trình chính, Quy trình thay thế, Ngoại lệ, Bao gồm, Yêu cầu đặc biệt, Giả định, Ghi chú và vấn đề mở. Phần định danh (mã, tên, người tạo, ngày) đi kèm ở đầu. Trường không có nội dung thì bỏ khỏi bản giao, trừ khi thiếu nó là một vấn đề mở.

### 5 nhóm — viết tuần tự, dừng sau mỗi nhóm

| Nhóm | Nội dung | Xác nhận |
|------|----------|----------|
| **Nhóm 1** | ID, Name, History, Actor, Description | "Xong nhóm 1. Bạn xác nhận để viết tiếp điều kiện và mức ưu tiên?" |
| **Nhóm 2** | Preconditions, Postconditions, Priority, Frequency | "Xong nhóm 2. Bạn xác nhận để viết tiếp Quy trình chính?" |
| **Nhóm 3** | Normal Course of Events (happy path) | "Xong nhóm 3. Bạn xác nhận để viết tiếp quy trình thay thế và ngoại lệ?" |
| **Nhóm 4** | Alternative Courses + Exceptions | "Xong nhóm 4. Bạn xác nhận để viết nhóm cuối?" |
| **Nhóm 5** | Includes, Special Requirements, Assumptions, Notes | "Đã viết xong." Sau đó chạy Bước 4 luôn, không cần hỏi |

### Cách điền từng trường

**Use Case Name**: `Verb + Object`, active voice. ✅ "Create new project" | ❌ "Enrollment", "Manage projects"

**Actor**:

- *Primary*: khởi tạo Use Case, được lợi từ kết quả
- *Secondary*: hỗ trợ (payment gateway, OTP service…)
- KHÔNG viết "User" — phải cụ thể (Project Manager, Team Member, Admin…)

**Preconditions**: Điều kiện **phải đúng** trước khi Use Case bắt đầu. Có thể verify được.

- ✅ "Project Manager has logged in and has permission to create projects in the workspace"
- ❌ "Project Manager is motivated to work" (không verify được)

**Postconditions**: Trạng thái system **SAU KHI** Use Case hoàn thành thành công. Verify được. Chỉ ghi điều hệ thống tự bảo đảm được và đúng với mọi exception mà kết quả chính vẫn giữ: nếu lịch hẹn vẫn hợp lệ khi SMS lỗi, ghi "yêu cầu gửi SMS đã được ghi nhận", không ghi "SMS đã tới người nhận".

- ✅ "Project record is created with status='Active' and project members are notified"
- ❌ "Project Manager is satisfied"

**Normal Course of Events**:

- Danh sách đánh số, 1 action mỗi step
- Xen kẽ Actor / System, chủ ngữ rõ ràng
- **KHÔNG** nhúng if/else, loop trong Normal Course → chuyển sang Alternative/Exception
- ✅ "1. Project Manager clicks 'Create Project'. 2. System displays the project creation form. 3. Project Manager fills in project details and clicks 'Save'."
- ❌ "1. If Project Manager has admin role, show all options; otherwise show limited options…" (branching nhúng)

**Alternative Courses**: Đường đi khác nhưng **vẫn dẫn đến thành công**. Định dạng: `UC-XX-YY.TT.N`, mở đầu bằng "Tại bước Y, nếu [điều kiện]" và ghi rõ đúng một bước quay về; hai đích khác nhau thì tách thành hai quy trình.

**Exceptions**: Trường hợp **thất bại** (lỗi, validation fail, timeout). Định dạng: `UC-XX-YY.NL.N`. Mỗi exception cần: trigger + system response + final state. Khi cho thử lại, quay về bước vẫn chạy lại đủ các kiểm tra trước khi ghi dữ liệu. Nếu không chắc dữ liệu đã được ghi chưa (hết thời gian chờ, phiên hết hạn sau khi gửi), không khẳng định "chưa tạo"; nêu cách người dùng biết kết quả thật.

Với bước tạo hoặc đổi dữ liệu, tách hai tình huống dễ bị lẫn:

- **Người khác làm trước:** ví dụ khung giờ đã có người khác giữ. Trigger phải ghi rõ là *người khác*.
- **Chính người đó gửi lại** (bấm hai lần, mất kết nối), dù lần đầu đã xong hay còn đang xử lý: có tối đa một bản ghi và một lần thông báo; người dùng nhận đúng kết quả của lần đầu, dù là thành công hay bị từ chối, và không bao giờ bị từ chối vì chính bản ghi của mình. Lần đầu gặp lỗi kỹ thuật thì người dùng được thử lại. Trigger phải bao gồm mọi trường hợp mà phần phản hồi nhắc đến.

Use Case chỉ nêu kết quả người dùng thấy. Cách nhận biết "cùng một yêu cầu" và cách phản hồi khi lần đầu còn đang xử lý thuộc SRS: ghi "chi tiết ở SRS" (dẫn mã nếu đã có), không tự đặt cơ chế.

**Includes**: Use Case con được gọi bởi Use Case hiện tại. Ví dụ: Use Case "Enroll" includes Use Case "Process payment".

**Special Requirements**: Chỉ ghi Non-Functional Requirements riêng cho Use Case này và có căn cứ; bỏ nhóm không có nội dung — Performance ("catalog loads ≤ 2s"), Security ("TLS 1.3"), Usability, Compliance…

**Assumptions**: Giả định trong phân tích. Khác với Precondition — precondition là hard requirement; assumption là belief chưa verified.

**Notes and Issues**: Định dạng `[CĐ-N] câu hỏi | Người phụ trách | Hạn | Giải pháp`. Bỏ cột chưa có thông tin. Chỉ ghi vấn đề làm đổi luồng, quy tắc hoặc phạm vi, thường không quá 7; điều đã nằm trong Giả định thì không hỏi lại, chỉ dẫn mã.

---

## Bước 4 — Validate (checklist 20 điểm)

Chạy đủ 20 mục C1–C20 trong `references/quality-checklist.md` trước khi bàn giao. Sửa ngay các lỗi sửa được từ nguồn.

**Đầu ra khi viết mới:** một dòng, ví dụ "Đạt 18/20; quy ước mã và tần suất sử dụng chờ xác nhận (CĐ-1, CĐ-2)".
**Đầu ra khi rà soát (chế độ C):** danh sách, mỗi mục ❌ hoặc ⚠️ một dòng: **tên mục**: vấn đề → đề xuất sửa.

---

## Anti-patterns — Tránh tuyệt đối

1. **Use Case = UI flow**: Mô tả mọi button click → đó là wireframe spec, không phải Use Case
2. **Use Case = User Story**: User Story là one-liner "As a… I want… So that…" — Use Case là detailed interaction
3. **Use Case = Business Process**: Business Process cover cả process; Use Case cover 1 actor + 1 system
4. **Verb mơ hồ**: "Manage", "Handle", "Process" → dùng động từ cụ thể
5. **Nhét quá nhiều**: Create project + assign members + set permissions + send notifications trong 1 Use Case → dùng Includes để tách
6. **Chỉ happy path**: Không có exception → developer và QA không có gì để làm
7. **Precondition mơ hồ**: "System is ready" → phải verify được

---

## Tài liệu tham khảo

| File | Nội dung |
|------|----------|
| `references/template-guide.md` | Hướng dẫn chi tiết từng trường (ProjectOS examples) |
| `references/writing-style.md` | Conventions viết (active voice, numbering, anti-patterns) |
| `references/quality-checklist.md` | Checklist 20 điểm + ví dụ pass/fail |
| `references/examples.md` | 2 Use Case mẫu hoàn chỉnh (Create Project, Assign Task) |
| `templates/use-case-template.md` | Template sao chép sẵn dùng |
| `../ba-srs-writer/references/srs-template.md` | Tham chiếu SRS template — Use Case là đầu vào cho Mode B của ba-srs-writer |

---

## Quy ước đặt tên file

`<Use-Case-ID>_<use-case-name-kebab>.md` — ví dụ: `UC-PROJ-01_create-project.md`
