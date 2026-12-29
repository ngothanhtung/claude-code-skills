# Biểu mẫu SRS

> **Cách dùng:** chép phần dưới đường kẻ, thay `[...]` bằng thông tin có nguồn, bỏ phần không áp dụng và mọi lời hướng dẫn. Điều chưa biết ghi `[CHƯA XÁC ĐỊNH: CH-01]` và đặt câu hỏi ở mục 7. Mỗi quy tắc viết một nơi, chỗ khác dẫn mã. Điều kiện đạt và trạng thái theo [checklist](../checklists/quality-checklist-srs.md).

---

# SRS: [Tên hệ thống / tính năng]

- **Phiên bản:** [x.y], [ngày] | **Trạng thái:** [Draft / Review / Approved]
- **Nguồn:** [Tài liệu, phiên bản, mục; hoặc mô tả trực tiếp]
- **Phê duyệt:** [Chưa có / người, ngày, phiên bản]

## 1. Phạm vi

[1–2 câu: hệ thống làm gì, cho ai.]

- **Bao gồm:** [...]
- **Không bao gồm:** [...]
- **Thuật ngữ:** [Chỉ từ có thể hiểu khác nhau] là [định nghĩa]

## 2. Yêu cầu chức năng

Quy tắc dùng cho nhiều yêu cầu, nếu có:

- **QT-01:** [Quy tắc]

### Yêu cầu đơn giản

Chỉ hiển thị hoặc lấy dữ liệu, không có quy tắc riêng: mỗi yêu cầu một dòng.

- **SRS-01 [Tên]** ([nguồn]): [hiển thị gì, lọc và sắp xếp theo gì, khi trống thì sao]

### SRS-02: [Yêu cầu có quy tắc hoặc làm thay đổi dữ liệu]

[Một câu: hệ thống phải làm gì, quan sát được.]

- **Nguồn:** [FR / US / AC / UC] | **Ưu tiên:** [Theo nguồn]
- **Ai, khi nào:** [Vai trò và quyền; sự kiện kích hoạt; trạng thái trước đó]
- **Kết quả:** [Dữ liệu và trạng thái thay đổi; điều người dùng nhận được]

**Thứ tự kiểm tra** (dừng ở lỗi đầu tiên; khi bị từ chối, dữ liệu giữ nguyên trừ khi ghi khác):

| # | Điều phải đúng | Mã lỗi | Người dùng nhận được |
| --- | --- | --- | --- |
| 1 | [Điều kiện] | [Mã] | [Lý do và bước tiếp theo] |

**Kịch bản** (chỉ điều bảng trên chưa nói: luồng chính, đúng mốc, nhiều thao tác cùng lúc):

| Kịch bản | Điều kiện | Kết quả mong đợi |
| --- | --- | --- |
| [Luồng chính, AC-01] | [...] | [...] |
| [Đúng mốc / cùng lúc] | [...] | [...] |

**Yêu cầu gửi lại** (chỉ khi thao tác tạo hoặc đổi dữ liệu; cùng một người bấm hai lần, mất kết nối, tải lại trang):

- **Cùng một yêu cầu là:** [Dấu hiệu nhận biết; khi nào tính là yêu cầu mới; còn nhận ra trong bao lâu; cùng dấu hiệu nhưng khác người gửi hoặc khác nội dung thì từ chối, kiểm tra điều này trước khi trả lại kết quả cũ]
- **Lần đầu đã thành công:** [Trả lại kết quả lần đầu; không tạo thêm bản ghi, không lặp thông báo hay thu tiền]
- **Lần đầu đang xử lý:** [Hai yêu cầu đến đúng cùng lúc thì chỉ một được xử lý; kết quả của lần kia khi lần đầu thành công, bị từ chối, gặp lỗi kỹ thuật; hệ thống sập giữa chừng thì thoát khỏi "đang xử lý" bằng cách nào]
- **Lần đầu thất bại:** [Với mọi dòng lỗi trong bảng kiểm tra và lỗi kỹ thuật: lần sau xử lý lại từ đầu hay trả lại lỗi cũ]
- **Không rõ lần đầu đã ghi chưa:** [Không khẳng định "chưa tạo"; người dùng xem kết quả thật bằng cách nào, kể cả sau khi tải lại trang hoặc đăng nhập lại]
- **So với kiểm tra xung đột:** [Kiểm tra gửi lại trước; nếu xung đột với chính bản ghi của người gửi thì vẫn là gửi lại. Kiểm tra gửi lại, kiểm tra xung đột và ghi dữ liệu là một thao tác không thể chen ngang, để hai yêu cầu của cùng người từ hai tab cũng không tạo hai bản ghi]

## 3. Dữ liệu

### [Tên đối tượng]

[Một câu: gồm những thông tin gì; các trường hiển nhiên chỉ kể tên ở đây.]

- **[Trường có quy tắc]:** [kiểu, miền giá trị, duy nhất, ý nghĩa khi trống]
- **Trạng thái:** [A → B khi ...; mỗi trạng thái chờ có lối ra]
- **Quyền xem và lưu giữ:** [Theo nguồn]

## 4. Yêu cầu phi chức năng và ràng buộc

| Mã | Yêu cầu và ngưỡng | Cách kiểm tra | Nguồn |
| --- | --- | --- | --- |
| [NFR-01] | [Hiệu suất / bảo mật / khả dụng: ngưỡng, điều kiện tải] | [Cách đo] | [Nguồn hoặc CH-xx] |
| [RB-01] | [Ràng buộc công nghệ, chuẩn, pháp lý đã xác nhận] | [...] | [...] |

## 5. Giao diện với hệ thống khác

Chỉ gồm giao tiếp với hệ thống hoặc đội khác, hoặc API mà người dùng yêu cầu đặc tả. Màn hình gọi vào chính hệ thống này đã nằm ở mục 2.

### GD-01: [Tên thao tác / sự kiện]

[Một câu: bên gửi, bên nhận, phục vụ SRS nào.]

- **Định danh:** [HTTP method + path / tên message / định dạng file; chỉ loại thực tế]
- **Vào:** [trường (kiểu, bắt buộc); ...]
- **Ra khi thành công:** [...]
- **Lỗi:** [Mã và cách hệ thống xử lý; dẫn dòng ở mục 2 nếu đã có]

Từ 6 trường trở lên thì dùng bảng: Chiều, Trường, Kiểu, Bắt buộc, Ràng buộc.

## 6. Truy vết

- **Đã bao phủ đủ:** [FR-01, AC-01 đến AC-04, UC luồng chính]
- **[Nguồn chưa đủ]:** [mã liên quan], còn thiếu [CH-xx hoặc lý do]

## 7. Câu hỏi mở

**Phải trả lời trước khi lập trình** (quan trọng nhất trước, mỗi câu một ý; gồm mọi câu làm đổi hành vi, dữ liệu lưu, tiền hoặc quyền):

- **CH-01:** [Câu hỏi] | Ảnh hưởng: [mã bị chặn] | Người trả lời: [vai trò]

**Trả lời sau được** (mỗi câu một dòng, kèm cách tạm dùng nếu có):

- **CH-06:** [Câu hỏi]

## 8. Thay đổi (chỉ khi cập nhật bản cũ)

- **[Phiên bản]:** [Mã thêm / sửa / ngừng dùng; tác động lên giao diện, dữ liệu, test; quyết định và người xác nhận]
