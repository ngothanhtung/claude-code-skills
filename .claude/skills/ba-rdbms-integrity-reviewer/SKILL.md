---
name: 'ba-rdbms-integrity-reviewer'
description: 'Use when reviewing, auditing or designing a relational schema - SQL DDL, migration files, ERD/Mermaid, Prisma, TypeORM, SQLAlchemy models or table descriptions - especially for finance, orders, inventory, HR or permissions, or when asked how to prevent garbage data, duplicates, orphan records or out-of-sync data. Kích hoạt khi rà soát, review schema, thiết kế bảng, CSDL, migration, toàn vẹn dữ liệu, dữ liệu rác, dữ liệu trùng, bản ghi mồ côi.'
---

# Rà soát Thiết kế CSDL Quan hệ & Tính Toàn vẹn Dữ liệu

## Nguyên tắc

Database là chốt chặn cuối cùng: script import, SQL chạy tay và service khác đều đi vòng qua ứng dụng. Với mỗi bảng, hỏi: **"Câu lệnh nào chạy được ngay bây giờ mà để lại dữ liệu sai?"** Mỗi câu lệnh như vậy là một finding.

Trả lời bằng ngôn ngữ của người dùng. Giữ nguyên nhãn `[CRITICAL]`, `[WARNING]`, `[SUGGESTION]`.

## Trước khi rà soát

1. **Xác định hệ CSDL và phiên bản** từ input. Nếu không có, giả định PostgreSQL và ghi giả định đó vào phần Tóm tắt.
2. **Phân loại từng bảng:** giao dịch/lịch sử (tiền, đơn hàng, tồn kho, chấm công, phân quyền), danh mục, hay bảng nối. Loại bảng quyết định `ON DELETE` và mức nghiêm trọng.
3. **Xác định bảng đã có dữ liệu chưa.** Nếu đã có hoặc không rõ, bản sửa cần thêm truy vấn tìm dòng vi phạm và `ALTER TABLE`.

## 6 trụ cột: kiểm tra từng bảng, lần lượt

**1. Thực thể**

- Bảng nào thiếu PK? PK có `NOT NULL` và `UNIQUE` không (ORM có thể khai báo khác DB)?
- Surrogate hay natural key: natural key có thể đổi (email, CCCD, SKU) thì dùng surrogate làm PK và giữ natural key bằng `UNIQUE`. Bảng nối thuần dùng PK composite 2 cột là đúng. PK từ 3 cột mà bảng khác phải tham chiếu thì cân nhắc surrogate + `UNIQUE`.
- Auto-increment lộ số lượng ra ngoài; UUIDv4 làm phân mảnh index nhiều hơn UUIDv7/ULID.

**2. Tham chiếu**

- Mọi cột `*_id` có `FOREIGN KEY` ở mức DB không? Bảng đích không có trong input thì ghi rõ là chưa xác minh được.
- `ON DELETE`/`ON UPDATE` có đúng nghiệp vụ không? `CASCADE` chạm tới bảng giao dịch/lịch sử là `[CRITICAL]`: lần theo cả chuỗi và nêu bảng cuối cùng bị mất. `CASCADE` trên bảng nối thuần là hợp lý.
- Cột FK có index chưa (kể cả là cột đầu của index khác)? Thiếu index thì xóa/sửa dòng cha phải quét cả bảng con và giữ lock lâu. **Thiếu index FK phải là một finding, không chỉ lặng lẽ thêm vào bản sửa.**

**3. Miền giá trị**

- Tiền: `DECIMAL/NUMERIC`, không `FLOAT`. Thời điểm: kiểu có múi giờ. `VARCHAR(n)`: `n` theo nghiệp vụ.
- Trường bắt buộc có `NOT NULL`? Trường cần giá trị khởi tạo có `DEFAULT`?
- `CHECK` cho số lượng, số tiền, phần trăm 0-100, ngày kết thúc >= ngày bắt đầu, enum/trạng thái. `CHECK` cho qua `NULL`, nên cột bắt buộc cần cả `NOT NULL`.

**4. Duy nhất & nghiệp vụ**

- Email, mã đơn, SKU, CCCD, tên role có `UNIQUE`? Cặp cột nào không được lặp (người + role, ví + loại tiền)?
- `UNIQUE` có cột nullable: nhiều dòng `NULL` cùng lọt qua. `UNIQUE (email, deleted_at)` vì vậy **không** chặn được trùng giữa các dòng đang hoạt động; dùng partial unique index.
- Bảng giao dịch: retry có ghi hai lần không (`idempotency_key UNIQUE`)?

**5. Chuẩn hóa**

- 1NF: chuỗi phân cách dấu phẩy, JSON chứa dữ liệu cần ràng buộc. 2NF: cột chỉ phụ thuộc một phần khóa. 3NF: phụ thuộc bắc cầu (`dept_id` đi cùng `dept_name`).
- Với mỗi cột lặp, phân biệt: **snapshot có chủ đích** (giá và tên hàng lúc mua) thì giữ và ghi comment; **bản sao phải luôn khớp** thì bỏ, hoặc nêu cơ chế đồng bộ và rủi ro lệch.
- Nêu anomaly cụ thể: Insert, Update hay Delete.

**6. Đồng thời & kiểm toán**

- Bảng có số dư, tồn kho, trạng thái hoặc lương: có `version` (hoặc `updated_at`) để chống ghi đè không? Cột chỉ có tác dụng khi `UPDATE` kèm `WHERE version = ?`.
- Có `created_at`, `updated_at` không? `DEFAULT now()` chỉ chạy lúc `INSERT`.
- Dữ liệu quan trọng: xóa cứng có bị chặn không, ai đổi lương/quyền/số dư có lưu vết không (soft delete, audit log, ledger chỉ thêm)?

## Mức nghiêm trọng

| Nhãn           | Điều kiện                                                                                                                                                                                                                            |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `[CRITICAL]`   | Một câu lệnh hợp lệ hôm nay gây mất dữ liệu, sai tiền, bản ghi mồ côi, hoặc đưa dữ liệu rác/trùng vào tiền, định danh, phân quyền, tồn kho                                                                                           |
| `[WARNING]`    | Ràng buộc chính đã có nhưng còn khe hẹp (email đã `UNIQUE` nhưng lọt khoảng trắng thừa hay sai định dạng); hoặc chỉ sai khi app có bug, có ghi đồng thời, hay dữ liệu lớn; hoặc rác ở cột mô tả (tiêu đề rỗng, tag trùng hoa/thường) |
| `[SUGGESTION]` | Hiệu năng, đặt tên, khả năng bảo trì; dữ liệu vẫn đúng nếu bỏ qua                                                                                                                                                                    |

Rủi ro tổng thể: **Critical** nếu có `[CRITICAL]` về mất dữ liệu hoặc tiền; **High** nếu có `[CRITICAL]` khác; **Medium** nếu cao nhất là `[WARNING]`; **Low** nếu chỉ có `[SUGGESTION]` hoặc không có finding. Schema tốt thì kết luận Low và ít finding là kết quả đúng.

## Định dạng đầu ra (bắt buộc, đúng thứ tự)

```markdown
## 1. Tóm tắt đánh giá

- **Rủi ro tổng thể:** Low | Medium | High | Critical. <một câu lý do>
- **Hệ CSDL:** <tên, phiên bản; ghi "giả định" nếu input không nêu>
- **Điểm mạnh:** <bảng.cột và điều đang làm đúng>

| Trụ cột     | Kết quả                                           |
| ----------- | ------------------------------------------------- |
| 1. Thực thể | <số hiệu finding, hoặc "Đạt: lý do gắn với bảng"> |

(đủ 6 dòng; dòng này không in ra)

## 2. Danh sách lỗi & lỗ hổng

### [CRITICAL]

**C1. `bảng.cột`: <tên lỗi>**

- **Vấn đề:** <ràng buộc sai hoặc thiếu>
- **Kịch bản lỗi:** <câu lệnh hoặc chuỗi sự kiện, kèm giá trị cụ thể và hậu quả>

### [WARNING]

**W1. ...** (cùng cấu trúc)

### [SUGGESTION]

**S1. ...** (cùng cấu trúc)

## 3. Mã sửa đổi đề xuất

<DDL/ORM đầy đủ, cùng định dạng với input; mỗi thay đổi có comment `-- C1: lý do`>

**Cần xác nhận:** <giả định nghiệp vụ cần người dùng trả lời, nếu có>
```

- Mỗi finding là một nguyên nhân gốc. Nhiều cột cùng nguyên nhân thì gộp và liệt kê đủ, luôn viết `bảng.cột`.
- Mỗi finding có phần sửa tương ứng ở mục 3, và mỗi thay đổi ở mục 3 trỏ về một finding. Sửa cần đổi code app (tách bảng, bỏ cột) vẫn viết DDL, kèm ghi chú app phải đổi gì.
- Danh sách enum không có trong input: lấy giá trị thấy được, ghi vào "Cần xác nhận".
- Khi bảng có thể đã có dữ liệu: với mỗi truy vấn tìm dòng vi phạm, nêu cách xử lý đề xuất mà không làm mất dữ liệu, hoặc đưa vào "Cần xác nhận". Ghi rõ lệnh nào khóa bảng và lệnh nào không chạy được trong transaction (như `CREATE INDEX CONCURRENTLY`). Tên constraint suy đoán thì ghi là cần kiểm tra.
- Viết ngắn để người đọc sửa được ngay: **Vấn đề** một câu, **Kịch bản lỗi** tối đa hai câu. Không lặp lại ở mục 3 điều đã giải thích ở mục 2; comment chỉ ghi mã finding và lý do ngắn.
- Chỉ nói "đã chạy thử" khi thật sự đã chạy.

**Khi input chưa có schema** (yêu cầu thiết kế bảng mới, hoặc hỏi cách ngăn dữ liệu rác/trùng/mồ côi): không có gì để liệt kê lỗi, nên trả lời theo thứ tự: (1) DDL đã áp dụng đủ 6 trụ cột, mỗi ràng buộc có comment nêu lỗi mà nó chặn; (2) bảng 6 trụ cột, mỗi dòng trỏ tới bảng.cột trong DDL vừa viết; (3) điều DB không tự chặn được và app phải làm; (4) Cần xác nhận.

## Khác biệt giữa các hệ CSDL

Bản sửa phải chạy được trên đúng hệ của người dùng.

| Nhu cầu                     | PostgreSQL                                         | MySQL 8 (InnoDB)                                                                                          | SQL Server                                |
| --------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| Unique khi có soft delete   | `CREATE UNIQUE INDEX ... WHERE deleted_at IS NULL` | Không có partial index; dùng functional index `((CASE WHEN deleted_at IS NULL THEN email END))` (8.0.13+) | Filtered index `WHERE deleted_at IS NULL` |
| Nhiều `NULL` trong `UNIQUE` | Cho phép (15+: `NULLS NOT DISTINCT` để chặn)       | Cho phép                                                                                                  | Chỉ một `NULL`                            |
| Thời điểm                   | `TIMESTAMPTZ`                                      | Không có `TIMESTAMPTZ`; `DATETIME` lưu UTC, hoặc `TIMESTAMP` (tới 2038)                                   | `DATETIMEOFFSET`                          |
| Index cho cột FK            | Tự tạo bằng tay                                    | Tự động khi có FK                                                                                         | Tự tạo bằng tay                           |
| `CHECK`                     | Có                                                 | Chỉ được thực thi từ 8.0.16                                                                               | Có                                        |
| Chặn xóa cha                | `RESTRICT`                                         | `RESTRICT`                                                                                                | `NO ACTION`                               |

ORM:

- **Prisma:** `relationMode = "prisma"` nghĩa là DB không có FK nào, và cột quan hệ không có index tự động (cần `@@index`). `CHECK` và functional index phải viết trong SQL migration.
- **TypeORM:** `@Check(...)`, `@Index([...], { unique: true, where: "..." })`; `createForeignKeyConstraints: false` tắt FK.
- **SQLAlchemy:** `CheckConstraint`, `Index(..., unique=True, postgresql_where=...)`; `cascade=` trong `relationship()` là logic ORM, còn `ForeignKey(ondelete=...)` mới là mức DB.

## Ví dụ mẫu (PostgreSQL)

**Bad**

```sql
CREATE TABLE payments (
  id BIGSERIAL PRIMARY KEY,
  order_id BIGINT REFERENCES orders(id) ON DELETE CASCADE,
  amount FLOAT,
  status VARCHAR(20)
);
```

**Finding viết đúng**

> **C1. `payments.order_id`: `ON DELETE CASCADE` trên dữ liệu tài chính**
>
> - **Vấn đề:** Xóa đơn hàng kéo theo xóa thanh toán.
> - **Kịch bản lỗi:** Nhân viên chạy `DELETE FROM orders WHERE id = 42` để dọn đơn test nhưng nhầm id. Khoản thanh toán 5.000.000đ của đơn 42 biến mất, đối soát với ngân hàng bị lệch và không còn dấu vết.

Viết chưa đạt: "Nên cân nhắc lại chiến lược cascade và thêm index phù hợp." (không có bảng, cột hay kịch bản)

**Good**

```sql
CREATE TABLE payments (
  id         BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  -- C1: RESTRICT giữ lịch sử thanh toán; C2: NOT NULL chặn thanh toán mồ côi
  order_id   BIGINT NOT NULL REFERENCES orders(id) ON DELETE RESTRICT,
  -- C3: FLOAT làm lệch số lẻ khi cộng dồn; CHECK chặn tiền âm hoặc bằng 0
  amount     NUMERIC(19,4) NOT NULL CHECK (amount > 0),
  -- C4: chặn trạng thái gõ sai như 'piad'
  status     TEXT NOT NULL DEFAULT 'pending'
             CHECK (status IN ('pending','paid','refunded')),
  -- C5: retry không ghi hai lần
  idempotency_key TEXT NOT NULL UNIQUE,
  -- W1: UPDATE ... WHERE id = ? AND version = ? chống ghi đè
  version    INT NOT NULL DEFAULT 1,
  -- W2: lưu vết thời gian
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- W3: PostgreSQL không tự tạo index cho FK
CREATE INDEX idx_payments_order_id ON payments(order_id);
```

## Lỗi thường gặp khi rà soát

| Lỗi                                                            | Cách đúng                                            |
| -------------------------------------------------------------- | ---------------------------------------------------- |
| Bỏ qua trụ cột 6 vì người dùng chỉ hỏi về trùng lặp hay mồ côi | Bảng 6 trụ cột luôn đủ 6 dòng                        |
| Gộp "bảng X thiếu nhiều ràng buộc" thành một mục               | Tách theo nguyên nhân gốc, mỗi mục có kịch bản riêng |
| Đưa `TIMESTAMPTZ` hoặc partial index cho MySQL                 | Tra bảng khác biệt ở trên                            |
| Thêm lỗi để danh sách dài hơn khi schema đã tốt                | Xếp đúng mức, kết luận Low                           |
