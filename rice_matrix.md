### 1. Bảng Điểm RICE (5 Tính năng cốt lõi)

| Tính năng (Feature) | Reach (R) | Impact (I) | Confidence (C) | Effort (E) | RICE Score | Phân tích giả định |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Nút Copy/Export dữ liệu nhanh** | 100 | 2 (High) | 50% | 0.25 | **400** | Mục tiêu cuối cùng của user là lấy được số liệu. Tính năng này mang lại giá trị trực tiếp cực lớn mà code lại rất nhanh. |
| **2. Giao diện tải PDF & Split-view** | 100 | 2 (High) | 50% | 0.5 | **200** | Trọng tâm để test giả định "người dùng muốn tự xác minh". Effort khá thấp nếu tận dụng tốt Tailwind CSS. |
| **3. Trích xuất & Hỏi đáp Bảng/Biểu (Core RAG)** | 100 | 3 (Massive) | 50% | 2.0 | **75** | Đây là trọng tâm của sản phẩm để giải quyết pain point cốt lõi. Tuy nhiên, setup sẽ ngốn khá nhiều thời gian code và test. |
| **4. Khoanh vùng thủ công để model đọc lại (Fallback)** | 40 | 1 (Medium) | 50% | 1.0 | **20** | Chỉ kích hoạt khi model trả về confidence thấp, do đó Reach chỉ ước tính khoảng 40% số session. Việc xử lý tọa độ bounding box trên PDF.js đòi hỏi effort khá lớn. |
| **5. Hỏi đáp chéo giữa các bài báo (Cross-paper Q&A)** | 100 | 3 (Massive) | 50% | 5.0 | **30** | Một tính năng user rất thích, nhưng đòi hỏi kỹ thuật suy luận và liên kết dữ liệu cực kỳ phức tạp. |

---

### 2. Ma trận Value-Effort (2x2 Matrix)

*   **Trục Dọc (Value):** Giá trị mang lại cho user.
*   **Trục Ngang (Effort):** Nguồn lực và thời gian bỏ ra.

**[ Quick Wins ] - Giá trị cao / Nỗ lực thấp**
*   *Feature 1: Nút Copy/Export dữ liệu nhanh.* (Làm xong thấy ngay kết quả, flow mượt mà).
*   *Feature 2: Giao diện tải PDF & Split-view.* (Chốt chặn niềm tin của user với AI, có thể dựng UI rất nhanh).

**[ Strategic Bets ] - Giá trị cao / Nỗ lực cao**
*   *Feature 3: Trích xuất & Hỏi đáp Bảng/Biểu (Core Multimodal RAG).* (Đây là con át chủ bài, tạo ra hào cản cạnh tranh - Moat cho sản phẩm).

**[ Fill-ins ] - Giá trị thấp / Nỗ lực thấp**
*   *Không có tính năng nào lọt vào nhóm này trong 5 core features trên.*

**[ Non-starters ] - Giá trị thấp hoặc Nỗ lực quá khổng lồ**
*   *Feature 4: Khoanh vùng thủ công (Fallback).* (Cần cân nhắc kỹ vì tốn 1 tháng dev chỉ để phục vụ luồng lỗi. Có thể làm bản fix cứng "text highlight" trước thay vì cho user tự vẽ box).
*   *Feature 5: Hỏi đáp chéo giữa các bài báo.* (Vứt vào sọt rác ở Phase MVP này. Quá tốn resource và làm chệch mục tiêu verify lõi trích xuất[cite: 1]).