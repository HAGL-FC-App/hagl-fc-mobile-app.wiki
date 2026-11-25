# Assignment 2 - Product Design, Prototyping, and Validation: App HAGL FC

> **Các đường dẫn nộp bài công khai (Public Deliverables):**
> * **Figma Design & Design System:** [HAGL-APP Figma File](https://www.figma.com/design/u4QLl9tOMi9ObSxjMcJ0ZH/HAGL-APP?node-id=0-1&p=f)
> * **Figma Interactive Prototype:** [HAGL-APP Interactive Prototype](https://www.figma.com/proto/u4QLl9tOMi9ObSxjMcJ0ZH/HAGL-APP?node-id=0-1&t=xFl90p2Rb0uEZYqD-1)
> * **Behance Case Study:** [HAGL-APP Case study](https://www.behance.net/gallery/259026607/App-HAGL-FC-Mobile-UIUX-Design-Case-Study)
> * **Product Landing Page:** [HAGL-APP Landing Page](https://hagl-fc-app.github.io/hagl-fc-landing/)
> * **Báo cáo Kiểm thử Khả dụng:** [Usability Testing & Design Iteration](https://github.com/HAGL-FC-App/hagl-fc-mobile-app/wiki/Usability-Testing-and-Design-Iteration)

---

## 3.1. Product Refinement and MVP Alignment

### 1. Rà soát Problem Statement, Target Users và Unique Value Proposition (UVP)
Sau khi rà soát lại định hướng từ Assignment 1 và phản hồi thực tế, nhóm giữ vững bài toán cốt lõi đồng thời làm rõ hơn giá trị khác biệt cho giai đoạn thiết kế giao diện:

* **Problem Statement:** Thông tin về CLB Hoàng Anh Gia Lai (tin tức, lịch thi đấu, kết quả, đội hình và sản phẩm chính hãng) hiện phân tán trên nhiều nền tảng riêng lẻ (Facebook, VPF, báo thể thao, kênh bán lẻ), khiến CĐV tốn thời gian chuyển đổi qua lại và khó kiểm chứng tính chính thức của thông tin.
* **Target Users:** Cổ động viên HAGL và người theo dõi bóng đá Việt Nam có nhu cầu cập nhật tin tức chính thống, theo dõi diễn biến/đội hình thi đấu trước–trong–sau trận, tra cứu hồ sơ cầu thủ và mua sắm vật phẩm CLB.
* **Unique Value Proposition (UVP):** Một nền tảng di động tập trung duy nhất mang bản sắc phố Núi Pleiku, hợp nhất tin tức chính thức, dữ liệu trận đấu có cấu trúc, hồ sơ cầu thủ và cửa hàng vật phẩm HAGL trong trải nghiệm liền mạch, hỗ trợ đọc dữ liệu ngay cả khi sóng mạng yếu tại khán đài.

### 2. Phạm vi MVP đã tinh chỉnh (Refined MVP Scope)
Phạm vi MVP của **Mobile App (dành cho CĐV)** được đồng bộ 100% với 5 tab điều hướng chính trên giao diện Figma:
1. **Trang chủ (Home):** Hiển thị khoảnh khắc/Stories CLB, tỷ số trận gần nhất, banner đặc quyền Hội viên và tin tức nổi bật có nguồn rõ ràng.
2. **Trận đấu (Matches):** Danh sách trận đấu theo bộ lọc (*Tất cả, Trực tiếp, Sắp diễn ra, Đã kết thúc*), màn hình chi tiết trước trận (đếm ngược, địa điểm, phong độ & đối đầu, đội hình dự kiến) và sau trận (tỷ số, cầu thủ ghi bàn, đội hình ra sân, dự bị, thống kê trận đấu, bình chọn MVP).
3. **Cửa hàng (HAGL Store):** Tìm kiếm/lọc danh mục áo đấu và phụ kiện, xem chi tiết sản phẩm (giá, ưu đãi Hội viên Vàng -15%, chọn kích cỡ S/M/L/XL, tình trạng tồn kho), quản lý Giỏ hàng (tính tự động chiết khấu & Freeship từ 500k), Xác nhận đơn hàng và Đặt hàng thành công.
4. **Đội tuyển (Squad & Players):** Tìm kiếm theo tên/số áo, lọc theo vị trí (*Thủ môn, Hậu vệ, Tiền vệ, Tiền đạo*), xem Hồ sơ cầu thủ chi tiết (thống kê V-League 2024/25, thông tin cá nhân, tiểu sử, bình chọn MVP) và danh sách Ban huấn luyện.
5. **Tài khoản (Account):** Hiển thị Thẻ Hội viên điện tử, quản lý đơn hàng, danh sách yêu thích, chỉnh sửa hồ sơ cá nhân và cài đặt ứng dụng.

### 3. Phạm vi mở rộng ngoài MVP (Out-of-Scope / Future Scope)
Để đảm bảo tính khả thi khi lập trình ở Assignment 3 nhưng vẫn thể hiện đầy đủ tầm nhìn sản phẩm, các hạng mục sau được xếp vào **giai đoạn mở rộng (Phase 2)** và không thuộc phạm vi triển khai MVP:
* **Tính năng Mua vé & Ví vé điện tử:** Các nút điểm chạm (*Mua vé ngay*, *Mua vé xem trận đấu*, thẻ *Vé điện tử*) được giữ lại trên giao diện để minh họa định hướng mở rộng hệ sinh thái sân Pleiku trong tương lai; luồng đặt chỗ khán đài và xuất mã QR vé thật sẽ được hoàn thiện ở giai đoạn sau, không thuộc MVP hiện tại.
* **Cổng quản trị Web (HAGL FC Portal):** Bộ giao diện Desktop Admin (Dashboard quản trị, nhập liệu Live trận đấu, quản lý hồ sơ VPF, kho hàng Merchandising, phân quyền RBAC & Audit Logs) là phân hệ Back-office mở rộng dành cho quản trị viên CLB, tách biệt hoàn toàn với phạm vi Mobile App dành cho người dùng cuối.

### 4. Tổng hợp và giải trình các thay đổi lớn so với Assignment 1

| Hạng mục | Assignment 1 | Cập nhật ở Assignment 2 | Lý do thay đổi (Justification) |
| :--- | :--- | :--- | :--- |
| **Thanh toán & Lỗi giao dịch** | Loại bỏ hoàn toàn cổng thanh toán; chỉ nhập thông tin giao nhận. | Bổ sung màn hình chọn phương thức thanh toán (COD, VietQR, MoMo/ZaloPay) và màn hình **Thanh toán thất bại** (có mã lỗi, nút thử lại/đổi phương thức). | Hoàn thiện trải nghiệm thương mại điện tử sát thực tế và đáp ứng yêu cầu thiết kế kịch bản lỗi/khôi phục (Error & Recovery States) của Assignment 2. Vẫn giữ ở mức **mô phỏng UI**, chưa tích hợp API thanh toán thật ở MVP. |
| **Tiện ích trận đấu & Hội viên** | Chưa đề cập thẻ Hội viên, nhắc lịch trận và bình chọn MVP. | Bổ sung Thẻ Hội viên Vàng (giảm 15%), nút **Đặt nhắc nhở** trận đấu và **Bình chọn MVP**. | Tăng lý do quay lại ứng dụng (retention) cho CĐV trung thành và tận dụng thế mạnh thiết bị di động. Các nút tương tác hiện ở mức mô phỏng trạng thái UI. |
| **Mua vé & Ví vé điện tử** | Không đề cập trong MVP. | Hiển thị điểm chạm UI trên Trang chủ, Trận đấu và Tài khoản. | Giữ định hướng mở rộng (Future Scope / Phase 2) cho hệ sinh thái SVĐ Pleiku; không nằm trong phạm vi lập trình MVP để tránh phình khối lượng Assignment 3. |
| **Xử lý trạng thái hệ thống** | Chỉ nêu rủi ro mất mạng ở mức khái quát. | Thiết kế hoàn chỉnh ma trận 12 trạng thái hệ thống (**System States S01–S12**). | Đáp ứng bối cảnh sử dụng thực tế trên điện thoại (như sóng yếu tại SVĐ Pleiku cần chế độ Offline/Cache) và đảm bảo chuẩn trải nghiệm Assignment 2. |
| **Luồng Chi tiết sản phẩm** | Chưa có bản thiết kế giao diện. | Cải tiến ghim cố định thanh **Thêm vào giỏ hàng / Mua ngay** ở cạnh dưới màn hình sau vòng Usability Testing. | Khắc phục trực tiếp điểm nghẽn khiến 2/3 người dùng lúng túng khi thực hiện Tác vụ 3 (Mua áo đấu). |

### 5. Cập nhật User Flows cốt lõi

Các luồng người dùng cốt lõi (Core User Flows) được đồng bộ giữa tài liệu và Figma Interactive Prototype trong một hệ thống điều hướng thống nhất:

```mermaid
flowchart TD
    AppStart(["Mở App HAGL FC<br/>(Thanh điều hướng 5 Tab)"]) --> Nav{"Chọn phân hệ chức năng"}

    Nav -- "Tab Cửa hàng" --> F1_Start
    Nav -- "Tab Trận đấu / Trang chủ" --> F2_Start
    Nav -- "Tab Đội tuyển" --> F3_Start
    Nav -- "Tab Tài khoản" --> F4_Start

    subgraph F1 ["Flow 1: Khám phá & Mua sắm tại HAGL Store"]
        direction TB
        F1_Start(["Mở danh sách sản phẩm"]) --> F1_Search{"Tìm kiếm / Lọc danh mục?"}
        F1_Search -- "Có" --> F1_Filter["Nhập từ khóa / chọn danh mục"]
        F1_Filter --> F1_Detail["Mở Chi tiết sản phẩm<br/>(Giá, ưu đãi -15%, mô tả)"]
        F1_Search -- "Không" --> F1_Detail
        F1_Detail --> F1_Size["Chọn size (S, M, L, XL)<br/>& bấm Thêm vào giỏ / Mua ngay"]
        F1_Size --> F1_Cart["Mở Giỏ hàng"]
        F1_Cart --> F1_Check{"Giỏ hàng có sản phẩm?"}
        F1_Check -- "Trống" --> F1_Empty["Hiển thị Empty State<br/>(Giỏ hàng đang trống)"]
        F1_Empty --> F1_Start
        F1_Check -- "Có" --> F1_Discount["Tự động giảm 15% Hội viên<br/>& Freeship đơn từ 500k"]
        F1_Discount --> F1_Checkout["Xác nhận đơn hàng<br/>(Địa chỉ & chọn COD / VietQR / MoMo)"]
        F1_Checkout --> F1_Pay{"Kết quả giao dịch?"}
        F1_Pay -- "Thành công" --> F1_Success(["Đặt hàng thành công<br/>(Hiển thị mã đơn hàng)"])
        F1_Pay -- "Thất bại" --> F1_Fail["Thanh toán thất bại<br/>(Mã lỗi, chưa trừ tiền)"]
        F1_Fail --> F1_Retry{"Thử lại giao dịch?"}
        F1_Retry -- "Có" --> F1_Checkout
        F1_Retry -- "Không" --> F1_EndFail(["Quay lại Giỏ hàng<br/>(Giữ ưu đãi 15 phút)"])
    end

    subgraph F2 ["Flow 2: Theo dõi Trận đấu & Sơ đồ chiến thuật"]
        direction TB
        F2_Start(["Xem danh sách trận đấu"]) --> F2_Filter["Lọc trạng thái<br/>(Tất cả / LIVE / Sắp diễn ra / Đã kết thúc)"]
        F2_Filter --> F2_Select["Chọn một trận đấu cụ thể"]
        F2_Select --> F2_Load["Hiển thị Skeleton Loading"]
        F2_Load --> F2_Net{"Kết nối mạng ổn định?"}
        F2_Net -- "Mất mạng / Lỗi" --> F2_Off["Chế độ ngoại tuyến (Offline)<br/>Cảnh báo mất kết nối"]
        F2_Off --> F2_OffAct{"Hành động?"}
        F2_OffAct -- "Thử lại" --> F2_Load
        F2_OffAct -- "Xem bản lưu tạm" --> F2_Cache(["Xem dữ liệu bộ nhớ đệm (Cache)"])
        F2_Net -- "Ổn định" --> F2_State{"Trạng thái trận đấu?"}
        F2_State -- "Sắp diễn ra" --> F2_Pre["Xem đếm ngược, SVĐ Pleiku,<br/>phong độ & đội hình dự kiến 4-3-3"]
        F2_Pre --> F2_Remind(["Bấm Đặt nhắc nhở trận đấu"])
        F2_State -- "Đang đá / Đã kết thúc" --> F2_Post["Xem tỷ số, người ghi bàn,<br/>đội hình 4-3-3, dự bị & thống kê"]
        F2_Post --> F2_MVP(["Bình chọn Cầu thủ xuất sắc nhất (MVP)"])
    end

    subgraph F3 ["Flow 3: Tra cứu Đội tuyển & Hồ sơ cầu thủ"]
        direction TB
        F3_Start(["Xem danh sách Đội tuyển"]) --> F3_Browse{"Tìm kiếm / Lọc vị trí?"}
        F3_Browse -- "Có" --> F3_Filter["Tìm tên/số áo hoặc lọc vị trí<br/>(Thủ môn / Hậu vệ / Tiền vệ / Tiền đạo)"]
        F3_Filter --> F3_Target{"Chọn đối tượng?"}
        F3_Browse -- "Không" --> F3_Target
        F3_Target -- "Ban huấn luyện" --> F3_Coach(["Xem hồ sơ HLV Vũ Tiến Thành & Trợ lý"])
        F3_Target -- "Cầu thủ" --> F3_Prof["Mở Hồ sơ cầu thủ<br/>(Thống kê V-League 2024/25, tiểu sử)"]
        F3_Prof --> F3_Act{"Tương tác trên hồ sơ?"}
        F3_Act -- "Bình chọn MVP" --> F3_Vote(["Ghi nhận bình chọn MVP tuần"])
        F3_Act -- "Theo dõi" --> F3_Follow(["Cập nhật trạng thái Đang theo dõi"])
    end

    subgraph F4 ["Flow 4: Quản lý Tài khoản & Hồ sơ cá nhân"]
        direction TB
        F4_Start(["Xem Thẻ Hội viên Vàng<br/>& Quản lý hoạt động"]) --> F4_Act{"Chọn chức năng?"}
        F4_Act -- "Đơn hàng / Yêu thích / Nhắc lịch" --> F4_List(["Xem danh sách lịch sử tương ứng"])
        F4_Act -- "Cài đặt ứng dụng" --> F4_Set(["Tùy chỉnh thông báo, ngôn ngữ, bảo mật"])
        F4_Act -- "Chỉnh sửa hồ sơ" --> F4_Edit["Mở form Chỉnh sửa hồ sơ<br/>(Họ tên, SĐT, Email, Địa chỉ)"]
        F4_Edit --> F4_Val{"Kiểm tra dữ liệu<br/>(Inline Validation)?"}
        F4_Val -- "Không hợp lệ" --> F4_Err["Báo lỗi tại chỗ & khóa nút Lưu (Disabled)"]
        F4_Err --> F4_Edit
        F4_Val -- "Hợp lệ" --> F4_Save["Bấm Lưu thay đổi"]
        F4_Save --> F4_Toast(["Hiển thị Toast cập nhật thành công"])
    end
```
## 3.2 & 3.3. Mobile UI/UX Design, Interaction States & Design System

* **Thiết kế hướng thiết bị di động (Mobile-First):** Bố cục 1 cột tối ưu thao tác một tay với thanh điều hướng đáy 5 tab cố định, vùng chạm nút bấm lớn, ưu tiên hiển thị thông tin quan trọng phía trên màn hình (như tỷ số, giá bán, thanh mua hàng ghim cố định) và sử dụng dữ liệu thực tế mùa giải LPBank V.League 1 2024/25.
* **Hệ thống trạng thái tương tác (Interaction States S01–S12):** Đầy đủ các trạng thái thành công và ngoại lệ gồm: *Skeleton Shimmer Loading* (S01–S02), *Empty States* cho giỏ hàng trống và lịch đấu trống (S03), *Offline Mode / Bộ nhớ đệm* khi sóng yếu tại sân Pleiku (S04), *Lỗi thanh toán & Lỗi máy chủ* (S05, S10, S11), *Form Validation & Disabled States* kiểm tra dữ liệu tức thì (S06, S09), *Feedback Toasts* (S07) và *Confirmation Dialogs* xác nhận thao tác xóa/hủy/chưa lưu (S08, S12).
* **Design System trên Figma:** Xây dựng đồng bộ bảng màu nhận diện HAGL (vàng hoàng kim chủ đạo, đỏ nhấn, nền sáng trung tính độ tương phản cao), hệ thống Typography phân cấp rõ ràng, bộ icon thống nhất và các thành phần tái sử dụng (Components, Variants, Auto Layout).

---

## 3.4. Interactive Prototype

* **Link trải nghiệm trực tiếp:** [Figma Interactive Prototype - App HAGL FC](https://www.figma.com/proto/u4QLl9tOMi9ObSxjMcJ0ZH/HAGL-APP?node-id=0-1&t=xFl90p2Rb0uEZYqD-1)
* **Phạm vi mô phỏng:** Bao phủ toàn bộ luồng điều hướng 5 tab chính, luồng xem chi tiết trận đấu, tra cứu cầu thủ, luồng mua sắm đầy đủ (từ danh mục → chi tiết sản phẩm → giỏ hàng → xác nhận đơn hàng → đặt hàng thành công).

---

## 3.5. Usability Testing and Design Iteration

Báo cáo chi tiết quá trình kiểm thử với 03 người tham gia ngoài nhóm (P1, P2, P3), bảng tổng hợp dữ liệu khảo sát và hình ảnh đối chiếu **Trước – Sau (Before – After)** được trình bày riêng tại trang Wiki:
👉 **[Xem chi tiết báo cáo Usability Testing & Design Iteration](https://github.com/HAGL-FC-App/hagl-fc-mobile-app/wiki/Usability-Testing-and-Design-Iteration)**

**Tóm tắt kết quả chính:**
* **Tỷ lệ hoàn thành tác vụ:** 100% (12/12 lượt); điểm dễ sử dụng trung bình **4.67/5.0**; 100% đánh giá cỡ chữ và độ tương phản rất rõ ràng.
* **Cải tiến đã thực hiện:** Từ phát hiện 2/3 người tham gia (P2, P3) lúng túng ở bước *Mua áo đấu* (Tác vụ 3), nhóm đã ghim cố định thanh **Thêm vào giỏ hàng** và **Mua ngay** ngay cạnh dưới màn hình *Chi tiết sản phẩm* để loại bỏ thao tác cuộn tìm nút.

---

## 6. Generative AI Disclosure (Khai báo sử dụng AI)

Tuân thủ quy định về liêm chính học thuật của môn học (Mục 6), nhóm công khai mức độ sử dụng công cụ Generative AI trong Assignment 2:
* **Công cụ sử dụng:** Gemini.
* **Mục đích hỗ trợ:** Hỗ trợ gợi ý cấu trúc nội dung mẫu thực tế (tin tức, mô tả sản phẩm), xây dựng kịch bản khảo sát Usability Testing (Google Forms script), rà soát độ nhất quán giữa tài liệu Assignment 1 với giao diện Figma và chuẩn hóa trình bày tài liệu Wiki.
* **Trách nhiệm của nhóm:** Toàn bộ quyết định sản phẩm, cấu trúc màn hình, nối luồng Interactive Prototype trên Figma, quá trình tổ chức kiểm thử người dùng thực tế và chỉnh sửa thiết kế đều do các thành viên trong nhóm trực tiếp thực hiện, kiểm tra và chịu trách nhiệm.