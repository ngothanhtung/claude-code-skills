# Quality Checklist — Product Discovery

**Scoring:** ✅ pass (đầy đủ) / ⚠️ partial (thiếu một phần) / ❌ fail (chưa có / sai)
**Ngưỡng bàn giao:** ≥ 13/15 ✅ và tất cả mục `[CRITICAL]` phải đạt. Mục 8 không tính điểm nhưng vẫn bắt buộc.

---

## 1. Problem Framing (/3)

- [ ] **[CRITICAL] 1.1 Problem Statement** — Mô tả rõ: (a) vấn đề là gì, (b) ai gặp, (c) hậu quả?
  - ✅ đầy đủ / ⚠️ thiếu 1 yếu tố / ❌ mơ hồ hoặc nhầm với giải pháp

- [ ] **1.2 Pain Point Mapping** — Mỗi pain point có đánh giá: Severity, Frequency, Scope?
  - ✅ đầy đủ / ⚠️ thiếu 1 tiêu chí / ❌ không có

- [ ] **1.3 Baseline Metrics** — Có chỉ số hiện tại để đo lường improvement?
  - ✅ có chỉ số định lượng từ nguồn, hoặc ghi "Chưa đo" kèm cách đo / ⚠️ có nhưng mơ hồ hoặc không rõ nguồn / ❌ không có

## 2. Stakeholder Map (/3)

- [ ] **2.1 Stakeholder Identification** — Tất cả stakeholder chính được liệt kê (name, role, concern)?
  - ✅ đầy đủ (≥ 3) / ⚠️ thiếu / ❌ không có

- [ ] **2.2 Influence/Interest** — Mỗi stakeholder được phân loại theo ảnh hưởng (cao/thấp) × quan tâm (cao/thấp)?
  - ✅ phân loại đủ / ⚠️ thiếu / ❌ không có

- [ ] **2.3 Information Needs** — Mỗi stakeholder chính có thông tin cần nhận từ discovery?
  - ✅ có cho tất cả / ⚠️ thiếu / ❌ không có

## 3. Opportunity Assessment (/2)

- [ ] **3.1 Business Value** — Giá trị kinh doanh được mô tả (định lượng nếu có)?
  - ✅ định lượng rõ / ⚠️ định tính mơ hồ / ❌ không có

- [ ] **[CRITICAL] 3.2 Assumptions marked** — Các giả định được đánh dấu `[GIẢ ĐỊNH: ...]` rõ ràng?
  - ✅ mọi giả định được đánh dấu, hoặc ghi rõ không có giả định / ⚠️ đánh dấu không rõ / ❌ có giả định chưa đánh dấu

## 4. Business Solution Options (/2)

- [ ] **4.1 Options Coverage** — Có tối thiểu 2 phương án nghiệp vụ với: mô tả, lợi ích, rủi ro, chi phí?
  - ✅ 2+ phương án đầy đủ / ⚠️ thiếu thông tin / ❌ 1 phương án

- [ ] **4.2 Recommendation** — Có khuyến nghị phương án (hoặc ghi rõ cần thêm thông tin gì)?
  - ✅ rõ ràng / ⚠️ mơ hồ / ❌ không có

## 5. Feasibility & Risk (/2)

- [ ] **5.1 Feasibility Assessment** — Technical, Resource, Legal được đánh giá?
  - ✅ đầy đủ / ⚠️ thiếu 1 tiêu chí / ❌ không có

- [ ] **5.2 Risk Assessment** — Top 3 risks có mức độ + mitigation cụ thể?
  - ✅ 3 risks đầy đủ / ⚠️ thiếu / ❌ không có

## 6. Prioritization & Decision (/2)

- [ ] **6.1 Impact/Effort Matrix** — Mỗi phương án có tác động, công sức và hành động (bảng hoặc ICE/RICE)?
  - ✅ đủ cho mọi phương án / ⚠️ sơ sài / ❌ không có

- [ ] **[CRITICAL] 6.2 Go/No-Go** — Có kết luận rõ ràng (Go / No-Go / Conditional)?
  - ✅ rõ ràng + lý do / ⚠️ mơ hồ / ❌ không có

## 7. PRD Kickoff Package (/1)

- [ ] **[CRITICAL] 7.1 PRD Kickoff Package** — Đủ 6 inputs cho ba-prd-writer (tên, mục đích, đối tượng, in-scope, out-of-scope, ràng buộc)?
  - ✅ đầy đủ 6 / ⚠️ 4-5 / ❌ < 4

## 8. Overall Quality (/0)

- [ ] **[CRITICAL] 8.1 No tech specs in discovery** — Không có chi tiết triển khai kỹ thuật (API, database, UI components)?
  - ✅ sạch / ❌ có chi tiết kỹ thuật lẫn trong

- [ ] **[CRITICAL] 8.2 No unmarked assumptions** — Không có giả định ngầm (tất cả assumption đều được đánh dấu)?
  - ✅ không có ngầm / ❌ có giả định ngầm

---

## Tổng điểm

| Section | Điểm tối đa | Điểm thực |
| :--- | :---: | :---: |
| 1. Problem Framing | 3 | __/3 |
| 2. Stakeholder Map | 3 | __/3 |
| 3. Opportunity Assessment | 2 | __/2 |
| 4. Business Solution Options | 2 | __/2 |
| 5. Feasibility & Risk | 2 | __/2 |
| 6. Prioritization | 2 | __/2 |
| 7. PRD Kickoff Package | 1 | __/1 |
| **Tổng** | **15** | **__/15** |

**Ngưỡng bàn giao:** ✅ Đạt nếu ≥ 13/15 và tất cả mục `[CRITICAL]` đạt
