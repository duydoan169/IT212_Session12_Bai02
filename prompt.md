## Prompt 1 — Thiết lập vai trò và ngữ cảnh

```
Bạn là Senior Business Analyst / System Analyst với 10 năm kinh nghiệm
viết tài liệu đặc tả phần mềm (SRS) cho các dự án Ngân hàng số/FinTech.

Tôi đã có sẵn tài liệu "Kết quả phân tích nghiệp vụ" (Bài tập 01) cho
dự án "Mở tài khoản ngân hàng trực tuyến eKYC - ABC Bank", bao gồm:
Actors, Business Flow, Functional Requirements, Non-Functional
Requirements, Assumptions & Business Rules, User Story, Use Case.

Ban Giám Đốc đã chốt scope dựa trên tài liệu này. Nhiệm vụ của bạn là
tổng hợp toàn bộ thông tin trên thành một tài liệu SRS (Software
Requirements Specification) chính thức theo chuẩn IEEE 830, để
Handover cho Development Team và QA Team bắt đầu công việc.

Hãy đọc kỹ tài liệu Bài 01 tôi đính kèm trước khi bắt đầu.
```

---

## Prompt 2 — Yêu cầu cấu trúc tài liệu SRS

```
Hãy xây dựng tài liệu SRS với cấu trúc bắt buộc sau:

Phần 1: Introduction
  - Purpose (mục đích tài liệu)
  - Scope (phạm vi hệ thống eKYC)
  - Definitions, Acronyms (eKYC, OCR, Liveness Check, CIF, AML, KYC,
    Face Matching, OTP, CCCD, Core Banking...)

Phần 2: Overall Description
  - Product Perspective
  - User Classes and Characteristics
  - Constraints (giới hạn về luật pháp, công nghệ)

Phần 3: Specific Functional Requirements
  - Bắt buộc chia theo 4 module: Đăng ký tài khoản, Upload & Đọc CCCD
    (OCR), Xác thực khuôn mặt (Liveness + Face Matching), Kích hoạt
    tài khoản. Mỗi module cần mô tả input/output, điều kiện tiên
    quyết, luồng xử lý chính và luồng ngoại lệ, được đánh mã theo
    chuẩn FR-xx.

Phần 4: Non-Functional Requirements
  - Chỉ rõ tiêu chuẩn định lượng cho Security (bảo mật dữ liệu cá
    nhân/sinh trắc học), Performance (thời gian phản hồi API cho từng
    service: OCR, Liveness, Face Matching, Core Banking), Availability
    (SLA uptime, cơ chế retry/failover).

Phần 5: Visual Diagram
  - Sinh mã Mermaid (dạng graph) mô tả Use Case Diagram thể hiện đầy
    đủ các actor (Khách hàng cá nhân, Operation/Admin) và use case
    tương ứng, có quan hệ include/extend giữa các use case liên quan
    (OCR include vào Chụp CCCD, Face Matching include vào Liveness,
    Tự động phê duyệt include Kiểm tra trùng lặp + AML/Fraud, Xử lý
    ngoại lệ extend Tự động phê duyệt).

Giữ nguyên các mã đã có ở Bài 01 (FR-01...FR-20, BR-01...BR-14,
UC-01...UC-12) để đảm bảo truy vết (traceability) giữa BA document và
SRS.
```

---

## Prompt 3 — Yêu cầu render sơ đồ Mermaid thành ảnh

```
Sơ đồ Mermaid ở Phần 5 phải được render thành file ảnh (PNG) thực tế
bằng mermaid-cli (mmdc), không chỉ để dạng code text, sau đó chèn ảnh
đã render vào đúng vị trí trong tài liệu Word (.docx).
```

---

## Prompt 4 — Yêu cầu định dạng file bàn giao

```
Xuất kết quả thành file Word (.docx) chuẩn để bàn giao (Handover) cho
Development và QA, có Mục lục (Table of Contents), heading rõ ràng
theo từng Phần (Heading 1) và mục con (Heading 2/3), bảng
(table) cho Functional Requirements và Definitions/Acronyms, và ảnh
sơ đồ Use Case Diagram đã render ở Phần 5.
```
