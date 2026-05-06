### 1. Dependency Map

| Lớp (Tier) | External Dependency | Worst-case scenario | Plan B (Kích hoạt & Deploy < 7 ngày) | Cost của Plan B |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1 — Critical** | **Vision API**<br>*(Gemini Pro / Claude Sonnet)* | API bị rate limit ngặt nghèo hoặc sập đột ngột trong tuần đầu chạy Beta, khiến tính năng trích xuất bảng biểu tê liệt hoàn toàn. | Viết sẵn một abstract layer trong code, tự động fallback sang mô hình Vision của vendor dự phòng ngay khi mô hình chính báo lỗi timeout hoặc vượt limit. | 3 ngày dev (để chuẩn hóa chung định dạng output của 2 API), tốn thêm chi phí API dự phòng. |
| **Tier 1 — Critical** | **Cloud Infrastructure**<br>*(Railway / Docker container)* | Container sập do tràn RAM (Out of Memory) khi xử lý chunking hàng loạt file PDF học thuật dung lượng lớn cùng lúc. | Đóng gói sẵn Docker image chuẩn, viết sẵn script CI/CD để có thể pull và deploy tạc đạn sang một nền tảng cloud dự phòng khác trong vòng 2 giờ. | 1 ngày setup script, khoảng $10-$20/tháng duy trì server dự phòng ở chế độ ngủ (sleep). |
| **Tier 2 — Important** | **Frontend PDF Engine**<br>*(PDF.js)* | Thư viện không trích xuất được chính xác tọa độ (bounding box) của các chuẩn PDF cũ, phá vỡ hoàn toàn tính năng Split-view auto-scroll. | Tạm thời tắt tính năng auto-scroll trên màn hình PDF gốc. Chuyển sang hiển thị ảnh tĩnh của bảng/biểu được AI cắt ra nằm ngay sát bên dưới câu trả lời. | 1 ngày điều chỉnh UI bằng Tailwind và thêm thông báo Expectation Management cho user. |

---

### 2. Critical Path 

**Danh sách các tasks chính:**
1. Setup Data Pipeline.
2. Legal Compliance.
3. Build Frontend UI.
4. Vision API Integration.
5. End-to-end Testing.
6. Xử lý Fallback UX.
7. Setup Analytics Tracking.
8. Launch Closed Beta.

**Xác định Blocking:**
* Task 1 (Data Pipeline) và Task 2 (Legal Compliance) bắt buộc phải xong mới được phép thực hiện Task 4 (API Integration) để tránh rủi ro rò rỉ dữ liệu.
* Task 4 bắt buộc phải xong mới chạy được Task 5 (E2E Testing).
* Task 5 (Pass) là điều kiện kiên quyết để tiến tới Task 8 (Launch Beta).
* Task 3 (Frontend UI), Task 6 (Fallback UX) và Task 7 (Analytics) là các tasks có thể làm song song bên ngoài luồng chính (có buffer time), chậm 1-2 ngày không ảnh hưởng toàn cục.

**Sơ đồ Critical Path (Chuỗi đỏ dài nhất):**

```text
CRITICAL PATH 

[ Data Pipeline ] ➡️ [ Legal Compliance ] ➡️ [ API Integration ] ➡️ [ E2E Testing ] ➡️ [ Launch Beta ]
                             ⬆️                                         ⬆️                   ⬆️
                      [ Frontend UI ]                            [ Fallback UX ]       [ Analytics ]
```