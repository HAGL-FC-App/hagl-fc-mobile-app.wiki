## Usability Testing and Design Iteration

### 1. Tổng quan quá trình kiểm thử
- **Phương pháp:** Kiểm thử tác vụ thực tế (Task-based Usability Testing) kết hợp thu thập phản hồi qua Google Forms trên bản mẫu tương tác Figma Prototype.
- **Đối tượng tham gia:** 03 người dùng ngoài nhóm (ẩn danh thành **P1, P2, P3**), gồm người thỉnh thoảng theo dõi bóng đá Việt Nam (1/3) và người dùng ứng dụng phổ thông (2/3).
- **Minh chứng dữ liệu khảo sát:** [Google Sheets - Kết quả Usability Testing App HAGL FC](https://docs.google.com/spreadsheets/d/1HYd5GoTtA4OZBGFoGvm2ohbIbaqKOj05v05QokYK7XM/edit?usp=sharing)

### 2. Tổng hợp kết quả theo từng tác vụ (Tasks)

| Mã người dùng | Hồ sơ người tham gia | Tác vụ 1 (Lịch đấu & Đội hình) | Tác vụ 2 (Hồ sơ cầu thủ & MVP) | Tác vụ 3 (Mua áo đấu & Ưu đãi) | Tác vụ 4 (Tài khoản & Hội viên) | Điểm dễ dùng (1–5) | Ghi nhận khó khăn & Góp ý |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **P1** | Người dùng phổ thông | Hoàn thành dễ dàng | Hoàn thành dễ dàng | Hoàn thành dễ dàng | Hoàn thành dễ dàng | **5/5** | Giao diện rõ ràng, dễ đọc, thao tác trôi chảy. |
| **P2** | Thỉnh thoảng xem bóng đá VN | Hoàn thành dễ dàng | Hoàn thành dễ dàng | Hơi lúng túng / mất thời gian tìm nút | Hoàn thành dễ dàng | **5/5** | Khựng lại lâu nhất ở bước **Mua áo**. Đề xuất thêm tỉ lệ kèo cá cược. |
| **P3** | Người dùng phổ thông | Hơi lúng túng / mất thời gian tìm nút | Hoàn thành dễ dàng | Hơi lúng túng / mất thời gian tìm nút | Hoàn thành dễ dàng | **4/5** | Mất thời gian tìm nút ở luồng xem trận đấu và mua áo đấu. |

**Tổng hợp chỉ số định lượng:**
- **Tỷ lệ hoàn thành tác vụ:** 100% (12/12 lượt tác vụ đều hoàn thành, không có lượt bỏ cuộc).
- **Mức độ dễ sử dụng trung bình:** **4.67 / 5.0**.
- **Khả năng đọc & tương phản giao diện:** 100% (3/3) đánh giá *"Rất rõ ràng, dễ đọc"*.

### 3. Phân tích vấn đề & Cải tiến thiết kế (Design Iteration)

1. **Vấn đề ưu tiên khắc phục – Điểm nghẽn ở luồng "Mua áo đấu" (Tác vụ 3):**
   - **Phát hiện:** 2/3 người tham gia (P2, P3) mất thời gian tìm nút thao tác khi thực hiện mua áo đấu; P2 xác nhận đây là bước phải dừng lại suy nghĩ lâu nhất. Nguyên nhân do trên màn hình *Chi tiết sản phẩm*, khu vực chọn kích cỡ (Size) và cụm nút hành động chính (*Thêm vào giỏ hàng / Mua ngay*) nằm thấp phía dưới, đồng thời biểu tượng giỏ hàng nhanh trên thẻ sản phẩm chưa có nhãn gợi ý rõ ràng.
   - **Giải pháp cải tiến trên Figma:**
     - Ghim cố định (sticky bottom bar) cụm nút **Thêm vào giỏ hàng** và **Mua ngay** ở cạnh dưới màn hình *Chi tiết sản phẩm* để người dùng thấy ngay mà không cần cuộn trang.
     - Làm nổi bật khu vực **Chọn kích cỡ (S, M, L, XL)** ngay dưới phần giá và nhãn ưu đãi Hội viên Vàng 15%.
   - **Minh chứng Trước – Sau (Before & After):**

<img width="488" height="912" alt="Ảnh chụp màn hình 2026-11-25 201108" src="https://github.com/user-attachments/assets/993f3e25-78ef-4b67-a881-a25ddc5344e8" />
<img width="496" height="920" alt="Ảnh chụp màn hình 2026-11-25 201546" src="https://github.com/user-attachments/assets/a720def1-4469-4cd9-b6b9-57e1a21693fb" />

2. **Xử lý đề xuất ngoài phạm vi (Out-of-Scope):**
   - Người tham gia **P2** đề xuất bổ sung tính năng *"tỉ lệ kèo cá cược"*. Nhóm ghi nhận ý kiến nhưng **từ chối đưa vào sản phẩm** do vi phạm quy định pháp luật Việt Nam và không phù hợp với mục tiêu cung cấp thông tin chính thống, lành mạnh của ứng dụng CLB Hoàng Anh Gia Lai.