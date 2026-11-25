# Assignment 1 - Product Discovery & Foundation: App HAGL FC

> **Project Entry Point & Links:**
> - **GitHub Organization:** [HAGL-FC-App](https://github.com/HAGL-FC-App)
> - **GitHub Repository:** *https://github.com/HAGL-FC-App/hagl-fc-mobile-app.git*
> - **GitHub Project (Kanban Board):** *https://github.com/orgs/HAGL-FC-App/projects/1*
> - **Research Evidence (Google Forms):** *https://docs.google.com/spreadsheets/d/1r8Taqau0bBY6cSnM0UTZ45iC8d7xlHIvWotZf5w5B6w/edit?usp=sharing*

> **Tài liệu theo giai đoạn:**
> * **Assignment 1:** Trang hiện tại (Product Discovery & Foundation)
> * **Assignment 2:** [Product Design, Prototyping, and Validation](https://github.com/HAGL-FC-App/hagl-fc-mobile-app/wiki/Assignment-2-%E2%80%90-Product-Design,-Prototyping,-and-Validation:-App-HAGL-FC)
> * **Usability Testing:** [Usability Testing & Design Iteration](https://github.com/HAGL-FC-App/hagl-fc-mobile-app/wiki/Usability-Testing-and-Design-Iteration)

---

## 2.1. Project Direction

### 2.1.1. Project Overview
App HAGL FC là dự án phát triển ứng dụng di động dành riêng cho Câu lạc bộ bóng đá Hoàng Anh Gia Lai (HAGL) và cộng đồng người hâm mộ của câu lạc bộ. Ứng dụng hướng đến việc tập trung hóa thông tin chính thức về đội bóng, cung cấp dữ liệu trận đấu, giới thiệu đội hình và thành viên, đồng thời tạo kênh tiếp cận các sản phẩm mang thương hiệu HAGL.

Thay vì để người hâm mộ phải theo dõi nhiều kênh riêng biệt để tìm kiếm từng loại thông tin, App HAGL FC định hướng xây dựng một nền tảng thống nhất, trong đó thông tin được quản lý và cung cấp bởi câu lạc bộ hoặc bộ phận được câu lạc bộ ủy quyền.

Sản phẩm được định hướng theo năm khu vực chức năng chính:
1. **Trang chủ:** Hiển thị tỷ số trận đấu gần nhất, tin tức nổi bật và các thông tin đáng chú ý về HAGL.
2. **Trận đấu và thống kê:** Tổng hợp kết quả các trận đấu. Khi lựa chọn một trận, người dùng có thể xem tỷ số, cầu thủ ghi bàn, đội hình và thông tin trước, trong, sau trận đấu.
3. **Cửa hàng:** Giới thiệu và hỗ trợ người hâm mộ tiếp cận các sản phẩm, vật phẩm lưu niệm liên quan đến HAGL.
4. **Đội hình và thành viên:** Cung cấp thông tin về các cầu thủ và thành viên của đội bóng.
5. **Tài khoản cá nhân:** Hỗ trợ quản lý thông tin tài khoản và các thiết lập cá nhân phù hợp với phạm vi sản phẩm.

Định hướng này nhằm tạo ra một điểm truy cập tập trung, kết hợp giữa thông tin đội bóng, dữ liệu thi đấu và các sản phẩm dành cho người hâm mộ.

### 2.1.2. Problem Statement
HAGL có nhiều loại thông tin mà người hâm mộ quan tâm, bao gồm tin tức câu lạc bộ, lịch thi đấu, kết quả, thông tin cầu thủ, đội hình và các sản phẩm liên quan. Những loại thông tin này có thể được cung cấp qua các kênh khác nhau, chẳng hạn như mạng xã hội, website thể thao, cộng đồng người hâm mộ và các kênh bán hàng.

Khi thông tin được phân phối trên nhiều kênh, người hâm mộ có thể phải chuyển đổi giữa các nền tảng để hoàn thành những nhu cầu khác nhau. Chẳng hạn, họ có thể xem tin tức trên mạng xã hội, tìm kết quả trận đấu trên website thể thao và truy cập một kênh khác để tìm hiểu sản phẩm của câu lạc bộ.

Điều này tạo ra cơ hội để xây dựng một nền tảng chuyên biệt, tập trung các thông tin và dịch vụ liên quan đến HAGL trong cùng một ứng dụng. Một nền tảng do câu lạc bộ hoặc bộ phận được ủy quyền quản lý còn có thể tạo điều kiện duy trì tính nhất quán của thông tin, nguồn cung cấp rõ ràng và sự kết nối trực tiếp hơn giữa câu lạc bộ với người hâm mộ.

Vấn đề trọng tâm của dự án: Người hâm mộ HAGL cần một phương thức thuận tiện để tiếp cận thông tin chính thức, theo dõi các trận đấu, tìm hiểu đội hình và tiếp cận sản phẩm của câu lạc bộ. App HAGL FC hướng đến giải quyết nhu cầu này bằng cách tích hợp các nội dung trên vào một nền tảng di động chuyên biệt.

### 2.1.3. Target Users
Đối tượng người dùng chính của App HAGL FC là người hâm mộ Câu lạc bộ bóng đá Hoàng Anh Gia Lai.

Nhóm người dùng mục tiêu bao gồm:
* **CĐV thường xuyên theo dõi đội bóng:** Quan tâm đến tin tức, lịch thi đấu, kết quả và diễn biến các trận đấu của HAGL.
* **CĐV quan tâm đến cầu thủ và đội hình:** Muốn tìm hiểu thông tin về các thành viên, vị trí thi đấu và đội hình của đội bóng.
* **CĐV muốn cập nhật thông tin chính thức:** Ưu tiên thông tin có nguồn cung cấp rõ ràng từ câu lạc bộ hoặc đơn vị được ủy quyền.
* **CĐV quan tâm đến sản phẩm của CLB:** Muốn tìm hiểu áo đấu, vật phẩm lưu niệm và các sản phẩm liên quan đến HAGL.

Các nhóm trên có thể giao nhau ở cùng một người dùng. Việc phân nhóm nhằm xác định những nhu cầu chính mà sản phẩm cần phục vụ, thay vì xem chúng là các đối tượng hoàn toàn tách biệt.

### 2.1.4. Usage Context
App HAGL FC được định hướng phục vụ người hâm mộ trong các tình huống sử dụng sau:
* **Khi muốn cập nhật tin tức:** Người dùng mở trang chủ để xem các thông tin nổi bật về câu lạc bộ.
* **Trước trận đấu:** Người dùng tìm hiểu thông tin liên quan đến trận đấu và đội hình.
* **Trong trận đấu:** Người dùng kiểm tra tỷ số và các thông tin diễn biến được cập nhật từ nguồn dữ liệu của câu lạc bộ hoặc nguồn được phép sử dụng.
* **Sau trận đấu:** Người dùng xem lại kết quả, cầu thủ ghi bàn, đội hình và thông tin tổng kết trận đấu.
* **Khi muốn tìm hiểu đội bóng:** Người dùng truy cập khu vực đội hình và thành viên để xem thông tin về cầu thủ.
* **Khi muốn tìm mua sản phẩm:** Người dùng truy cập cửa hàng để xem các sản phẩm liên quan đến HAGL.
* **Khi sử dụng ứng dụng lâu dài:** Người dùng quản lý tài khoản và các thiết lập cá nhân phù hợp.

Các tình huống này là cơ sở để xác định chức năng và luồng sử dụng chính của ứng dụng.

### 2.1.5. Current Alternatives and Product Opportunity
Người hâm mộ hiện có thể sử dụng nhiều phương thức để tiếp cận thông tin về HAGL:
* Fanpage và các kênh truyền thông của câu lạc bộ.
* Website thể thao và nền tảng cung cấp tỷ số bóng đá.
* Các cộng đồng, nhóm và trang của người hâm mộ.
* Website hoặc kênh bán hàng cung cấp sản phẩm liên quan đến câu lạc bộ.

Những phương thức này có vai trò quan trọng và có thể đáp ứng tốt từng nhu cầu cụ thể. Tuy nhiên, mỗi kênh thường tập trung vào một loại nội dung hoặc hình thức tương tác nhất định.

Cơ hội của App HAGL FC là kết hợp các nhóm chức năng liên quan đến HAGL trong một trải nghiệm thống nhất: từ cập nhật tin tức, tra cứu thông tin trận đấu, tìm hiểu đội hình đến tiếp cận sản phẩm của câu lạc bộ.

Điểm khác biệt dự kiến không chỉ nằm ở việc có thêm một ứng dụng, mà ở việc tổ chức thông tin và dịch vụ xoay quanh một câu lạc bộ cụ thể, với nguồn cung cấp rõ ràng và trải nghiệm được thiết kế riêng cho CĐV HAGL.

### 2.1.6. Project Direction and Scope Change
Ý tưởng ban đầu của nhóm là phát triển ứng dụng dành cho các giải bóng đá chuyên nghiệp tại Việt Nam. Tuy nhiên, phạm vi đó bao gồm nhiều giải đấu và câu lạc bộ, kéo theo sự phức tạp trong việc tổng hợp dữ liệu, duy trì tính nhất quán của thông tin và xác định nhóm người dùng trọng tâm.

Nhóm chuyển hướng sang App HAGL FC để tập trung vào một câu lạc bộ và cộng đồng người hâm mộ cụ thể. Hướng đi này giúp xác định rõ hơn nội dung cần cung cấp, nguồn dữ liệu cần tiếp cận và những chức năng cốt lõi cần triển khai.

Việc thu hẹp phạm vi cũng giúp nhóm tập trung nguồn lực vào một hệ thống có tính liên kết: thông tin câu lạc bộ, thống kê trận đấu, thông tin đội hình, cửa hàng và tài khoản cá nhân.

Với định hướng này, nhóm đặt mục tiêu phát triển một ứng dụng có phạm vi rõ ràng, có thể triển khai trong khuôn khổ môn học và có cơ sở để tiếp tục phát triển nếu nhu cầu người dùng cùng điều kiện vận hành được xác nhận.

---

## 2.2. Mobile Product Rationale

### 2.2.1. Why a Mobile Application?
App HAGL FC được định hướng là ứng dụng di động vì các tác vụ theo dõi đội bóng thường gắn với nhu cầu truy cập thông tin nhanh trên thiết bị cá nhân. Người hâm mộ có thể muốn kiểm tra tỷ số, xem tin tức mới, tra cứu thông tin cầu thủ hoặc tìm hiểu sản phẩm của câu lạc bộ tại nhiều thời điểm khác nhau trong ngày.

Một ứng dụng di động chuyên biệt có thể tổ chức các tác vụ này thành những khu vực chức năng thống nhất, giúp người dùng truy cập trực tiếp đến nội dung liên quan đến HAGL thay vì phải tự tìm kiếm qua nhiều nền tảng.

### 2.2.2. Relevant Mobile Capabilities

**1. Mobility and quick access**
Điện thoại có thể được sử dụng ở nhiều bối cảnh khác nhau, không chỉ tại nhà hoặc nơi làm việc. Điều này phù hợp với các tác vụ ngắn như kiểm tra kết quả, đọc tin tức hoặc xem thông tin trận đấu.

Ứng dụng có thể bố trí năm khu vực chức năng chính ở vị trí dễ tiếp cận, giúp người dùng chuyển đổi giữa trang chủ, trận đấu, cửa hàng, đội hình và tài khoản.

**2. Personal-device usage**
Ứng dụng trên thiết bị cá nhân có thể cung cấp trải nghiệm nhất quán cho người dùng trong những lần truy cập khác nhau. Khu vực tài khoản có thể hỗ trợ quản lý thông tin và thiết lập cá nhân nếu các chức năng đó mang lại giá trị thực tế.

Việc quản lý tài khoản cũng tạo cơ sở cho những khả năng mở rộng trong tương lai, chẳng hạn như lưu tùy chọn hoặc lịch sử hoạt động. Tuy nhiên, nhóm chỉ đưa các khả năng này vào MVP khi chúng cần thiết cho trải nghiệm cốt lõi.

**3. Notifications**
Thông báo đẩy có thể hỗ trợ người hâm mộ nhận biết tin tức hoặc thông tin trận đấu mới mà không phải liên tục mở ứng dụng để kiểm tra.

Đây là khả năng phù hợp với sản phẩm theo dõi một câu lạc bộ, đặc biệt khi người dùng quan tâm đến lịch thi đấu và các sự kiện liên quan đến đội bóng. Việc triển khai thông báo cần dựa trên nguồn dữ liệu ổn định, cơ chế cập nhật phù hợp và khả năng kiểm soát tần suất thông báo.

**4. Integrated information access**
Một ứng dụng di động có thể kết hợp nhiều loại nội dung liên quan đến HAGL trong cùng một cấu trúc điều hướng. Người dùng có thể chuyển từ tin tức trên trang chủ sang thông tin trận đấu, đội hình hoặc cửa hàng mà không phải tự tìm lại từng kênh.

Khả năng này hỗ trợ trực tiếp định hướng sản phẩm là một điểm truy cập tập trung dành riêng cho người hâm mộ HAGL.

### 2.2.3. Mobile Constraints
Bên cạnh các lợi thế, nhóm cần xem xét những giới hạn sau:
* **Nguồn dữ liệu và khả năng cập nhật:** Thông tin trận đấu, cầu thủ và tin tức cần có nguồn cung cấp đáng tin cậy. Nếu chưa có quyền truy cập dữ liệu hoặc cơ chế cập nhật ổn định, nhóm không thể cam kết mọi thông tin đều được cập nhật theo thời gian thực.
* **Kết nối mạng:** Các nội dung mới, tỷ số và thông tin cửa hàng cần kết nối mạng để cập nhật. Dữ liệu đã tải trước có thể không phản ánh trạng thái mới nhất.
* **Không gian hiển thị:** Màn hình điện thoại có giới hạn về diện tích, vì vậy nội dung cần được tổ chức rõ ràng và ưu tiên thông tin quan trọng.
* **Hiệu năng và khả năng tương thích:** Ứng dụng cần hoạt động ổn định trên các thiết bị mục tiêu trong phạm vi kiểm thử của nhóm.
* **Quyền sử dụng nội dung:** Logo, hình ảnh cầu thủ, nội dung tin tức, dữ liệu trận đấu và hình ảnh sản phẩm cần được sử dụng phù hợp với quyền và điều kiện của nguồn cung cấp.
* **Vận hành cửa hàng:** Nếu cửa hàng hỗ trợ đặt hàng thực tế, nhóm cần xem xét quy trình quản lý sản phẩm, tồn kho, thanh toán, giao hàng và hỗ trợ khách hàng. Những yêu cầu này có thể vượt quá phạm vi một MVP học phần nếu không có sự hỗ trợ từ câu lạc bộ.

Các giới hạn trên sẽ được dùng để quyết định tính năng nào có thể triển khai thực tế và tính năng nào cần được thu gọn hoặc mô phỏng trong phiên bản học phần.

### 2.2.4. Alternative Platforms

**Website**
Website phù hợp với việc đọc nội dung dài, tra cứu thông tin và truy cập trên nhiều loại thiết bị. Đây cũng là lựa chọn hợp lý nếu người dùng chủ yếu cần xem thông tin mà không cần các tương tác thường xuyên trên điện thoại.

Tuy nhiên, một ứng dụng di động chuyên biệt có thể cung cấp cách điều hướng tập trung cho các tác vụ thường gặp của CĐV HAGL và hỗ trợ thông báo trên thiết bị khi cần thiết.

**Social media**
Mạng xã hội có lợi thế về khả năng phân phối nội dung, chia sẻ và tương tác với cộng đồng. Đây vẫn là một kênh quan trọng đối với người hâm mộ.

App HAGL FC không nhất thiết phải thay thế mạng xã hội. Thay vào đó, ứng dụng hướng đến việc tổ chức các thông tin và dịch vụ chuyên biệt của câu lạc bộ, trong khi mạng xã hội có thể tiếp tục đóng vai trò truyền thông và thu hút người dùng.

**General football applications**
Các ứng dụng bóng đá có thể cung cấp tỷ số, lịch thi đấu và thống kê của nhiều đội bóng. Tuy nhiên, App HAGL FC hướng đến phạm vi chuyên biệt hơn, kết hợp thông tin đội bóng với hồ sơ thành viên và cửa hàng sản phẩm liên quan đến HAGL.

Lợi thế này chỉ có ý nghĩa khi nội dung chuyên biệt và trải nghiệm tích hợp tạo ra giá trị bổ sung so với các ứng dụng hiện có.

### 2.2.5. Conclusion
Nền tảng di động phù hợp với định hướng App HAGL FC vì sản phẩm hướng đến các tác vụ truy cập thông tin nhanh, theo dõi trận đấu và chuyển đổi giữa nhiều nhóm nội dung liên quan đến cùng một câu lạc bộ.

Ứng dụng di động cũng tạo điều kiện tích hợp thông báo và các thiết lập cá nhân khi có nhu cầu phù hợp. So với website hoặc mạng xã hội, giá trị dự kiến của ứng dụng nằm ở cấu trúc chức năng chuyên biệt và trải nghiệm thống nhất dành cho CĐV HAGL.

Để bảo đảm tính khả thi, nhóm sẽ ưu tiên những chức năng có thể triển khai với nguồn dữ liệu và nguồn lực hiện có. Các tính năng yêu cầu cập nhật thời gian thực, xử lý đơn hàng hoặc vận hành thương mại đầy đủ sẽ được đánh giá riêng về mức độ cần thiết và khả năng thực hiện.

---

## 2.3. Critical Assumptions

### 2.3.1. Overview
App HAGL FC có định hướng sản phẩm rõ ràng: tập trung thông tin chính thức của HAGL, hỗ trợ theo dõi trận đấu, cung cấp thông tin đội hình và tạo kênh tiếp cận sản phẩm của câu lạc bộ.

Để chuyển định hướng này thành một sản phẩm có giá trị và khả thi, nhóm cần xác định những giả định có ảnh hưởng lớn nhất đến các quyết định phát triển. Các giả định được chia thành hai nhóm chính: giả định về nhu cầu người dùng và giả định về khả năng triển khai, vận hành.

### 2.3.2. Critical Assumptions

**A1. CĐV HAGL có nhu cầu tiếp cận thông tin tập trung**
* **Giả định:** Người hâm mộ HAGL có nhu cầu thường xuyên tìm kiếm thông tin về câu lạc bộ và sẽ hưởng lợi từ việc tập trung tin tức, thông tin trận đấu, đội hình và các nội dung liên quan trong cùng một ứng dụng.
* **Tầm quan trọng:** Đây là cơ sở cho giá trị cốt lõi của sản phẩm. Nếu người dùng không gặp khó khăn khi tìm kiếm thông tin hoặc không thấy lợi ích từ việc tích hợp, giá trị của một ứng dụng riêng sẽ giảm.
* **Cần kiểm chứng:** Các nguồn người dùng đang sử dụng, tần suất tìm kiếm thông tin, những bất tiện gặp phải và loại nội dung được quan tâm nhiều nhất.
* **Quyết định có thể thay đổi:** Giữ định hướng tích hợp nhiều nhóm thông tin, ưu tiên một nhóm thông tin cụ thể hoặc điều chỉnh cấu trúc sản phẩm.

**A2. Thống kê trận đấu và thông tin đội hình tạo ra giá trị đáng kể**
* **Giả định:** CĐV HAGL có nhu cầu tra cứu lại kết quả, cầu thủ ghi bàn, đội hình và thông tin trước, trong, sau trận đấu trên một nền tảng chuyên biệt.
* **Tầm quan trọng:** Nhóm chức năng trận đấu là một phần trọng tâm của ứng dụng và có thể tạo lý do để người hâm mộ quay lại sử dụng.
* **Cần kiểm chứng:** Loại thông tin người dùng thường tìm kiếm, thời điểm tìm kiếm và các giải pháp hiện tại họ sử dụng để xem lại trận đấu.
* **Quyết định có thể thay đổi:** Xác định những dữ liệu trận đấu bắt buộc phải có trong MVP và những dữ liệu có thể bổ sung ở giai đoạn sau.

**A3. Cửa hàng sản phẩm HAGL đáp ứng một nhu cầu riêng của người hâm mộ**
* **Giả định:** Một bộ phận CĐV HAGL muốn tìm hiểu hoặc mua sản phẩm liên quan đến câu lạc bộ và có thể hưởng lợi từ việc tiếp cận cửa hàng ngay trong ứng dụng.
* **Tầm quan trọng:** Cửa hàng mở rộng giá trị của ứng dụng từ theo dõi thông tin sang tiếp cận sản phẩm của câu lạc bộ, nhưng cũng làm tăng độ phức tạp triển khai.
* **Cần kiểm chứng:** Những sản phẩm người hâm mộ quan tâm, cách họ tìm mua hiện nay và mức độ thuận tiện của các kênh bán hàng hiện có.
* **Quyết định có thể thay đổi:** Giữ chức năng cửa hàng trong MVP ở mức giới thiệu sản phẩm và liên kết mua hàng, hoặc xem xét quy trình mua hàng đầy đủ nếu nguồn lực và điều kiện vận hành cho phép.

**A4. Nguồn dữ liệu chính thức có thể được tiếp cận và cập nhật**
* **Giả định:** Câu lạc bộ HAGL hoặc bộ phận được ủy quyền có thể cung cấp, quản lý hoặc cho phép sử dụng những dữ liệu cần thiết cho ứng dụng.
* **Tầm quan trọng:** Đây là điều kiện quan trọng để bảo đảm tính nhất quán, độ tin cậy và khả năng cập nhật của thông tin. Nếu không có nguồn dữ liệu phù hợp, các chức năng tin tức, thống kê trận đấu và đội hình sẽ khó vận hành như định hướng.
* **Cần kiểm chứng:** Nguồn dữ liệu sẵn có, quyền sử dụng nội dung, tần suất cập nhật, định dạng dữ liệu và khả năng phối hợp với đơn vị quản lý thông tin.
* **Quyết định có thể thay đổi:** Chốt phương án dữ liệu chính thức, thu hẹp nội dung cần cập nhật, dùng dữ liệu mẫu cho prototype hoặc điều chỉnh các tính năng phụ thuộc vào nguồn dữ liệu chưa sẵn sàng.

**A5. Việc tích hợp thông tin và dịch vụ trong một ứng dụng mang lại lợi thế so với các kênh hiện có**
* **Giả định:** Người hâm mộ đánh giá cao việc truy cập thông tin đội bóng, thống kê trận đấu, đội hình và cửa hàng thông qua một ứng dụng chuyên biệt thay vì sử dụng nhiều kênh riêng lẻ.
* **Tầm quan trọng:** Đây là cơ sở để phân biệt App HAGL FC với các website thể thao, mạng xã hội và ứng dụng tỷ số bóng đá.
* **Cần kiểm chứng:** Những chức năng các kênh hiện tại đã đáp ứng tốt, khoảng trống còn lại và mức độ hữu ích của trải nghiệm tích hợp.
* **Quyết định có thể thay đổi:** Xác định lợi thế cạnh tranh cụ thể và loại bỏ những chức năng không tạo ra giá trị bổ sung.

**A6. MVP có thể triển khai trong phạm vi thời gian và nguồn lực môn học**
* **Giả định:** Nhóm có thể xây dựng phiên bản đầu tiên với các chức năng trọng tâm mà không cần triển khai đầy đủ hệ thống quản trị nội dung, dữ liệu trực tiếp và thương mại điện tử phức tạp.
* **Tầm quan trọng:** Một sản phẩm có nhiều chức năng nhưng không thể hoàn thành, kiểm thử và trình diễn sẽ không đáp ứng mục tiêu của môn học.
* **Cần kiểm chứng:** Khối lượng phát triển, năng lực nhóm, khả năng tích hợp dữ liệu và độ phức tạp của từng chức năng.
* **Quyết định có thể thay đổi:** Phân chia chức năng thành MVP và các giai đoạn mở rộng, đồng thời xác định rõ những phần cần mô phỏng hoặc sử dụng dữ liệu mẫu.

### 2.3.3. First Assumption to Investigate
Nhóm lựa chọn **A1 – CĐV HAGL có nhu cầu tiếp cận thông tin tập trung** làm giả định quan trọng nhất cần nghiên cứu trước.

Giả định này được ưu tiên vì nó liên quan trực tiếp đến giá trị cốt lõi của App HAGL FC. Nếu người hâm mộ thực sự cần một nơi tập trung để theo dõi đội bóng, nhóm có cơ sở để tiếp tục xác định nội dung và trải nghiệm quan trọng nhất. Ngược lại, nếu nhu cầu tập trung thông tin không rõ ràng, nhóm cần xem xét liệu nên ưu tiên một nhu cầu cụ thể hơn, chẳng hạn tra cứu thống kê trận đấu hoặc tiếp cận sản phẩm của câu lạc bộ.

Nhóm dự kiến kiểm chứng giả định bằng khảo sát CĐV HAGL và phân tích các giải pháp hiện có. Nội dung nghiên cứu sẽ tập trung vào:
* Người hâm mộ thường tìm kiếm những loại thông tin nào về HAGL.
* Họ đang sử dụng những kênh nào cho từng loại thông tin.
* Họ có phải chuyển đổi giữa nhiều kênh để hoàn thành nhu cầu hay không.
* Những bất tiện cụ thể đã xuất hiện trong quá trình theo dõi đội bóng.
* Nhóm thông tin hoặc dịch vụ nào người dùng cho rằng cần được ưu tiên.

Nhóm sẽ chú trọng các ví dụ về hành vi thực tế trong quá khứ thay vì chỉ hỏi người dùng có thích ý tưởng ứng dụng hay không. Các câu trả lời thể hiện mong muốn sử dụng trong tương lai sẽ được ghi nhận riêng, không xem là bằng chứng tương đương với hành vi thực tế.

### 2.3.4. Preliminary Decision Criteria
Sau khi thu thập bằng chứng, nhóm sẽ đánh giá giả định A1 theo các hướng sau:
* **Keep:** Bằng chứng cho thấy người hâm mộ có nhu cầu theo dõi nhiều loại thông tin về HAGL, thường sử dụng nhiều kênh hoặc gặp bất tiện đáng kể khi tìm kiếm. Nhóm tiếp tục định hướng nền tảng tập trung và xác định các nội dung quan trọng nhất.
* **Revise:** Nhu cầu tồn tại nhưng chủ yếu tập trung vào một nhóm nội dung cụ thể. Nhóm giữ định hướng phục vụ CĐV HAGL nhưng thu hẹp giá trị cốt lõi của MVP, chẳng hạn ưu tiên thông tin trận đấu và đội hình.
* **Reject:** Bằng chứng đáng tin cậy cho thấy nhu cầu tích hợp không tạo ra giá trị đáng kể so với các kênh hiện có. Nhóm cần xem xét lại định hướng ứng dụng tổng hợp và tìm một vấn đề cụ thể hơn.
* **Investigate further:** Dữ liệu thu thập chưa đủ đại diện cho CĐV HAGL, kết quả mâu thuẫn hoặc chưa làm rõ mức độ ảnh hưởng của vấn đề. Nhóm tiếp tục nghiên cứu trước khi đưa ra quyết định.

Bên cạnh nhu cầu người dùng, nhóm sẽ kiểm tra riêng A4 về khả năng tiếp cận dữ liệu chính thức và A6 về tính khả thi. Đây là các điều kiện quan trọng để chuyển từ định hướng sản phẩm sang kế hoạch triển khai thực tế.

### 2.3.5. Expected Outcome
Kết quả nghiên cứu sẽ giúp nhóm xác định những chức năng có giá trị nhất đối với CĐV HAGL, các lợi thế thực tế so với giải pháp hiện có và những điều kiện cần thiết để triển khai sản phẩm.

Các kết luận sẽ được dùng để hoàn thiện MVP, xác định thứ tự ưu tiên tính năng và lập kế hoạch phát triển phù hợp với thời gian của môn học.

Như vậy, nhóm không chỉ xác định App HAGL FC là hướng sản phẩm dự kiến, mà còn xây dựng cơ sở để giải thích vì sao hướng đi này đáng thực hiện, cần tập trung vào giá trị nào và phải giải quyết những điều kiện nào để sản phẩm có thể hoạt động thực tế.

---

## 2.4. Evidence Plan

### 2.4.1. Overview
Dựa trên các Critical Assumptions ở phần 2.3, nhóm lựa chọn A1 – CĐV HAGL có nhu cầu tiếp cận thông tin tập trung làm giả định ưu tiên kiểm chứng.

App HAGL FC được định hướng tích hợp tin tức, lịch thi đấu, kết quả, đội hình và các nội dung liên quan trong một nền tảng. Tuy nhiên, giá trị của giải pháp phụ thuộc vào việc người hâm mộ có thực sự gặp khó khăn với các kênh hiện tại và cần một phương thức tiếp cận thuận tiện hơn hay không.

Evidence Plan được xây dựng nhằm kiểm chứng nhu cầu này, xác định những vấn đề quan trọng và cung cấp cơ sở lựa chọn phạm vi MVP.

### 2.4.2. Selected Critical Assumption
**A1. CĐV HAGL có nhu cầu tiếp cận thông tin tập trung**

Giả định: Người hâm mộ HAGL thường xuyên tìm kiếm nhiều loại thông tin về câu lạc bộ và có thể hưởng lợi từ việc tích hợp các nội dung này trong cùng một ứng dụng.

Đây là giả định ảnh hưởng trực tiếp đến giá trị cốt lõi của App HAGL FC. Nếu các nền tảng hiện tại đã đáp ứng tốt nhu cầu, nhóm cần xem xét lại giá trị bổ sung của sản phẩm.

Các nội dung cần kiểm chứng gồm:
* Tần suất theo dõi và những loại thông tin được quan tâm.
* Nguồn thông tin thường sử dụng và thời điểm tìm kiếm.
* Khó khăn khi tìm kiếm, kiểm chứng hoặc cập nhật thông tin.
* Mức độ bất tiện khi sử dụng nhiều nền tảng.
* Những nội dung cần ưu tiên trong một ứng dụng tập trung.

Ngoài A1, nhóm ghi nhận A4 về khả năng tiếp cận dữ liệu chính thức và A6 về tính khả thi của MVP. Hai giả định này cần được đánh giá riêng về nguồn dữ liệu và kỹ thuật.

### 2.4.3. Existing Evidence and Uncertainties
Thông tin HAGL hiện có thể được tiếp cận qua website, mạng xã hội, nền tảng thể thao và cộng đồng người hâm mộ. Tuy nhiên, sự phân tán nguồn thông tin chưa đủ chứng minh người dùng gặp bất tiện hoặc cần một ứng dụng riêng.

Nhóm cần làm rõ liệu CĐV có thường xuyên gặp khó khăn khi tìm kiếm thông tin, mức độ ảnh hưởng của việc chuyển đổi nền tảng và liệu lợi ích của một ứng dụng tập trung có đủ để thay đổi thói quen sử dụng hiện tại hay không.

Các vấn đề này cần được đánh giá dựa trên hành vi và phản hồi thực tế thay vì chỉ từ nhận định ban đầu của nhóm.

### 2.4.4. Research Questions
**Câu hỏi nghiên cứu chính:** CĐV HAGL có gặp khó khăn đáng kể khi tiếp cận thông tin qua các kênh hiện tại và liệu một nền tảng tập trung có thể đáp ứng nhu cầu tốt hơn hay không?

**Các câu hỏi cụ thể:**
1. Người hâm mộ thường sử dụng nguồn nào để cập nhật thông tin HAGL?
2. Những loại thông tin nào được tìm kiếm và vào thời điểm nào?
3. Người dùng gặp khó khăn gì khi tìm kiếm hoặc cập nhật thông tin?
4. Họ xử lý thế nào khi không tìm thấy thông tin cần thiết?
5. Những bất tiện hiện tại ảnh hưởng ra sao đến hành vi theo dõi đội bóng?
6. Những thông tin và chức năng nào cần được ưu tiên trong ứng dụng?

Các câu hỏi tập trung vào hành vi thực tế, tránh trực tiếp yêu cầu người tham gia xác nhận tính cần thiết của ý tưởng sản phẩm.

### 2.4.5. Research Methods

**1. User Survey**
Nhóm sử dụng khảo sát để thu thập dữ liệu sơ bộ về mức độ theo dõi HAGL, nguồn thông tin, nội dung quan tâm, thời điểm tìm kiếm, khó khăn gặp phải, cách xử lý và đề xuất cải thiện.

Phương pháp này giúp xác định các xu hướng ban đầu nhưng dữ liệu tự khai chưa thể chứng minh hành vi sử dụng ứng dụng trong tương lai.

**2. Existing Solutions Research**
Nhóm phân tích các website, nền tảng thể thao, mạng xã hội và cộng đồng người hâm mộ nhằm xác định nhu cầu đã được đáp ứng, hạn chế tiềm năng và cơ hội khác biệt hóa của App HAGL FC. Nội dung phân tích được trình bày tại phần 2.6.

**3. Follow-up Research**
Nhóm dự kiến phỏng vấn hoặc khảo sát bổ sung những CĐV thực sự theo dõi HAGL để làm rõ các khó khăn cụ thể.

Nếu có điều kiện, nhóm sẽ tổ chức thử nghiệm tác vụ, so sánh quá trình tìm kiếm thông tin bằng phương pháp hiện tại với nguyên mẫu ứng dụng. Các chỉ số dự kiến gồm thời gian hoàn thành, tỷ lệ tìm được thông tin và phản hồi người dùng.

Đây là hoạt động dự kiến, chưa được thực hiện trong nghiên cứu sơ bộ.

### 2.4.6. Target Participants and Selection
Target User là những người quan tâm hoặc thường xuyên theo dõi HAGL, đặc biệt là CĐV cập nhật tin tức, kết quả, lịch thi đấu, đội hình hoặc sử dụng nhiều nguồn thông tin.

Nhóm dự kiến tiếp cận người tham gia thông qua các cộng đồng CĐV HAGL và kênh truyền thông liên quan.

Khảo sát sơ bộ sử dụng mẫu thuận tiện để thu thập phản hồi ban đầu. Tuy nhiên, phản hồi từ người không theo dõi HAGL sẽ được phân biệt với target user nhằm tránh khái quát sai nhu cầu của cộng đồng CĐV.

### 2.4.7. Evidence Evaluation Criteria
Nhóm đánh giá giả định A1 theo ba loại bằng chứng:

| Loại kết quả | Evidence cần xem xét | Ý nghĩa |
| :--- | :--- | :--- |
| **Supporting Evidence** | CĐV thường xuyên tìm kiếm nhiều loại thông tin, sử dụng nhiều nguồn và gặp bất tiện cụ thể. | Ủng hộ nhu cầu tích hợp thông tin. |
| **Challenging Evidence** | CĐV hài lòng với các kênh hiện tại, không gặp khó khăn đáng kể. | Giá trị bổ sung của ứng dụng có thể hạn chế. |
| **Inconclusive Evidence** | Mẫu chưa phù hợp, phản hồi mâu thuẫn hoặc thiếu bằng chứng hành vi. | Chưa đủ cơ sở xác nhận hoặc bác bỏ A1. |

Việc đánh giá không dựa vào một tỷ lệ phản hồi tích cực cố định mà xem xét mức độ phù hợp của người tham gia, chất lượng bằng chứng, tính nhất quán và tác động đến quyết định sản phẩm.

### 2.4.8. Expected Outcome
Evidence Plan hướng đến việc xác định nhu cầu thực tế của CĐV HAGL, những hạn chế đáng quan tâm của giải pháp hiện tại và các nhóm chức năng cần ưu tiên trong MVP.

Nếu bằng chứng chưa đủ rõ ràng, nhóm sẽ tiếp tục kiểm chứng thay vì mặc định giả định A1 đã được xác nhận.

---

## 2.5. User and Market Research

### 2.5.1. Research Overview
Nhóm thực hiện khảo sát sơ bộ nhằm tìm hiểu thói quen cập nhật thông tin, khó khăn và nhu cầu theo dõi HAGL, tập trung vào Critical Assumption A1.

Khảo sát được thực hiện qua Google Forms với 12 phản hồi. Kết quả được sử dụng để nhận diện các vấn đề tiềm năng và đánh giá mức độ phù hợp của mẫu nghiên cứu, chưa nhằm xác nhận nhu cầu sử dụng một ứng dụng mới.

### 2.5.2. Research Method and Data Collection

**1. Research Method**
Nhóm sử dụng online survey qua Google Forms với 13 câu hỏi, kết hợp lựa chọn đáp án và câu hỏi mở. Nội dung gồm mức độ theo dõi HAGL, thói quen tìm kiếm thông tin, khó khăn, nhu cầu cải thiện và khả năng tham gia nghiên cứu tiếp theo.

**2. Participants**

| Nội dung | Kết quả |
| :--- | :--- |
| Tổng số phản hồi | 12 |
| Độ tuổi | 12/12 thuộc nhóm 18–22 tuổi |
| Không theo dõi HAGL | 11/12 (91,7%) |
| Thỉnh thoảng theo dõi HAGL | 1/12 (8,3%) |

Mẫu khảo sát chủ yếu gồm người trẻ không theo dõi HAGL, do đó chưa đại diện cho target user. Kết quả chỉ được xem là evidence ban đầu, không thể khái quát cho cộng đồng CĐV HAGL.

**3. Data Collection**
Dữ liệu được tổng hợp theo số lượt lựa chọn, tỷ lệ phần trăm và câu trả lời mở. Với câu hỏi cho phép chọn nhiều đáp án, tổng tỷ lệ có thể vượt 100%.

### 2.5.3. Research Findings

**1. Mức độ quan tâm đến HAGL**
Trong 12 người tham gia, 11 người không theo dõi HAGL và chỉ 1 người thỉnh thoảng theo dõi. Điều này cho thấy khảo sát chưa tiếp cận đúng phần lớn đối tượng mục tiêu, ảnh hưởng trực tiếp đến khả năng kiểm chứng A1.

**2. Những khó khăn khi cập nhật thông tin**

| Khó khăn | Số lượt lựa chọn | Tỷ lệ |
| :--- | :--- | :--- |
| Khó tìm thông tin cần thiết | 7 | 58,3% |
| Mất nhiều thời gian tìm kiếm | 7 | 58,3% |
| Phải tìm thông tin từ nhiều nguồn | 6 | 50% |
| Thông tin cập nhật chậm | 4 | 33,3% |

Các phản hồi gợi ý rằng khả năng tìm kiếm, thời gian và sự phân tán nguồn thông tin là những vấn đề đáng nghiên cứu. Tuy nhiên, do đặc điểm mẫu và tính chất tự khai, chưa thể kết luận đây là những khó khăn thường xuyên của CĐV HAGL.

**3. Hành vi khi không tìm thấy thông tin**
Khi không tìm thấy thông tin từ nguồn quen thuộc, 6/12 người (50%) lựa chọn bỏ qua và 3/12 người (25%) tìm nguồn khác.

Kết quả cho thấy động lực tiếp tục tìm kiếm có thể thấp ở một số người tham gia, nhưng chưa đủ cơ sở xác định hành vi tương tự ở CĐV thường xuyên theo dõi đội bóng.

**4. Mức độ quan trọng của việc cập nhật thông tin thuận tiện**

| Mức độ | Số người | Tỷ lệ |
| :--- | :--- | :--- |
| Hoàn toàn không quan trọng | 5 | 41,7% |
| Ít quan trọng | 2 | 16,7% |
| Bình thường | 4 | 33,3% |
| Khá quan trọng | 1 | 8,3% |

Có 7/12 người (58,3%) đánh giá việc cập nhật thông tin HAGL là ít hoặc hoàn toàn không quan trọng. Kết quả chưa ủng hộ mạnh nhu cầu sử dụng ứng dụng trong mẫu hiện tại, nhưng cũng không đủ cơ sở bác bỏ nhu cầu của CĐV HAGL.

**5. Những đề xuất cải thiện**
Các câu trả lời mở đề xuất tập trung thông tin, cập nhật nhanh hơn, ưu tiên nguồn chính thống và hỗ trợ thông báo khi có nội dung mới.

Những ý kiến này phù hợp với một số định hướng của App HAGL FC, nhưng mới phản ánh mong muốn được nêu trong khảo sát, chưa chứng minh ý định cài đặt hoặc sử dụng thường xuyên.

**6. Khả năng tham gia nghiên cứu tiếp theo**

| Phản hồi | Số người | Tỷ lệ |
| :--- | :--- | :--- |
| Có | 1 | 8,3% |
| Có thể | 5 | 41,7% |
| Không | 6 | 50% |

Chỉ 1 người xác nhận sẵn sàng tham gia nghiên cứu tiếp theo. Vì vậy, nhóm cần tuyển thêm người tham gia từ cộng đồng CĐV HAGL thay vì phụ thuộc vào mẫu khảo sát hiện tại.

### 2.5.4. Contradictory Findings
Khảo sát ghi nhận một số điểm chưa thống nhất:
* Các khó khăn về tìm kiếm và phân tán thông tin được lựa chọn tương đối nhiều, nhưng phần lớn người tham gia không theo dõi HAGL và không đánh giá cao tầm quan trọng của việc cập nhật thông tin.
* Một số người đề xuất nền tảng tổng hợp và chức năng thông báo, nhưng chưa có bằng chứng cho thấy họ sẽ sử dụng thường xuyên.
* Việc sử dụng nhiều nguồn có thể gây bất tiện, song cũng có khả năng đây là thói quen đã đáp ứng tốt nhu cầu của CĐV.

Những kết quả này cho thấy việc nhận biết một vấn đề không đồng nghĩa với nhu cầu sử dụng giải pháp mới. Nhóm cần kiểm chứng mức độ ảnh hưởng của vấn đề trên đúng target user.

### 2.5.5. Research Limitations
Nghiên cứu có năm hạn chế chính:
1. **Quy mô mẫu nhỏ:** Chỉ có 12 phản hồi, chưa đủ tính đại diện.
2. **Mẫu chưa phù hợp target user:** 11/12 người không theo dõi HAGL, làm giảm giá trị bằng chứng đối với A1.
3. **Thiếu đa dạng:** Toàn bộ người tham gia thuộc nhóm 18–22 tuổi.
4. **Dữ liệu tự khai:** Chưa quan sát trực tiếp hành vi tìm kiếm và cập nhật thông tin.
5. **Chưa thử nghiệm giải pháp:** Chưa có dữ liệu so sánh hiệu quả giữa ứng dụng tập trung và các nền tảng hiện tại.

Trong đó, sự không phù hợp của mẫu là hạn chế quan trọng nhất. Các kết quả chưa đủ để xác nhận nhu cầu của CĐV HAGL hoặc hiệu quả của giải pháp đề xuất.

### 2.5.6. Implications for the Project
Từ kết quả khảo sát, nhóm xác định các định hướng tiếp theo:
1. **Tiếp tục kiểm chứng A1:** Ưu tiên khảo sát và phỏng vấn CĐV thường xuyên theo dõi HAGL.
2. **Tập trung vào vấn đề tìm kiếm thông tin:** Đánh giá mức độ ảnh hưởng thực tế của thời gian tìm kiếm, khả năng tiếp cận và việc sử dụng nhiều nguồn.
3. **Giới hạn phạm vi MVP:** Ưu tiên các chức năng cập nhật thông tin cốt lõi; chưa cam kết triển khai thông báo đẩy, cập nhật thời gian thực hoặc cửa hàng khi thiếu bằng chứng và đánh giá kỹ thuật.
4. **Bổ sung thử nghiệm hành vi:** Nếu có nguyên mẫu, nhóm sẽ đo thời gian tìm kiếm, tỷ lệ hoàn thành tác vụ và thu thập phản hồi để đánh giá mức độ thuận tiện.

### 2.5.7. Conclusion
Khảo sát sơ bộ ghi nhận các vấn đề tiềm năng về tìm kiếm, thời gian cập nhật và sự phân tán nguồn thông tin. Tuy nhiên, do mẫu nhỏ và chưa phù hợp target user, Critical Assumption A1 vẫn chưa được xác nhận.

Nhóm sẽ sử dụng kết quả này để định hướng nghiên cứu tiếp theo, đồng thời tiếp tục kiểm chứng nhu cầu trước khi quyết định phạm vi MVP của App HAGL FC.

---

## 2.6. Existing Solutions and Alternatives

### 2.6.1. Overview
Nhóm phân tích các giải pháp hiện có nhằm xác định nhu cầu theo dõi HAGL đã được đáp ứng, những hạn chế tiềm năng và cơ hội khác biệt hóa App HAGL FC.

Các giải pháp được lựa chọn gồm website HAGL, VPF, Sofascore, Bongda24h và Facebook/cộng đồng người hâm mộ. Kết quả phân tích hỗ trợ đánh giá các giả định A1, A5 và định hướng chức năng MVP.

### 2.6.2. Existing Solutions Analysis

**1. Website thông tin HAGL**
Nguồn tham khảo: HAGL – Thể thao (hagl.com.vn).
Website cung cấp tin tức, hoạt động bóng đá và thông tin liên quan đến câu lạc bộ, học viện đào tạo.
* **Điểm mạnh:** Nội dung chuyên biệt về HAGL, nguồn cung cấp rõ ràng và có thể truy cập trực tiếp qua trình duyệt.
* **Hạn chế:** Chưa xác nhận khả năng đáp ứng đầy đủ nhu cầu theo dõi trận đấu, thống kê và tiếp cận sản phẩm trong một trải nghiệm thống nhất.
* **Nhận định:** App HAGL FC cần tạo giá trị từ cách tổ chức và kết hợp thông tin thay vì chỉ lặp lại nội dung website. Khả năng khai thác dữ liệu và quyền sử dụng nội dung cần được kiểm tra trước khi triển khai.

**2. VPF – Vietnam Professional Football**
Nguồn tham khảo: VPF – Hoàng Anh Gia Lai.
VPF cung cấp dữ liệu giải đấu chuyên nghiệp, bao gồm lịch thi đấu, kết quả, đội hình, cầu thủ và một số thống kê trận đấu.
* **Điểm mạnh:** Thông tin thi đấu được tổ chức theo giải đấu, đội bóng và trận đấu, phù hợp để tra cứu dữ liệu.
* **Hạn chế:** Phục vụ nhiều câu lạc bộ, chưa tập trung vào tin tức, hoạt động và những nhu cầu riêng của CĐV HAGL.
* **Nhận định:** VPF đã đáp ứng các tác vụ tra cứu quan trọng. App HAGL FC nên cân nhắc sử dụng hoặc tham chiếu nguồn dữ liệu phù hợp, tập trung vào việc kết hợp thông tin thi đấu với nội dung chuyên biệt của câu lạc bộ.

**3. Sofascore**
Nguồn tham khảo: Sofascore – Hoàng Anh Gia Lai.
Sofascore cung cấp tỷ số, lịch thi đấu, đội hình, cầu thủ và dữ liệu thống kê trận đấu.
* **Điểm mạnh:** Dữ liệu bóng đá phong phú, hỗ trợ theo dõi kết quả và diễn biến thi đấu trên thiết bị di động.
* **Hạn chế:** Phục vụ nhiều đội bóng và giải đấu; tin tức, hoạt động và dịch vụ riêng của HAGL không phải trọng tâm.
* **Nhận định:** App HAGL FC khó tạo lợi thế nếu chỉ phát triển chức năng tỷ số tương tự. Nhóm nên ưu tiên thông tin trận đấu thiết yếu và kết hợp với các nội dung riêng của HAGL.

**4. Bongda24h**
Nguồn tham khảo: Bongda24h – Kết quả HAGL (bongda24h.vn).
Bongda24h là website bóng đá tổng hợp, hỗ trợ tra cứu kết quả và thông tin liên quan đến HAGL.
* **Điểm mạnh:** Dễ truy cập qua trình duyệt, có thông tin kết quả và các giải đấu.
* **Hạn chế:** Nội dung phục vụ nhiều đội bóng, chưa tập trung vào toàn bộ nhu cầu riêng của CĐV HAGL.
* **Nhận định:** Nhu cầu tra cứu kết quả đã có giải pháp đáp ứng. App HAGL FC cần kiểm chứng liệu cấu trúc thông tin chuyên biệt có mang lại lợi ích đáng kể hơn hay không.

**5. Facebook và cộng đồng người hâm mộ HAGL**
Nguồn tham khảo: Các trang và nhóm Facebook liên quan đến HAGL.
Facebook hỗ trợ cập nhật tin tức, hình ảnh, video và tương tác giữa người hâm mộ.
* **Điểm mạnh:** Nền tảng quen thuộc, thuận tiện cho chia sẻ nội dung, bình luận và kết nối cộng đồng.
* **Hạn chế:** Nội dung theo luồng bài đăng có thể khó tra cứu lại; độ tin cậy phụ thuộc nguồn đăng và thông tin có thể phân tán giữa nhiều trang, nhóm.
* **Nhận định:** App HAGL FC có thể bổ sung khả năng tra cứu thông tin có cấu trúc thay vì thay thế Facebook. Những bất tiện tiềm năng cần được kiểm chứng với người dùng thực tế.

### 2.6.3. Comparison of Existing Solutions

| Giải pháp | Nhu cầu đáp ứng chính | Điểm mạnh | Hạn chế liên quan đến App HAGL FC |
| :--- | :--- | :--- | :--- |
| **Website HAGL** | Tin tức, hoạt động câu lạc bộ | Nội dung chuyên biệt, nguồn rõ ràng | Chưa xác nhận trải nghiệm tích hợp đầy đủ |
| **VPF** | Lịch thi đấu, kết quả, đội hình | Dữ liệu giải đấu và trận đấu | Chưa tập trung vào toàn bộ nhu cầu CĐV HAGL |
| **Sofascore** | Tỷ số, thống kê | Dữ liệu phong phú, hỗ trợ theo dõi trận đấu | Ít tập trung vào hoạt động riêng của HAGL |
| **Bongda24h** | Kết quả, tin tức bóng đá | Dễ tra cứu qua trình duyệt | Nội dung bóng đá tổng hợp |
| **Facebook / cộng đồng HAGL** | Tin tức, tương tác | Chia sẻ nhanh, kết nối cộng đồng | Tra cứu dữ liệu có cấu trúc có thể chưa thuận tiện |

Các giải pháp hiện tại đã đáp ứng nhiều nhu cầu cơ bản, đặc biệt về kết quả và dữ liệu thi đấu. Vì vậy, App HAGL FC cần tạo khác biệt thông qua cách tích hợp và tổ chức thông tin phù hợp với CĐV, thay vì cạnh tranh bằng số lượng chức năng.

### 2.6.4. Key Findings
**1. Các nhu cầu cơ bản đã có giải pháp đáp ứng**
Lịch thi đấu, kết quả, thống kê và tin tức HAGL đều có thể được tìm thấy trên những nền tảng hiện tại. Việc phát triển lại các chức năng tương tự chưa đủ tạo ra lợi thế cho ứng dụng.

**2. Thông tin được phân chia theo mục tiêu từng nền tảng**
VPF tập trung vào giải đấu, Sofascore vào thống kê, Bongda24h vào thông tin bóng đá và Facebook vào truyền thông, tương tác. Người dùng có thể cần nhiều nguồn cho các nhu cầu khác nhau, nhưng mức độ bất tiện thực tế vẫn cần được kiểm chứng.

**3. Nguồn dữ liệu đáng tin cậy là yếu tố quan trọng**
Ứng dụng cần sử dụng nguồn tham chiếu rõ ràng, có cơ chế cập nhật phù hợp. Khả năng truy cập và quyền khai thác dữ liệu phải được xác nhận trước khi triển khai các chức năng phụ thuộc nguồn bên ngoài.

**4. Trải nghiệm chuyên biệt là cơ hội khác biệt hóa**
App HAGL FC có thể tổ chức các nội dung về câu lạc bộ trong một cấu trúc thống nhất, giúp người dùng truy cập nhanh những thông tin thường cần. Tuy nhiên, lợi ích này mới là giả thuyết sản phẩm, chưa được xác nhận qua thử nghiệm.

**5. MVP cần giới hạn chức năng**
Các tính năng phức tạp như thống kê thời gian thực có thể làm tăng khối lượng phát triển và phụ thuộc dữ liệu bên ngoài. Nhóm cần ưu tiên các tác vụ cốt lõi, phù hợp với nguồn lực và evidence thu thập được.

### 2.6.5. Product Opportunities and Differentiation
Nhóm xác định bốn cơ hội phát triển App HAGL FC:
1. **Tập trung thông tin HAGL:** Kết hợp tin tức, lịch thi đấu, kết quả và đội hình trong một cấu trúc điều hướng thống nhất.
2. **Truy cập nhanh:** Ưu tiên các thông tin thường được tìm kiếm, giảm thao tác khi xem kết quả, trận đấu và cầu thủ.
3. **Nguồn thông tin rõ ràng:** Sử dụng dữ liệu có tham chiếu và cơ chế cập nhật khả thi, tránh gây hiểu nhầm về tính chính thức.
4. **Tích hợp dịch vụ liên quan:** Có thể mở rộng sang sản phẩm câu lạc bộ, nhưng chức năng cửa hàng cần được kiểm chứng riêng về nhu cầu trước khi đưa vào MVP.

Các hướng trên là cơ hội khác biệt hóa tiềm năng, chưa phải lợi thế cạnh tranh đã được xác nhận.

### 2.6.6. Implications for MVP
Từ phân tích Existing Solutions, nhóm đề xuất ưu tiên nghiên cứu bốn nhóm chức năng:
* Trang chủ tổng hợp thông tin nổi bật.
* Lịch thi đấu và kết quả trận đấu.
* Thông tin đội hình và cầu thủ.
* Tin tức có nguồn tham chiếu rõ ràng.

Các chức năng này phù hợp với định hướng tích hợp thông tin và những vấn đề được ghi nhận trong khảo sát sơ bộ. Tuy nhiên, thứ tự ưu tiên cuối cùng cần dựa trên nghiên cứu bổ sung với CĐV HAGL.

Những chức năng như cập nhật thời gian thực, thông báo đẩy, mua hàng và quản lý tài khoản nâng cao chỉ nên xem xét khi có đủ bằng chứng về nhu cầu, nguồn dữ liệu và khả năng triển khai.

### 2.6.7. Research Limitations
Phân tích Existing Solutions chủ yếu dựa trên chức năng và nội dung quan sát được, chưa có thử nghiệm so sánh trực tiếp với CĐV HAGL.

Do đó, các hạn chế được xác định mới mang tính tiềm năng, chưa chứng minh người dùng không hài lòng với những giải pháp hiện tại.

Ngoài ra, quyền khai thác dữ liệu và khả năng duy trì cập nhật từ các nguồn bên ngoài chưa được xác nhận. Đây là những yếu tố cần đánh giá trước khi quyết định triển khai.

### 2.6.8. Conclusion
Các nền tảng hiện tại đã đáp ứng nhiều nhu cầu theo dõi HAGL. Vì vậy, App HAGL FC không nên chỉ đóng vai trò một kênh thông tin bổ sung với chức năng tương tự.

Cơ hội của sản phẩm nằm ở trải nghiệm tích hợp thông tin chuyên biệt, truy cập thuận tiện và nguồn dữ liệu đáng tin cậy. Tuy nhiên, giá trị này vẫn cần được kiểm chứng với CĐV thực tế.

Nhóm sẽ kết hợp kết quả nghiên cứu người dùng, phân tích Existing Solutions và đánh giá tính khả thi kỹ thuật để xác định phạm vi MVP, tránh phát triển các chức năng chưa có đủ cơ sở về nhu cầu hoặc khả năng triển khai.
---

## 2.7. Evidence Evaluation and Product Design

### 2.7.1. Tổng hợp kết quả khảo sát
Nhóm đã thu thập 12 phản hồi nhằm tìm hiểu thói quen, khó khăn và nhu cầu cập nhật thông tin về câu lạc bộ bóng đá Hoàng Anh Gia Lai (HAGL).

Các phát hiện chính như sau:

| Nội dung khảo sát | Kết quả | Nhận định |
| :--- | :--- | :--- |
| **Độ tuổi người khảo sát** | 12/12 người (100%) thuộc nhóm 18–22 tuổi | Mẫu khảo sát tập trung vào người trẻ, chưa đại diện cho các nhóm tuổi khác |
| **Mức độ theo dõi HAGL** | 11/12 người (91,7%) không theo dõi; 1/12 người (8,3%) thỉnh thoảng theo dõi | Chưa tiếp cận đủ người thuộc nhóm cổ động viên mục tiêu |
| **Khó tìm thông tin cần thiết** | 7/12 lượt phản hồi (58,3% số người trả lời) chọn vấn đề này | Gợi ý rằng khả năng tìm kiếm thông tin có thể là một vấn đề cần nghiên cứu thêm |
| **Mất nhiều thời gian tìm kiếm** | 7/12 người (58,3%) lựa chọn | Có dấu hiệu về nhu cầu giảm công sức tìm kiếm, nhưng cần xác minh trên nhóm người hâm mộ thực sự |
| **Phải tìm thông tin từ nhiều nguồn** | 6/12 người (50%) lựa chọn | Gợi ý cơ hội tổng hợp thông tin tại một nơi |
| **Thông tin cập nhật chậm** | 4/12 người (33,3%) lựa chọn | Tính kịp thời có thể là một yếu tố cần xem xét |
| **Hành vi khi không tìm thấy thông tin** | 6/12 người (50%) chọn bỏ qua; 3/12 người (25%) tìm nguồn khác | Không phải tất cả người trả lời đều có động lực tiếp tục tìm kiếm thông tin |
| **Mức độ quan trọng của việc cập nhật dễ dàng** | 5/12 người (41,7%) chọn hoàn toàn không quan trọng; 4/12 người (33,3%) chọn bình thường; 2/12 người (16,7%) chọn ít quan trọng; 1/12 người (8,3%) chọn khá quan trọng | Chưa có bằng chứng mạnh cho thấy nhu cầu này đủ lớn trong mẫu khảo sát |
| **Sẵn sàng tham gia nghiên cứu tiếp theo** | 1/12 người (8,3%) đồng ý; 5/12 người (41,7%) có thể; 6/12 người (50%) từ chối | Cần tiếp tục tìm người dùng phù hợp để kiểm chứng giải pháp |

### 2.7.2. Đánh giá chất lượng, giới hạn của kết quả
Kết quả khảo sát bước đầu gợi ý ba vấn đề có thể đáng quan tâm:
* **Thông tin phân tán:** Người dùng có thể phải tìm kiếm ở nhiều nguồn khác nhau để thu thập thông tin về HAGL.
* **Khó tìm kiếm và mất thời gian:** Việc tìm thông tin cần thiết có thể chưa thuận tiện.
* **Tính kịp thời và độ tin cậy:** Một số câu trả lời đề cập đến việc cập nhật chậm, thiếu nguồn chính thức hoặc phải kiểm chứng thông tin.

Trong câu trả lời mở, có người đề xuất một nguồn thông tin chính thống, tổng hợp đầy đủ và cập nhật nhanh, kết hợp thông báo khi có tin mới. Đây là những gợi ý hữu ích để hình thành hướng thiết kế ban đầu.

Tuy nhiên, bằng chứng hiện tại có các hạn chế đáng kể:
* **Quy mô mẫu nhỏ:** Chỉ có 12 phản hồi, nên không thể khái quát kết quả cho toàn bộ người hâm mộ HAGL.
* **Chưa đúng đối tượng mục tiêu:** 11 người không theo dõi HAGL. Những câu trả lời của nhóm này có thể phản ánh nhận thức của người ngoài cộng đồng hơn là nhu cầu thực tế của cổ động viên.
* **Mẫu khảo sát chưa đa dạng:** Tất cả người trả lời đều thuộc nhóm tuổi 18–22.
* **Mức độ quan tâm còn thấp:** Phần lớn người trả lời không đánh giá việc cập nhật thông tin HAGL là quan trọng và một nửa cho biết sẽ bỏ qua nếu không tìm thấy thông tin cần thiết.
* **Thiếu kiểm chứng hành vi thực tế:** Phản hồi tự khai chưa chứng minh rằng người dùng sẽ thường xuyên sử dụng một sản phẩm mới hoặc sẵn sàng cài đặt ứng dụng riêng.

Do đó, nhóm không xem các kết quả này là bằng chứng xác nhận chắc chắn nhu cầu thị trường. Chúng được sử dụng để xác định các giả định cần kiểm chứng và định hướng nghiên cứu tiếp theo.

### 2.7.3. Quyết định đối với các giả định sản phẩm

| Giả định cần kiểm chứng | Bằng chứng hiện có | Quyết định | Lý do và ảnh hưởng đến sản phẩm |
| :--- | :--- | :--- | :--- |
| **A1. Người hâm mộ HAGL gặp khó khăn khi tìm thông tin về đội bóng.** | 7/12 người chọn khó tìm thông tin cần thiết, nhưng phần lớn mẫu không theo dõi HAGL. | **Investigate further** | Tiếp tục khảo sát những người thường xuyên theo dõi HAGL trước khi xác nhận đây là vấn đề trọng tâm. |
| **A2. Tổng hợp thông tin về HAGL từ nhiều nguồn vào một nơi sẽ giúp cải thiện trải nghiệm.** | 6/12 người chọn phải tìm từ nhiều nguồn; một số câu trả lời mở đề xuất nguồn tổng hợp. | **Revise** | Giữ ý tưởng tổng hợp thông tin như một giả thuyết thiết kế, nhưng cần kiểm chứng loại thông tin và nguồn nào thực sự hữu ích với cổ động viên. |
| **A3. Người dùng cần thông tin được cập nhật nhanh và đáng tin cậy.** | 4/12 người chọn thông tin cập nhật chậm; phản hồi mở đề cập đến nhu cầu về nguồn chính thống và thông tin kịp thời. | **Investigate further** | Chưa ưu tiên phát triển hệ thống cập nhật thời gian thực phức tạp cho đến khi xác minh nhu cầu và khả năng cung cấp dữ liệu. |
| **A4. Người hâm mộ sẽ thường xuyên sử dụng một ứng dụng riêng để theo dõi HAGL.** | 5/12 người chọn hoàn toàn không quan trọng đối với việc cập nhật dễ dàng; 6/12 người sẽ bỏ qua khi không tìm được thông tin. | **Investigate further** | Chưa đủ căn cứ để cam kết xây dựng ứng dụng độc lập. Nhóm cần kiểm tra liệu một website hoặc kênh tổng hợp thông tin có phù hợp hơn hay không. |
| **A5. Thông báo khi có thông tin mới sẽ tăng sự thuận tiện cho người dùng.** | Một số câu trả lời mở đề xuất push notification và cập nhật nhanh, nhưng chưa có thử nghiệm tính năng. | **Investigate further** | Chỉ xem thông báo là tính năng tiềm năng; cần kiểm tra nhu cầu thực tế trước khi đưa vào phạm vi MVP chính thức. |

### 2.7.4. Những thay đổi đối với định hướng sản phẩm
Dựa trên kết quả hiện tại, nhóm chưa loại bỏ ý tưởng hỗ trợ người dùng cập nhật thông tin HAGL, nhưng điều chỉnh cách tiếp cận như sau:
* **Thu hẹp mục tiêu nghiên cứu:** Tập trung tuyển người thường xuyên theo dõi HAGL, thay vì sử dụng phản hồi của người không quan tâm đến đội bóng để kết luận về nhu cầu cổ động viên.
* **Ưu tiên kiểm chứng vấn đề trước khi mở rộng tính năng:** Tìm hiểu những thông tin người hâm mộ cần nhất, nguồn họ đang sử dụng và khó khăn thực tế khi tìm kiếm.
* **Xem xét giải pháp tổng hợp thông tin:** Tiếp tục đánh giá khả năng tập trung lịch thi đấu, kết quả, đội hình và tin tức từ các nguồn đáng tin cậy.
* **Chưa cam kết các tính năng nâng cao:** Thông báo đẩy và cập nhật thời gian thực sẽ được cân nhắc sau khi xác minh nhu cầu và tính khả thi.
* **Bổ sung vòng nghiên cứu tiếp theo:** Phỏng vấn hoặc khảo sát thêm cổ động viên thực sự, sau đó thử nghiệm một nguyên mẫu đơn giản để thu thập phản hồi về mức độ hữu ích và dễ sử dụng.

**Kết luận:** Khảo sát hiện tại chưa đủ để xác nhận thị trường mục tiêu hoặc chứng minh giải pháp được đề xuất chắc chắn đáp ứng nhu cầu người dùng. Nhóm giữ định hướng nghiên cứu về việc giúp người dùng tiếp cận thông tin HAGL thuận tiện hơn, đồng thời chuyển trọng tâm sang kiểm chứng vấn đề và lựa chọn giải pháp phù hợp trước khi chốt phạm vi MVP.

---

## 2.8. Business Canvas

### 2.8.1. Business Canvas 3×3

| 1. Problem | 2. Solution | 3. Value |
| :--- | :--- | :--- |
| - Thông tin HAGL có thể phân tán trên nhiều nguồn.<br>- Người dùng có thể mất thời gian tìm kiếm và kiểm chứng thông tin. | Xây dựng một kênh tổng hợp thông tin HAGL, có thể gồm lịch thi đấu, kết quả, đội hình và tin tức. | Giúp người hâm mộ tiếp cận thông tin thuận tiện hơn, giảm công sức tìm kiếm và nhận biết nguồn tin rõ ràng. |
| **4. Customer / User** | **5. Advantage** | **6. Metrics** |
| Nhóm người dùng mục tiêu dự kiến là cổ động viên HAGL, đặc biệt những người thường xuyên tìm kiếm thông tin về đội bóng. | Định hướng khác biệt dự kiến: tập trung thông tin HAGL, ưu tiên tính dễ tìm kiếm, nguồn tin rõ ràng và khả năng cập nhật thuận tiện. | - Thời gian tìm thấy thông tin.<br>- Tỷ lệ hoàn thành tác vụ.<br>- Mức độ hài lòng và ý định tiếp tục sử dụng. |
| **7. Channels** | **8. Costs** | **9. Revenue** |
| Dự kiến tiếp cận người dùng qua các cộng đồng cổ động viên, Facebook, TikTok và các kênh liên quan đến HAGL. | - Phát triển và bảo trì sản phẩm.<br>- Thu thập, kiểm chứng và cập nhật dữ liệu.<br>- Vận hành và tiếp cận người dùng. | Chưa xác định. Các phương án có thể nghiên cứu gồm tài trợ, quảng cáo hoặc hợp tác với đối tác liên quan đến bóng đá. |

### 2.8.2. Giải thích mối quan hệ giữa các thành phần

**Mối quan hệ 1: Problem → Customer/User → Channels**
Vấn đề dự kiến là thông tin HAGL phân tán và khó tìm kiếm. Nhóm người dùng mục tiêu là những cổ động viên có nhu cầu cập nhật thông tin về đội bóng. Vì vậy, nhóm dự kiến tiếp cận họ qua cộng đồng cổ động viên và các nền tảng mạng xã hội liên quan đến HAGL.

Tuy nhiên, do phần lớn người tham gia khảo sát hiện tại không theo dõi HAGL, nhóm cần khảo sát thêm đúng đối tượng để xác nhận vấn đề và lựa chọn kênh tiếp cận phù hợp.

**Mối quan hệ 2: Solution → Advantage → Costs**
Giải pháp dự kiến là tổng hợp những thông tin cần thiết về HAGL vào một kênh dễ sử dụng. Nếu được triển khai tốt, sản phẩm có thể giúp người dùng giảm công sức tìm kiếm và nhận biết nguồn thông tin rõ ràng hơn.

Để tạo ra lợi thế này, nhóm cần bảo đảm dữ liệu chính xác, có nguồn tham chiếu và được cập nhật phù hợp. Điều đó kéo theo chi phí phát triển, bảo trì và kiểm chứng dữ liệu. Nhóm cần cân nhắc các yêu cầu này để tránh xây dựng một hệ thống quá phức tạp khi nhu cầu chưa được xác nhận.

**Mối quan hệ 3: Value → Metrics → Revenue**
Giá trị dự kiến của sản phẩm là giúp người dùng tìm thông tin HAGL thuận tiện hơn. Nhóm có thể kiểm tra giá trị đó thông qua thời gian hoàn thành tác vụ tìm kiếm, tỷ lệ hoàn thành thành công, mức độ hài lòng và ý định tiếp tục sử dụng.

Khả năng tạo doanh thu chưa được xác minh và không nên được xem là mục tiêu đã được bảo đảm. Nhóm chỉ nên xem xét các phương án như quảng cáo, tài trợ hoặc hợp tác khi đã có bằng chứng về nhu cầu, khả năng thu hút người dùng và tính khả thi của mô hình.

### 2.8.3. Các giả định cần kiểm chứng tiếp

| Giả định | Cách kiểm chứng dự kiến |
| :--- | :--- |
| Cổ động viên HAGL thực sự gặp khó khăn khi tìm thông tin. | Khảo sát bổ sung và phỏng vấn những người thường xuyên theo dõi đội bóng |
| Một kênh tổng hợp có ích hơn cách tìm kiếm hiện tại. | Cho người dùng thử nguyên mẫu và so sánh thời gian hoàn thành tác vụ. |
| Các loại thông tin được ưu tiên là lịch thi đấu, kết quả, đội hình và tin tức. | Yêu cầu người dùng xếp hạng nhu cầu và quan sát tác vụ thực tế. |
| Người dùng cần thông báo nhanh khi có thông tin mới. | Phỏng vấn và thử nghiệm tùy chọn thông báo với một nhóm người dùng nhỏ. |
| Có thể duy trì dữ liệu đáng tin cậy với chi phí hợp lý. | Xác định nguồn dữ liệu, quy trình cập nhật và ước tính chi phí vận hành. |
| Có mô hình doanh thu phù hợp nếu sản phẩm được mở rộng. | Nghiên cứu đối tác tiềm năng, nhu cầu quảng cáo và mức độ sẵn sàng chi trả nếu phù hợp. |

### 2.8.4. Kết luận
Business Canvas hiện tại được xây dựng theo hướng thận trọng, dựa trên các vấn đề gợi ý từ khảo sát nhưng không xem chúng là những kết luận đã được xác nhận. Định hướng tiếp theo là kiểm chứng nhu cầu của cổ động viên HAGL, đánh giá tính hữu ích của giải pháp tổng hợp thông tin và lựa chọn phạm vi MVP phù hợp.

Sau khi có thêm bằng chứng từ đúng nhóm người dùng mục tiêu, nhóm sẽ cập nhật Business Canvas để phản ánh rõ hơn giá trị sản phẩm, lợi thế cạnh tranh, các chỉ số thành công, chi phí và khả năng duy trì sản phẩm.

---

## 2.9. MVP Scope and Prioritization

### 2.9.1. Overview and Primary User Goal
Dựa trên định hướng sản phẩm tại phần 2.1, các giới hạn kỹ thuật tại phần 2.2 và kết quả đánh giá bằng chứng tại phần 2.7, nhóm xác định phạm vi MVP (Minimum Viable Product) của App HAGL FC theo hướng tinh gọn, khả thi trong thời gian môn học và phục vụ trực tiếp cho việc kiểm chứng các giả định sản phẩm với cổ động viên (CĐV) thực tế.

* **Mục tiêu chính của người dùng (Primary User Goal):** Người hâm mộ HAGL có thể nhanh chóng tra cứu thông tin tập trung về câu lạc bộ (lịch thi đấu, kết quả, diễn biến chính, đội hình/sơ đồ chiến thuật và tin tức có nguồn tham chiếu rõ ràng) đồng thời khám phá và đặt mua các phụ kiện, vật phẩm lưu niệm chính thức của HAGL ngay trên cùng một ứng dụng di động.
* **Mục tiêu học hỏi của nhóm qua MVP:** Do khảo sát sơ bộ (12 phản hồi, trong đó 11/12 người không theo dõi HAGL) chưa đủ để xác nhận hoàn toàn nhu cầu thị trường, MVP này đóng vai trò là sản phẩm tối thiểu có thể chạy và tương tác được nhằm thu thập bằng chứng hành vi thực tế (thời gian tra cứu, tỷ lệ hoàn thành tác vụ) từ đúng nhóm CĐV HAGL ở giai đoạn tiếp theo.

### 2.9.2. Core Value Path
Để người dùng nhận được giá trị cốt lõi mà không cần đi qua các tính năng dư thừa, MVP tập trung vào hai luồng giá trị cốt lõi liên kết trực tiếp với phần 2.11:
* **Luồng tra cứu thông tin và theo dõi trận đấu (Core Value Path 1):** Mở ứng dụng (Trang chủ / Tab Trận đấu) → Xem tin tức nổi bật hoặc danh sách trận đấu (Sắp diễn ra / Đã đá) → Chọn một trận đấu cụ thể → Nắm bắt thông tin trước trận (đội hình dự kiến) hoặc kết quả sau trận (tỷ số, cầu thủ ghi bàn, lượt thay người, sơ đồ chiến thuật).
* **Luồng khám phá và đặt mua phụ kiện CLB (Core Value Path 2):** Mở Tab Mua sắm → Duyệt hoặc tìm kiếm/lọc sản phẩm (áo đấu, khăn, đồ lưu niệm) → Xem chi tiết sản phẩm (hình ảnh, giá, mô tả, kích cỡ/màu sắc) → Đăng nhập/Đăng ký tài khoản (nếu quyết định mua) → Chọn phân loại, số lượng và điền thông tin giao nhận → Xác nhận đặt hàng và nhận mã đơn hàng.

### 2.9.3. Impact–Effort Matrix and Prioritization Rationale
Nhóm sử dụng ma trận Tác động – Công sức (Impact–Effort Matrix) để phân loại và quyết định các tính năng đưa vào MVP dựa trên hai tiêu chí:
* **Impact (Tác động đối với người dùng & mục tiêu kiểm chứng):** Mức độ đóng góp của tính năng vào việc giải quyết vấn đề phân tán thông tin (A1), nhu cầu xem dữ liệu trận đấu/đội hình (A2) và nhu cầu tiếp cận sản phẩm CLB (A3).
* **Effort (Công sức & độ phức tạp triển khai):** Khối lượng công việc thiết kế, lập trình, khả năng tiếp cận nguồn dữ liệu (A4) và giới hạn thời gian của học phần (A6).

*<img width="603" height="339" alt="Image" src="https://github.com/user-attachments/assets/71f00040-d281-47c0-b88c-7a67e90391e1" />*

| Phân nhóm ưu tiên | Tính năng đề xuất | Mức độ Tác động (Impact) | Mức độ Công sức (Effort) | Quyết định cho MVP |
| :--- | :--- | :--- | :--- | :--- |
| **1. Quick Wins & Core Value**<br>*(Tác động cao – Công sức thấp/trung bình)* | • Danh sách trận đấu (Sắp diễn ra / Đã đá) & chi tiết trận đấu (tỷ số, người ghi bàn, lượt thay người, sơ đồ chiến thuật)<br>• Danh sách cầu thủ & thông tin đội hình cơ bản<br>• Trang chủ tổng hợp tỷ số gần nhất & tin tức có nguồn tham chiếu<br>• Danh mục phụ kiện HAGL, tìm kiếm/lọc và xem chi tiết sản phẩm | Cao (Trực tiếp giải quyết bài toán tập trung thông tin ở A1, A2 và giới thiệu sản phẩm ở A3) | Thấp – Trung bình (Có thể triển khai tốt với cấu trúc dữ liệu chuẩn hóa hoặc dữ liệu mẫu có tham chiếu từ VPF/HAGL) | **Đưa vào MVP** |
| **2. Strategic / Scoped-down**<br>*(Tác động cao – Công sức trung bình/cao, cần thu gọn phạm vi)* | • Luồng đặt hàng phụ kiện HAGL (Chọn phân loại, giỏ hàng, điền thông tin giao nhận, tạo mã đơn hàng)<br>• Đăng nhập / Đăng ký tài khoản cá nhân cơ bản (phục vụ định danh khi đặt hàng) | Cao (Hoàn thiện luồng trải nghiệm mua sắm ở MVP Flow 1 và kiểm chứng hành vi mua hàng thực tế ở A3) | Trung bình (Đã được thu gọn: chỉ ghi nhận thông tin đơn hàng, không tích hợp cổng thanh toán trực tuyến phức tạp) | **Đưa vào MVP (Ở mức cơ bản)** |
| **3. Fill-ins / Nice-to-have**<br>*(Tác động thấp/chưa rõ – Công sức thấp/trung bình)* | • Tùy chỉnh giao diện nâng cao (Dark mode, đổi hình nền cầu thủ)<br>• Chia sẻ bài viết/kết quả lên mạng xã hội | Thấp (Không giải quyết trực tiếp vấn đề cốt lõi là tìm kiếm và tập trung thông tin) | Thấp – Trung bình | **Loại khỏi MVP** |
| **4. Major Projects / High Risk**<br>*(Tác động chưa xác nhận – Công sức cao)* | • Cập nhật tỷ số & diễn biến trận đấu theo thời gian thực (Real-time live ticker từng phút)<br>• Hệ thống thông báo đẩy (Push Notifications) tự động theo sự kiện trận đấu<br>• Thanh toán trực tuyến (MoMo, VNPay, thẻ ngân hàng) & đồng bộ tồn kho/vận chuyển thực tế<br>• Khu vực bình luận, diễn đàn tương tác cộng đồng trong ứng dụng | Trung bình – Cao nhưng chưa đủ bằng chứng (A3, A5 trong mục 2.7 còn ở trạng thái Investigate further) | Rất cao (Phụ thuộc API dữ liệu thời gian thực bên thứ ba, hạ tầng backend phức tạp và quy trình vận hành thương mại thực tế) | **Loại khỏi MVP (Chuyển sang giai đoạn sau)** |

**Giải thích lý do lựa chọn (Prioritization Rationale):**
Nhóm không đưa nhiều tính năng vào MVP để tránh rủi ro dàn trải nguồn lực. Các tính năng được giữ lại đều phục vụ trực tiếp cho việc kiểm chứng xem người hâm mộ có thực sự thao tác nhanh hơn khi tra cứu thông tin HAGL tại một nơi hay không (A1, A2) và mức độ quan tâm thực tế đối với vật phẩm CLB (A3).

Đối với Cửa hàng và Tài khoản: Thay vì loại bỏ hoàn toàn hoặc xây dựng một hệ thống thương mại điện tử hoàn chỉnh vượt quá khả năng vận hành của học phần (như đã phân tích ở giới hạn 2.2.3), nhóm chỉ triển khai luồng xem sản phẩm – đăng nhập – điền thông tin giao nhận – xác nhận mã đơn hàng. Cách tiếp cận này vừa đủ để tạo ra một luồng hoàn chỉnh cho người dùng trải nghiệm, vừa tránh được chi phí tích hợp thanh toán và quản lý kho bãi thực tế.

### 2.9.4. Minimum Set of Required Features (In-Scope for MVP)
Phạm vi MVP chính thức chuyển sang giai đoạn thiết kế gồm 5 nhóm chức năng tối thiểu:
1. **Trang chủ & Tin tức tổng hợp (Home & News):** Hiển thị tỷ số trận đấu gần nhất của HAGL và danh sách các bài viết/tin tức nổi bật có ghi rõ nguồn tham chiếu (ví dụ: trang chủ HAGL, VPF).
2. **Trận đấu & Sơ đồ chiến thuật (Matches & Lineups):** Hiển thị danh sách trận đấu theo trạng thái (Sắp diễn ra và Đã kết thúc). Cho phép xem chi tiết trận đấu gồm: thông tin trước trận, đội hình dự kiến (với trận sắp đá) hoặc tỷ số chung cuộc, danh sách cầu thủ ghi bàn, số lượt thay người và sơ đồ chiến thuật (với trận đã/đang diễn ra), kèm xử lý trạng thái lỗi khi mất kết nối mạng.
3. **Hồ sơ Đội hình & Thành viên (Squad & Players):** Tra cứu danh sách cầu thủ, ban huấn luyện HAGL cùng thông tin cơ bản (vị trí thi đấu, số áo, thông tin cá nhân cơ bản).
4. **Cửa hàng phụ kiện HAGL cơ bản (Club Shop):** Hiển thị danh sách sản phẩm lưu niệm (áo đấu, khăn, phụ kiện), hỗ trợ tìm kiếm theo từ khóa hoặc lọc theo danh mục, xem chi tiết sản phẩm (giá, mô tả, kích cỡ/màu sắc, trạng thái còn hàng/hết hàng) và gửi yêu cầu đặt hàng thông qua biểu mẫu thông tin giao nhận.
5. **Tài khoản cá nhân cơ bản (Basic Authentication & Profile):** Hỗ trợ Đăng nhập / Đăng ký khi người dùng thực hiện đặt hàng và xem lại thông tin tài khoản cơ bản.

### 2.9.5. Features Intentionally Excluded from the MVP (Out-of-Scope)
Nhóm chủ động không đưa vào MVP các tính năng sau:
* **Cập nhật dữ liệu trận đấu trực tiếp theo thời gian thực (Real-time Live Stream Data):** Không tự động đồng bộ từng pha bóng theo giây vì nhóm chưa có nguồn API thời gian thực chính thức và nhu cầu này ở phần 2.7 vẫn đang ở mức Investigate further.
* **Thông báo đẩy tự động (Push Notifications):** Dù một số phản hồi câu hỏi mở có đề cập, nhóm chưa có bằng chứng hành vi xác nhận tần suất thông báo phù hợp nên tạm hoãn để tránh gây phiền nhiễu và giảm gánh nặng kỹ thuật ở phiên bản đầu tiên.
* **Cổng thanh toán trực tuyến và theo dõi vận đơn tự động:** Việc tích hợp thanh toán ngân hàng/ví điện tử và đơn vị vận chuyển đòi hỏi pháp lý và vận hành thực tế từ phía CLB.
* **Tính năng mạng xã hội / Bình luận cộng đồng:** Phân tích ở phần 2.6 cho thấy Facebook và các hội nhóm CĐV đã làm rất tốt vai trò tương tác cộng đồng; App HAGL FC không cạnh tranh trực tiếp với mạng xã hội mà tập trung vào dữ liệu có cấu trúc.

### 2.9.6. Major Risks and Unresolved Assumptions
* **Rủi ro về độ lệch đối tượng khảo sát ban đầu (Unresolved Assumption A1, A4):** Khảo sát ở mục 2.5 mới chỉ thu thập được 12 phản hồi và 91,7% không theo dõi HAGL. Do đó, giả định rằng "CĐV thực sự của HAGL sẵn sàng cài đặt và sử dụng ứng dụng tập trung" vẫn chưa được chứng minh hoàn toàn và cần được kiểm tra ngay khi có nguyên mẫu (prototype) của MVP.
* **Rủi ro về nguồn dữ liệu và bản quyền hình ảnh (Assumption A4):** Trong phạm vi môn học, ứng dụng sử dụng dữ liệu tổng hợp có trích dẫn nguồn (VPF, website HAGL) và dữ liệu mô phỏng (mock data) cho mục đích học thuật. Nếu triển khai thực tế, sản phẩm bắt buộc phải có sự cấp phép chính thức từ CLB HAGL.
* **Rủi ro gián đoạn kết nối trên thiết bị di động:** Người dùng di động có thể tra cứu trận đấu hoặc đặt hàng trong điều kiện mạng không ổn định; do đó các luồng MVP phải bao gồm cơ chế thông báo lỗi và cho phép thử lại (Retry) rõ ràng.

---

## 2.10. User Stories

### 2.10.1. Overview and Traceability Approach
Các User Stories của App HAGL FC được xây dựng dựa trên nguyên tắc mô tả giá trị thực tế mà người dùng nhận được, không mô tả tác vụ lập trình kỹ thuật. Mỗi User Story đều có thể truy vết ngược về bằng chứng nghiên cứu (Evidence), nhu cầu người dùng (User Need) và liên kết xuôi tới tính năng MVP (MVP Feature) cũng như sơ đồ luồng người dùng (Critical User Flows ở mục 2.11).

### 2.10.2. Traceability Matrix (Chuỗi liên kết quyết định sản phẩm)

| Bằng chứng nghiên cứu (Evidence - Mục 2.5, 2.6, 2.7) | Nhu cầu người dùng (User Need) | Yêu cầu sản phẩm (Requirement) | Mã User Story | Tính năng MVP (MVP Feature) | Luồng người dùng liên kết (User Flow - Mục 2.11) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| • 58,3% phản hồi chọn Khó tìm thông tin cần thiết và Mất nhiều thời gian tìm kiếm.<br>• Dữ liệu thi đấu hiện nằm rải rác ở VPF, Sofascore, Bongda24h. | CĐV cần xem nhanh lịch thi đấu, tỷ số, cầu thủ ghi bàn và sơ đồ chiến thuật của riêng HAGL tại một nơi duy nhất. | Hệ thống cung cấp danh sách trận đấu phân theo trạng thái và màn hình chi tiết trận đấu (trước, trong/sau trận). | US-01<br>US-02 | Trận đấu & Sơ đồ chiến thuật (Matches & Lineups) | MVP Flow 2: Theo dõi trận đấu & Xem sơ đồ chiến thuật |
| • 50% phản hồi chọn Phải tìm thông tin từ nhiều nguồn; câu trả lời mở đề xuất nguồn tin tổng hợp, chính thống.<br>• Tin tức trên Facebook dễ bị trôi theo luồng bài đăng. | CĐV cần cập nhật tin tức nổi bật và tra cứu thông tin cầu thủ/đội hình HAGL có cấu trúc và nguồn tham chiếu rõ ràng. | Hệ thống hiển thị tin tức tổng hợp có ghi nguồn trên Trang chủ và danh mục hồ sơ cầu thủ HAGL. | US-03<br>US-04 | Trang chủ & Tin tức (Home & News); Đội hình & Thành viên (Squad) | Luồng điều hướng cơ bản từ Trang chủ & Tab Đội hình |
| • Giả định A3: CĐV có nhu cầu tìm hiểu áo đấu, vật phẩm lưu niệm HAGL nhưng kênh bán hàng hiện tại còn rời rạc. | CĐV muốn dễ dàng tìm kiếm, xem mẫu mã/kích cỡ và đặt mua phụ kiện mang thương hiệu HAGL ngay trên ứng dụng. | Hệ thống cung cấp danh mục sản phẩm, bộ lọc/tìm kiếm, chi tiết phân loại và biểu mẫu xác nhận thông tin giao nhận. | US-05<br>US-06 | Cửa hàng phụ kiện HAGL cơ bản (Club Shop) | MVP Flow 1: Khám phá và Mua sắm phụ kiện HAGL |
| • Yêu cầu quản lý đơn hàng và cá nhân hóa trải nghiệm trên thiết bị di động (Mục 2.1.4 & 2.2.2). | Người dùng cần định danh tài khoản khi thực hiện đặt mua sản phẩm để lưu thông tin đơn hàng chính xác. | Hệ thống kiểm tra trạng thái đăng nhập trước khi đặt hàng và cho phép Đăng nhập / Đăng ký nhanh. | US-07 | Tài khoản cá nhân cơ bản (Basic Account) | MVP Flow 1 (Nhánh kiểm tra đăng nhập) |

### 2.10.3. Detailed MVP User Stories

**Nhóm 1: Theo dõi Trận đấu & Sơ đồ chiến thuật (Liên kết trực tiếp với MVP Flow 2)**
* **US-01 (Xem danh sách và thông tin trước trận đấu):** Là một cổ động viên thường xuyên theo dõi HAGL, tôi muốn xem danh sách các trận đấu sắp diễn ra kèm thông tin trước trận và đội hình dự kiến, để tôi có thể nắm bắt lịch thi đấu và sự chuẩn bị của đội bóng mà không phải tra cứu trên nhiều trang web giải đấu khác nhau.
* **US-02 (Xem kết quả, diễn biến chính và sơ đồ chiến thuật):** Là một cổ động viên quan tâm đến chuyên môn trận đấu, tôi muốn xem chi tiết tỷ số, danh sách cầu thủ ghi bàn, số lượt thay người và sơ đồ chiến thuật của các trận đang diễn ra hoặc đã kết thúc, để tôi nhanh chóng nắm bắt toàn bộ kết quả và cách vận hành chiến thuật của HAGL ngay cả khi không xem trực tiếp trận đấu.

**Nhóm 2: Cập nhật Tin tức & Tra cứu Đội hình (Giải quyết vấn đề phân tán thông tin A1, A2)**
* **US-03 (Cập nhật tin tức chính thống và kết quả mới nhất tại Trang chủ):** Là một người hâm mộ muốn cập nhật thông tin chính thức, tôi muốn xem nhanh tỷ số trận gần nhất và các tin tức nổi bật có nguồn tham chiếu rõ ràng ngay tại Trang chủ, để tôi tiết kiệm thời gian tìm kiếm và không phải tự kiểm chứng các tin đồn rời rạc trên mạng xã hội.
* **US-04 (Tra cứu hồ sơ cầu thủ và thành viên đội bóng):** Là một cổ động viên yêu mến các cầu thủ HAGL, tôi muốn tra cứu danh sách đội hình và thông tin chi tiết của từng thành viên (số áo, vị trí thi đấu, thông tin cơ bản), để tôi hiểu rõ hơn về lực lượng hiện tại của câu lạc bộ thông qua một cấu trúc dữ liệu dễ tìm kiếm.

**Nhóm 3: Khám phá & Mua sắm phụ kiện HAGL (Liên kết trực tiếp với MVP Flow 1)**
* **US-05 (Tìm kiếm và xem chi tiết phụ kiện CLB):** Là một cổ động viên quan tâm đến vật phẩm của HAGL, tôi muốn tìm kiếm hoặc lọc danh mục phụ kiện (áo đấu, khăn, đồ lưu niệm) và xem rõ hình ảnh, giá bán, kích cỡ/màu sắc cũng như tình trạng còn hàng, để tôi dễ dàng chọn được sản phẩm phù hợp với nhu cầu trước khi quyết định mua.
* **US-06 (Đặt mua sản phẩm và xác nhận thông tin giao nhận):** Là một người hâm mộ muốn sở hữu phụ kiện HAGL, tôi muốn chọn phân loại, số lượng sản phẩm và điền thông tin giao nhận để nhận mã xác nhận đơn hàng ngay trên ứng dụng, để tôi có thể hoàn tất việc đặt mua một cách thuận tiện tại một kênh tập trung duy nhất.

**Nhóm 4: Quản lý Tài khoản cá nhân cơ bản (Hỗ trợ luồng giao dịch)**
* **US-07 (Đăng nhập/Đăng ký khi thực hiện mua hàng):** Là một người dùng đang có ý định mua sản phẩm trên ứng dụng, tôi muốn đăng nhập hoặc đăng ký tài khoản nhanh chóng ngay tại bước chuyển sang mua hàng (nếu chưa đăng nhập trước đó), để thông tin đặt hàng của tôi được ghi nhận chính xác mà không làm gián đoạn quá trình mua sắm.

---

## 2.11. Critical User Flows

```mermaid
flowchart TD
    %% Định nghĩa các Style
    classDef startEnd fill:#f9f,stroke:#333,stroke-width:2px;
    classDef action fill:#bbf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ff9,stroke:#333,stroke-width:1px;
    classDef outcome fill:#bfb,stroke:#333,stroke-width:1px;
    classDef error fill:#fbb,stroke:#333,stroke-width:1px;

    %% LUỒNG 1: MUA BÁN PHỤ KIỆN HAGL
    subgraph Flow1 [MVP Flow 1: Khám phá và Mua sắm phụ kiện HAGL]
        F2_Start([1. Khởi đầu: Người dùng mở Tab 'Mua sắm']):::startEnd --> F2_Action1[Hiển thị danh sách sản phẩm / phụ kiện HAGL: Áo đấu, khăn, lưu niệm]:::action
        F2_Action1 --> F2_Dec1{Người dùng tìm kiếm hoặc lọc sản phẩm?}:::decision
        
        F2_Dec1 -- Có --> F2_Action2[Nhập từ khóa hoặc chọn danh mục sản phẩm]:::action
        F2_Dec1 -- Không --> F2_Action3[Chọn xem một sản phẩm cụ thể]:::action
        F2_Action2 --> F2_Action3
        
        F2_Action3 --> F2_Action4[Hiển thị chi tiết sản phẩm: Hình ảnh, giá, mô tả, kích cỡ/màu sắc]:::action
        F2_Action4 --> F2_Dec2{Người dùng muốn mua sản phẩm?}:::decision
        
        F2_Dec2 -- Không --> F2_OutAlt([Quay lại danh sách hoặc thoát]):::outcome
        F2_Dec2 -- Có --> F2_Dec3{Người dùng đã đăng nhập tài khoản chưa?}:::decision
        
        F2_Dec3 -- Chưa --> F2_ActionLogin[Chuyển hướng sang màn hình Đăng nhập / Đăng ký]:::action
        F2_ActionLogin --> F2_Dec3
        
        F2_Dec3 -- Đã đăng nhập --> F2_Action5[Chọn phân loại, số lượng và bấm 'Thêm vào giỏ hàng' hoặc 'Mua ngay']:::action
        F2_Action5 --> F2_Action6[Chuyển đến màn hình Xác nhận đơn hàng & Điền thông tin giao nhận]:::action
        
        F2_Action6 --> F2_Dec4{Thông tin hợp lệ & Xác nhận đặt hàng?}:::decision
        F2_Dec4 -- Không --> F2_ErrForm[Báo lỗi thiếu thông tin giao hàng]:::error
        F2_ErrForm --> F2_Action6
        
        F2_Dec4 -- Có --> F2_Out2([Kết thúc: Hoàn tất đặt hàng, hiển thị mã đơn hàng thành công]):::outcome

        %% Đường lỗi / Ngoại lệ kho hàng
        F2_Action5 -.->|Sản phẩm hết hàng| F2_ErrStock[Hiển thị thông báo 'Hết hàng / Tạm ngưng bán']:::error
        F2_ErrStock --> F2_Action4
    end

    %% LUỒNG 2: THEO DÕI TRẬN ĐẤU VÀ XEM SƠ ĐỒ TRẬN ĐẤU
    subgraph Flow2 [MVP Flow 2: Theo dõi trận đấu & Xem sơ đồ chiến thuật]
        F1_Start([1. Khởi đầu: Người dùng mở Tab 'Trận đấu']):::startEnd --> F1_Action1[Hiển thị danh sách trận đấu: Sắp diễn ra / Đã đá]:::action
        F1_Action1 --> F1_Dec1{Người dùng chọn một trận đấu cụ thể?}:::decision
        
        F1_Dec1 -- Không --> F1_Alt1[Tiếp tục cuộn xem danh sách hoặc đổi tab khác]:::action
        F1_Dec1 -- Có --> F1_Action2[Hệ thống tải trang chi tiết trận đấu]:::action
        
        F1_Action2 --> F1_Dec2{Trận đấu đang ở trạng thái nào?}:::decision
        F1_Dec2 -- Sắp diễn ra --> F1_Action3[Xem thông tin trước trận, đội hình dự kiến]:::action
        F1_Dec2 -- Đang diễn ra / Đã kết thúc --> F1_Action4[Xem tỷ số, cầu thủ ghi bàn, số lượt thay người & Sơ đồ trận đấu]:::action
        
        F1_Action3 --> F1_Action4
        F1_Action4 --> F1_Out1([Kết thúc: Nắm bắt thông tin trận đấu thành công]):::outcome
        
        %% Đường lỗi / Ngoại lệ
        F1_Action2 -.->|Lỗi kết nối / Mất mạng| F1_Err1[Hiển thị thông báo 'Không thể tải dữ liệu trận đấu']:::error
        F1_Err1 --> F1_Retry1{Người dùng bấm Thử lại?}:::decision
        F1_Retry1 -- Có --> F1_Action2
        F1_Retry1 -- Không --> F1_EndErr([Thoát luồng]):::error
    end
```