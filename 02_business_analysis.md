# TÀI LIỆU PHÂN TÍCH NGHIỆP VỤ (BUSINESS ANALYSIS DOCUMENT)
## HỆ THỐNG MỞ TÀI KHOẢN TỰ ĐỘNG QUA eKYC - ABC BANK

---

### 1. THÔNG TIN CHUNG (INTRODUCTION & CONTEXT)
* **Tên dự án:** ABC Bank Digital Onboarding (eKYC Integration).
* **Bối cảnh:** Ngân hàng số ABC Bank mong muốn số hóa toàn bộ quy trình mở tài khoản và cấp thẻ thanh toán cho khách hàng cá nhân. Thay vì khách hàng phải di chuyển ra chi nhánh/quầy giao dịch vật lý để đối chiếu giấy tờ tùy thân, quy trình eKYC (Electronic Know Your Customer) sẽ cho phép thực hiện việc này 100% trực tuyến thông qua ứng dụng di động (Mobile App).
* **Mục tiêu cốt lõi:** 
  * **"Zero Manual Operation" (STP - Straight Through Processing):** Tự động hóa hoàn toàn từ khâu thu thập thông tin, xác thực danh tính, kiểm tra phòng chống rửa tiền (AML), đến khởi tạo CIF và cấp số tài khoản trên Core Banking mà không cần sự can thiệp thủ công của giao dịch viên hay kiểm soát viên ngân hàng.
  * **Tối ưu trải nghiệm người dùng (UX):** Rút ngắn tổng thời gian đăng ký và nhận tài khoản xuống dưới 3 phút.
  * **Bảo mật và Tuân thủ pháp lý:** Đáp ứng các quy định của Ngân hàng Nhà nước Việt Nam (Thông tư số 16/2020/TT-NHNN) về hướng dẫn mở tài khoản thanh toán bằng phương thức điện tử và Luật An ninh mạng, Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân.

---

### 2. CÁC TÁC NHÂN THAM GIA HỆ THỐNG (ACTORS)

Hệ thống bao gồm các tác nhân là con người (Human Actors) và các hệ thống liên kết (System Actors) sau:

| STT | Tên Actor | Loại Actor | Mô tả vai trò |
| :--- | :--- | :--- | :--- |
| 1 | **Khách hàng cá nhân (Customer)** | Human (Primary) | Người trực tiếp sử dụng ứng dụng di động của ABC Bank để thực hiện các bước đăng ký tài khoản trực tuyến từ xa. |
| 2 | **Giao dịch viên / Nhân viên Kiểm soát (Hub Agent / Risk Officer)** | Human (Secondary) | Chỉ tham gia xử lý các trường hợp ngoại lệ (Grey Zone) khi điểm tin cậy của eKYC nằm dưới ngưỡng tự động duyệt nhưng trên ngưỡng từ chối thẳng. |
| 3 | **Hệ thống eKYC (eKYC Engine)** | System | Tổ hợp các dịch vụ công nghệ bao gồm:<br>- **OCR Service:** Nhận diện và trích xuất dữ liệu từ CCCD.<br>- **Liveness Check Service:** Xác định hình ảnh khuôn mặt là của người thật đang thao tác trực tiếp.<br>- **Face Matching Service:** Đối chiếu khuôn mặt selfie với khuôn mặt trên ảnh CCCD để đưa ra điểm số tương đồng (Confidence Score). |
| 4 | **Hệ thống Core Banking** | System | Lưu trữ dữ liệu khách hàng tập trung (CIF), thực hiện nghiệp vụ kiểm tra trùng lặp thông tin, tự động sinh số tài khoản và gán gói sản phẩm dịch vụ mặc định. |
| 5 | **Hệ thống AML / Blacklist** | System | Thực hiện rà soát thông tin khách hàng đối chiếu với danh sách đen (Blacklist), danh sách tội phạm tài chính, danh sách cấm vận hoặc đối tượng có rủi ro cao (PEP - Politically Exposed Persons). |
| 6 | **Hệ thống SMS/Email Gateway** | System | Gửi mã OTP xác thực và gửi thông báo cấp tài khoản thành công kèm thông tin đăng nhập cho khách hàng. |

---

### 3. LUỒNG NGHIỆP VỤ CHI TIẾT (BUSINESS FLOW)

#### 3.1. Sơ đồ Luồng nghiệp vụ (Business Process Swimlane Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng
    participant App as Mobile App
    participant eKYC as Hệ thống eKYC
    participant AML as Hệ thống AML/Blacklist
    participant Core as Core Banking System
    participant Hub as Giao dịch viên (Hub Ops)

    Customer->>App: 1. Tải App & Đăng ký SĐT/Email
    App->>Customer: 2. Yêu cầu nhập OTP xác thực
    Customer->>App: 3. Nhập mã OTP chính xác
    Customer->>App: 4. Chụp ảnh CCCD 2 mặt
    App->>eKYC: 5. Gửi ảnh CCCD để xử lý OCR
    activate eKYC
    eKYC-->>App: 6. Trả kết quả trích xuất thông tin & Đánh giá ảnh hợp lệ
    deactivate eKYC
    App->>Customer: 7. Hiển thị thông tin trích xuất & Yêu cầu xác nhận/bổ sung
    Customer->>App: 8. Xác nhận thông tin và nhấn "Tiếp tục"
    Customer->>App: 9. Thực hiện quét khuôn mặt (Liveness Check)
    App->>eKYC: 10. Gửi video/ảnh Liveness & Ảnh CCCD để đối chiếu
    activate eKYC
    eKYC-->>App: 11. Trả điểm số tương đồng (Face Matching Score)
    deactivate eKYC
    
    rect rgb(240, 248, 255)
        note over App, Core: Phân nhánh xử lý dựa trên điểm đối chiếu và kiểm tra rủi ro
        App->>AML: 12. Gửi thông tin cá nhân rà soát danh sách đen
        activate AML
        AML-->>App: 13. Trả kết quả (Clear / Hit)
        deactivate AML
        
        alt Trường hợp 1: Hợp lệ hoàn toàn (STP Flow - Điểm Match >= 85% & AML Clear)
            App->>Core: 14. Gửi yêu cầu mở tài khoản tự động (Tạo CIF & Tài khoản)
            activate Core
            Core-->>App: 15. Cấp số tài khoản tự động & Kích hoạt Mobile Banking
            deactivate Core
            App->>Customer: 16. Thông báo đăng ký thành công trực tiếp trên màn hình
        
        alt Trường hợp 2: Nghi vấn (Grey Zone Flow - Điểm Match từ 70% đến <85% hoặc AML Warning)
            App->>Hub: 14a. Đẩy hồ sơ vào hàng đợi phê duyệt của Giao dịch viên
            activate Hub
            Hub-->>Core: 15a. Giao dịch viên kiểm tra thủ công & Phê duyệt mở tài khoản
            deactivate Hub
            Core-->>App: 16a. Cấp số tài khoản
            App->>Customer: 17a. Thông báo tài khoản đang được xử lý (trả kết quả qua SMS/Email sau)
            
        alt Trường hợp 3: Từ chối tự động (Auto-Reject Flow - Điểm Match < 70% hoặc AML Hit)
            App->>Customer: 14b. Thông báo từ chối đăng ký & hướng dẫn ra quầy xử lý
        end
    end
```

#### 3.2. Mô tả các bước nghiệp vụ chi tiết

1. **Khởi động & Đăng ký ban đầu:** Khách hàng tải App, nhập Số điện thoại, Email và đồng ý với điều khoản điều kiện sử dụng dịch vụ của ABC Bank.
2. **Xác thực OTP:** Hệ thống gửi mã OTP qua SMS. Khách hàng nhập mã OTP để chứng thực số điện thoại đang hoạt động và thuộc sở hữu của khách hàng.
3. **Chụp ảnh CCCD:** Khách hàng chụp mặt trước và mặt sau của CCCD. Ứng dụng tích hợp SDK để hướng dẫn khách hàng chụp ảnh không bị lóa, không mất góc và đủ ánh sáng.
4. **Trích xuất thông tin (OCR):** Dữ liệu ảnh được gửi về hệ thống eKYC để bóc tách thông tin (Số CCCD, Họ tên, Ngày sinh, Quê quán, Địa chỉ thường trú, Ngày cấp, Nơi cấp). Kết quả hiển thị lại trên app để khách hàng kiểm tra lại và chỉnh sửa/bổ sung nếu OCR nhận diện sai dấu hoặc ký tự đặc biệt.
5. **Xác thực khuôn mặt (Liveness Check):** Khách hàng thực hiện quét khuôn mặt bằng cách xoay trái, xoay phải, mỉm cười hoặc nhìn thẳng theo chỉ dẫn thời gian thực. Bước này nhằm đảm bảo đây là người thật và ngăn chặn các hành vi sử dụng ảnh in sẵn, màn hình phát lại video, mặt nạ silicon hay Deepfake.
6. **Đối chiếu sinh trắc học (Face Matching):** Hệ thống eKYC thực hiện đối chiếu khuôn mặt vừa quét với ảnh chân dung trên CCCD đã chụp ở bước 3, tính toán độ tương đồng (Confidence Score) theo tỷ lệ phần trăm (%).
7. **Kiểm tra Danh sách đen & Phòng chống rửa tiền (AML/Blacklist):** Hệ thống gửi thông tin định danh (Họ tên, Số CCCD, Ngày sinh) lên hệ thống AML để quét xem khách hàng có thuộc danh sách trốn thuế, rửa tiền, danh sách cấm vận hoặc khách hàng có rủi ro chính trị (PEP) hay không.
8. **Quyết định phê duyệt tự động (STP Decision Engine):**
   * **Đạt tiêu chuẩn:** Nếu điểm tương đồng sinh trắc học đạt từ 85% trở lên và kết quả AML là "Clear" (Không nằm trong danh sách đen), hệ thống tự động chuyển sang bước mở tài khoản.
   * **Nghi vấn (Grey Zone):** Điểm tương đồng từ 70% đến dưới 85%, hoặc thông tin trùng khớp một phần trên hệ thống AML. Hồ sơ sẽ được chuyển tự động vào hàng đợi phê duyệt (Queue) của Giao dịch viên trực tuyến (Hub Ops).
   * **Từ chối (Auto-Reject):** Điểm tương đồng dưới 70%, hoặc nằm trong danh sách đen AML. Hệ thống dừng quy trình và thông báo khách hàng cần mang giấy tờ tùy thân ra quầy giao dịch vật lý để được hỗ trợ.
9. **Khởi tạo tài khoản tự động (Core Banking Integration):** Với các hồ sơ được duyệt tự động, hệ thống gọi API kết nối đến Core Banking để kiểm tra xem thông tin khách hàng đã tồn tại chưa (tránh trùng lặp CIF). Nếu chưa, Core Banking khởi tạo mã CIF mới, mở tài khoản thanh toán và cấp số tài khoản tự động.
10. **Thông báo và Kích hoạt:** Số tài khoản được hiển thị ngay trên màn hình ứng dụng. Đồng thời, hệ thống gửi Email/SMS thông báo thông tin đăng nhập và mật khẩu tạm thời để kích hoạt dịch vụ Mobile Banking.

---

### 4. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

Dưới đây là bảng phân tách chi tiết các yêu cầu chức năng của hệ thống mở tài khoản trực tuyến eKYC:

| Mã yêu cầu | Nhóm chức năng | Tên chức năng | Mô tả chi tiết |
| :--- | :--- | :--- | :--- |
| **FR-REG-01** | Đăng ký & Xác thực | Thu thập SĐT & Email | Cho phép khách hàng nhập số điện thoại di động và địa chỉ email hợp lệ để đăng ký tài khoản. |
| **FR-REG-02** | Đăng ký & Xác thực | Xác thực OTP số điện thoại | Gửi mã OTP gồm 6 chữ số qua SMS và yêu cầu khách hàng nhập chính xác trong vòng 120 giây để xác thực. |
| **FR-REG-03** | Đăng ký & Xác thực | Xác nhận Điều khoản & Điều kiện | Hiển thị điều khoản sử dụng, chính sách bảo vệ dữ liệu cá nhân của ABC Bank và yêu cầu khách hàng tích chọn đồng ý trước khi đi tiếp. |
| **FR-OCR-01** | Chụp ảnh giấy tờ | Tích hợp Camera & SDK chụp ảnh | Hiển thị khung hướng dẫn (Bản đồ viền CCCD) trên màn hình camera. Tự động chụp khi phát hiện ảnh đủ sáng, rõ nét, không bị nghiêng lệch. |
| **FR-OCR-02** | Chụp ảnh giấy tờ | Nhận diện & Trích xuất OCR | Tự động bóc tách các trường dữ liệu trên CCCD (Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Thường trú, Ngày cấp, Nơi cấp). |
| **FR-OCR-03** | Chụp ảnh giấy tờ | Phát hiện lỗi hình ảnh giấy tờ | Kiểm tra và cảnh báo ngay lập tức nếu ảnh CCCD bị mờ, mất góc, chói sáng, hoặc ảnh chụp màn hình thiết bị khác để yêu cầu chụp lại. |
| **FR-OCR-04** | Chụp ảnh giấy tờ | Chỉnh sửa thông tin sau OCR | Hiển thị form chứa các thông tin đã trích xuất, cho phép khách hàng chỉnh sửa các lỗi sai sót do OCR (ví dụ sai dấu chữ viết). Không cho phép sửa trường **Số CCCD** và **Ngày sinh** (phải lấy chính xác tuyệt đối từ ảnh chụp). |
| **FR-BIO-01** | Quét sinh trắc học | Kiểm tra thực thể sống (Liveness) | Yêu cầu khách hàng quét khuôn mặt trực tiếp bằng camera trước, thực hiện các hành động ngẫu nhiên (chớp mắt, quay đầu, mỉm cười) để xác định thực thể sống. |
| **FR-BIO-02** | Quét sinh trắc học | Đối chiếu khuôn mặt (Face Matching) | So sánh ảnh chụp khuôn mặt từ bước Liveness với ảnh chân dung trên CCCD để xuất ra Điểm tương đồng (Matching Score). |
| **FR-RISK-01** | Kiểm tra rủi ro | Tra cứu AML & Blacklist | Tự động gửi thông tin định danh khách hàng để đối chiếu với Cơ sở dữ liệu danh sách đen phòng chống rửa tiền toàn cầu và danh sách đen của ABC Bank. |
| **FR-RISK-02** | Kiểm tra rủi ro | Kiểm tra trùng lặp thông tin (CIF) | Tra cứu số CCCD trên Core Banking để phát hiện khách hàng đã có tài khoản tại ngân hàng chưa nhằm tránh tạo CIF trùng lặp. |
| **FR-CORE-01** | Tạo tài khoản | Tự động tạo CIF & Tài khoản | Gửi yêu cầu tự động khởi tạo CIF mới và mở tài khoản thanh toán mặc định trên Core Banking khi hồ sơ hợp lệ. |
| **FR-CORE-02** | Tạo tài khoản | Cấp số tài khoản tự động | Hệ thống Core Banking phản hồi số tài khoản được tạo tự động cho Mobile App để hiển thị trực tiếp cho khách hàng. |
| **FR-EXC-01** | Xử lý ngoại lệ | Định tuyến hồ sơ Grey Zone | Chuyển tiếp các hồ sơ có điểm sinh trắc học nằm trong khoảng nghi vấn hoặc cảnh báo AML nhẹ sang giao diện duyệt thủ công của Giao dịch viên. |
| **FR-EXC-02** | Xử lý ngoại lệ | Bảng điều khiển duyệt hồ sơ (Hub Ops Console) | Cung cấp giao diện cho Giao dịch viên xem ảnh CCCD, ảnh selfie, video liveness và các thông tin đối chiếu để phê duyệt hoặc từ chối hồ sơ. |

---

### 5. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

| Danh mục | Mã yêu cầu | Yêu cầu phi chức năng | Mô tả chi tiết và Chỉ số đo lường (KPI) |
| :--- | :--- | :--- | :--- |
| **Bảo mật & Tuân thủ** | **NFR-SEC-01** | Mã hóa dữ liệu truyền tải (In-transit) | Toàn bộ dữ liệu truyền tải giữa Mobile App và các hệ thống backend phải được mã hóa qua kênh truyền an toàn HTTPS với giao thức TLS 1.3. |
| | **NFR-SEC-02** | Mã hóa dữ liệu lưu trữ (At-rest) | Các thông tin nhạy cảm của khách hàng (Họ tên, Số CCCD, Ảnh chân dung, Ảnh CCCD) lưu trong cơ sở dữ liệu phải được mã hóa bằng chuẩn AES-256. |
| | **NFR-SEC-03** | Chống gian lận sinh trắc học | Thuật toán Liveness Check phải đạt chuẩn ISO/IEC 30107-3 (Presentation Attack Detection) để ngăn ngừa các cuộc tấn công bằng mặt nạ, ảnh chụp, video. |
| | **NFR-SEC-04** | Tuân thủ quyền riêng tư dữ liệu | Tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân. Hệ thống không được lưu trữ thông tin nhạy cảm trên bộ nhớ tạm của thiết bị di động (Mobile Device Local Storage) sau khi phiên đăng ký kết thúc. |
| **Hiệu năng & Khả năng chịu tải** | **NFR-PER-01** | Thời gian phản hồi của dịch vụ eKYC | - Thời gian xử lý OCR: Tối đa 2.0 giây.<br>- Thời gian xử lý Face Matching & Liveness: Tối đa 3.0 giây.<br>- Tỷ lệ nhận diện sai (FAR - False Acceptance Rate): < 0.01%.<br>- Tỷ lệ từ chối sai (FRR - False Rejection Rate): < 1.0%. |
| | **NFR-PER-02** | Khả năng xử lý đồng thời | Hệ thống phải chịu tải tối thiểu 1.000 khách hàng thực hiện quy trình đăng ký eKYC đồng thời (Concurrent Users) tại cùng một thời điểm mà không làm tăng thời gian phản hồi quá 10%. |
| | **NFR-PER-03** | Thời gian phản hồi API Core Banking | Thời gian API Core Banking phản hồi kết quả khởi tạo tài khoản và sinh số tài khoản phải nhỏ hơn 1.5 giây. |
| **Độ sẵn sàng & Tin cậy** | **NFR-REL-01** | Tỷ lệ sẵn sàng của hệ thống (Uptime) | Hệ thống đăng ký trực tuyến eKYC phải đảm bảo hoạt động liên tục 24/7/365 với độ sẵn sàng tối thiểu là **99.95%** (thời gian chết không quá 4.38 giờ mỗi năm). |
| | **NFR-REL-02** | Cơ chế chịu lỗi (Failover) | Khi hệ thống eKYC chính gặp sự cố, hệ thống phải có cơ chế tự động chuyển sang nhà cung cấp eKYC dự phòng (Backup Vendor) trong vòng tối đa 10 giây để không làm gián đoạn quy trình của khách hàng. |
| **Trải nghiệm người dùng (UX)** | **NFR-UX-01** | Hướng dẫn tương tác thời gian thực | Giao diện chụp ảnh CCCD và quét khuôn mặt phải có chỉ dẫn động bằng giọng nói tiếng Việt và hình ảnh trực quan (ví dụ: "Đưa mặt lại gần hơn", "Nhìn thẳng vào camera"). |

---

### 6. GIẢ ĐỊNH & QUY TẮC NGHIỆP VỤ (ASSUMPTIONS & BUSINESS RULES)

#### 6.1. Quy tắc nghiệp vụ (Business Rules)

* **BR-AGE-01 (Độ tuổi hợp lệ):** Khách hàng đăng ký mở tài khoản trực tuyến phải là công dân Việt Nam, từ đủ 18 tuổi trở lên tại thời điểm đăng ký và có năng lực hành vi dân sự đầy đủ.
* **BR-DOC-01 (Loại giấy tờ hợp lệ):** Chỉ chấp nhận Căn cước công dân (CCCD) hoặc Căn cước công dân gắn chip (12 chữ số) còn hiệu lực sử dụng. Không chấp nhận Chứng minh nhân dân (CMND) cũ 9 số/12 số hoặc Hộ chiếu (Quy định nội bộ của ABC Bank để chuẩn hóa cơ sở dữ liệu quốc gia).
* **BR-THR-01 (Ngưỡng tự động duyệt sinh trắc học):**
  * **Điểm Tương Đồng $\ge$ 85%:** Phê duyệt tự động (STP).
  * **70% $\le$ Điểm Tương Đồng < 85%:** Chuyển sang hàng đợi phê duyệt thủ công (Manual Review) của Giao dịch viên.
  * **Điểm Tương Đồng < 70%:** Từ chối tự động (Auto-Reject).
* **BR-RTRY-01 (Giới hạn thử lại):**
  * Khách hàng được phép chụp ảnh CCCD lại tối đa 3 lần nếu hệ thống báo lỗi không nhận diện được OCR.
  * Khách hàng được phép quét khuôn mặt (Liveness) tối đa 3 lần trong một phiên đăng ký.
  * Nếu vượt quá giới hạn trên, tài khoản đăng ký sẽ bị tạm khóa tính năng eKYC trên thiết bị trong vòng 24 giờ để ngăn ngừa hành vi dò lỗi (Brute-force) sinh trắc học.
* **BR-LMT-01 (Hạn mức tài khoản eKYC):** Theo quy định của Ngân hàng Nhà nước, tài khoản thanh toán mở qua phương thức eKYC chưa xác thực gặp mặt trực tiếp sẽ bị giới hạn hạn mức giao dịch ghi nợ tối đa là **100.000.000 VND/tháng/khách hàng**. Để nâng hạn mức, khách hàng phải thực hiện xác thực sinh trắc học khuôn mặt nâng cao bằng CCCD gắn chip qua kết nối NFC trên điện thoại hoặc ra quầy giao dịch để xác minh trực tiếp.

#### 6.2. Các giả định hệ thống (Assumptions)

* **AS-NET-01 (Kết nối mạng):** Khách hàng sử dụng thiết bị di động kết nối internet ổn định (3G/4G/5G/Wifi) với băng thông tối thiểu 2Mbps để thực hiện quy trình truyền tải ảnh/video chất lượng cao lên máy chủ eKYC.
* **AS-CAM-01 (Chất lượng camera):** Camera của thiết bị di động tối thiểu đạt độ phân giải 5.0 Megapixels và không bị hỏng hóc vật lý (như xước camera, camera mờ) gây ảnh hưởng đến chất lượng ảnh chụp.
* **AS-GOV-01 (Hệ thống quốc gia):** Hệ thống Cơ sở dữ liệu quốc gia về dân cư hoặc hệ thống xác thực thẻ CCCD gắn chip (nếu tích hợp) hoạt động ổn định và phản hồi thông tin xác thực thẻ chip trong vòng dưới 3 giây.
* **AS-LEG-01 (Tính pháp lý):** Chữ ký điện tử hoặc việc xác nhận qua mã OTP trên ứng dụng di động được pháp luật Việt Nam thừa nhận như một hình thức giao kết hợp đồng mở tài khoản hợp pháp.

---

### 7. DANH SÁCH USER STORY (USER STORIES)

Các User Story được biên soạn theo định dạng chuẩn: **As a... I want to... So that...** đi kèm với các **Tiêu chí nghiệm thu (Acceptance Criteria - AC)** chi tiết.

#### US-01: Đăng ký số điện thoại và xác thực OTP
* **User Story:**
  * **As a** khách hàng mới của ABC Bank,
  * **I want to** nhập số điện thoại cá nhân và nhận mã xác thực OTP qua SMS,
  * **So that** tôi có thể xác minh quyền sở hữu số điện thoại của mình và bắt đầu quy trình eKYC một cách bảo mật.
* **Acceptance Criteria (AC):**
  * **AC 1 (Validation):** Hệ thống phải kiểm tra định dạng số điện thoại nhập vào (phải là 10 chữ số, thuộc các đầu số nhà mạng Việt Nam hoạt động hợp pháp). Nếu sai định dạng, hiển thị thông báo lỗi ngay lập tức.
  * **AC 2 (OTP Generation):** Sau khi khách hàng nhấn gửi, hệ thống phải sinh mã OTP ngẫu nhiên gồm 6 chữ số và gửi qua tin nhắn SMS trong vòng 10 giây.
  * **AC 3 (OTP Expiration):** Mã OTP có hiệu lực sử dụng trong 120 giây. Trên màn hình ứng dụng phải hiển thị bộ đếm ngược thời gian (countdown timer).
  * **AC 4 (Resend OTP):** Nút "Gửi lại OTP" chỉ được kích hoạt sau khi thời gian đếm ngược kết thúc (120 giây). Khách hàng được yêu cầu gửi lại tối đa 3 lần liên tiếp.
  * **AC 5 (Incorrect Input):** Nếu khách hàng nhập sai OTP quá 3 lần, phiên đăng ký hiện tại sẽ bị hủy và yêu cầu khách hàng bắt đầu lại quy trình.

#### US-02: Chụp ảnh CCCD và trích xuất thông tin tự động bằng OCR
* **User Story:**
  * **As a** khách hàng đăng ký mở tài khoản trực tuyến,
  * **I want to** chụp ảnh mặt trước và mặt sau của thẻ CCCD bằng camera điện thoại của tôi,
  * **So that** hệ thống có thể tự động bóc tách và điền thông tin cá nhân của tôi mà tôi không cần phải gõ tay thủ công.
* **Acceptance Criteria (AC):**
  * **AC 1 (Camera Guide Overlay):** Giao diện camera phải hiển thị một khung viền hình chữ nhật có tỷ lệ tương ứng với thẻ CCCD để hướng dẫn khách hàng đặt thẻ đúng vị trí.
  * **AC 2 (Automatic Quality Control):** Hệ thống SDK camera phải tự động phát hiện và cảnh báo khách hàng chụp lại nếu:
    * Thẻ CCCD bị mất góc hoặc ra ngoài khung viền.
    * Ảnh bị nhòe (out of focus) hoặc quá tối/lóa ánh sáng.
    * Ảnh là ảnh đen trắng, ảnh scan hoặc ảnh chụp lại từ màn hình điện thoại khác.
  * **AC 3 (OCR Extraction):** Hệ thống eKYC phải bóc tách chính xác tối thiểu 95% các thông tin trên CCCD bao gồm: Số CCCD, Họ tên, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Nơi cấp.
  * **AC 4 (Editable Form with Restrictions):** Hệ thống hiển thị form kết quả OCR để khách hàng xác nhận. Khách hàng được quyền sửa các trường địa chỉ thường trú nếu OCR nhận diện sai ký tự tiếng Việt, nhưng **không được phép sửa trường Số CCCD và Ngày sinh** (các trường này phải khớp 100% với ảnh chụp).

#### US-03: Xác thực sinh trắc học khuôn mặt và Liveness Check
* **User Story:**
  * **As a** khách hàng đang thực hiện eKYC,
  * **I want to** thực hiện quét khuôn mặt chuyển động (Liveness Check) trước camera điện thoại,
  * **So that** ngân hàng có thể xác nhận tôi là thực thể sống thực sự đang đăng ký và khớp đúng với ảnh trên giấy tờ CCCD đã chụp.
* **Acceptance Criteria (AC):**
  * **AC 1 (Visual and Voice Guidance):** Ứng dụng hiển thị khung tròn hướng dẫn định vị khuôn mặt, phát hướng dẫn bằng giọng nói và chữ viết yêu cầu khách hàng thực hiện các chuyển động ngẫu nhiên (ví dụ: quay đầu sang phải, nháy mắt, mỉm cười).
  * **AC 2 (Liveness Result):** Hệ thống phải phát hiện và chặn các trường hợp giả mạo như: sử dụng ảnh chân dung in trên giấy, video phát lại trên màn hình khác, hoặc sử dụng mặt nạ silicon 3D. Nếu phát hiện giả mạo, hệ thống báo lỗi lập tức.
  * **AC 3 (Confidence Score Calculation):** Hệ thống đối chiếu hình ảnh khuôn mặt từ Liveness Check với ảnh chân dung trên CCCD để tính điểm tương đồng (%).

#### US-04: Tự động phê duyệt và cấp số tài khoản thanh toán (STP Flow)
* **User Story:**
  * **As a** khách hàng đã hoàn thành các bước eKYC hợp lệ,
  * **I want to** được phê duyệt tự động và nhận ngay số tài khoản thanh toán từ Core Banking,
  * **So that** tôi có thể bắt đầu giao dịch chuyển/nhận tiền ngay lập tức mà không phải chờ đợi nhân viên ngân hàng phê duyệt.
* **Acceptance Criteria (AC):**
  * **AC 1 (Rule-based Routing - STP):** Nếu Điểm tương đồng sinh trắc học đạt $\ge$ 85% và kết quả AML là "Clear", hệ thống phải tự động định tuyến hồ sơ sang Core Banking để phê duyệt mà không đẩy vào luồng duyệt thủ công.
  * **AC 2 (Core Banking Account Creation):** Hệ thống gọi API sang Core Banking tạo mã CIF và tạo số tài khoản thanh toán trong vòng tối đa 2 giây.
  * **AC 3 (Direct Display):** Số tài khoản mới mở phải được hiển thị rõ ràng trên màn hình Mobile App của khách hàng ngay sau khi Core Banking phản hồi thành công.
  * **AC 4 (Digital Handover Notification):** Hệ thống tự động gửi SMS và Email chứa thông tin đăng nhập Mobile Banking (Username và Mật khẩu tạm thời kích hoạt) cho khách hàng trong vòng 60 giây sau khi mở tài khoản thành công.

---

### 8. DANH SÁCH USE CASE (USE CASES)

#### 8.1. Danh mục Use Case tổng quát

Dưới đây là danh sách các Use Case chính vận hành trong hệ thống Digital Onboarding của ABC Bank:

| Mã Use Case | Tên Use Case | Actor chính | Mô tả mục tiêu |
| :--- | :--- | :--- | :--- |
| **UC-01** | Đăng ký & Xác thực OTP | Customer | Khách hàng xác minh số điện thoại cá nhân thông qua mã OTP để bắt đầu phiên đăng ký. |
| **UC-02** | Xác thực CCCD qua OCR | Customer, eKYC Engine | Khách hàng chụp ảnh CCCD và hệ thống tự động bóc tách thông tin định danh bằng OCR. |
| **UC-03** | Xác thực sinh trắc học khuôn mặt | Customer, eKYC Engine | Khách hàng quét khuôn mặt trực tiếp và hệ thống đối chiếu sinh trắc học với ảnh thẻ CCCD. |
| **UC-04** | Tự động mở tài khoản (STP Flow) | Core Banking, AML, eKYC | Hệ thống kiểm tra điều kiện rủi ro, tự động tạo CIF và cấp số tài khoản thanh toán cho hồ sơ hợp lệ. |
| **UC-05** | Phê duyệt hồ sơ ngoại lệ (Grey Zone) | Hub Agent (Giao dịch viên) | Giao dịch viên thực hiện đánh giá thủ công các hồ sơ eKYC bị nghi vấn hoặc có điểm sinh trắc học thấp. |

#### 8.2. Chi tiết các Use Case cốt lõi

##### UC-02: Xác thực CCCD qua OCR
* **Tác nhân chính (Actor):** Khách hàng cá nhân (Customer)
* **Tác nhân hỗ trợ (Supporting Actor):** Hệ thống eKYC (OCR Service)
* **Mục tiêu:** Khách hàng cung cấp giấy tờ tùy thân hợp pháp và hệ thống trích xuất thông tin cá nhân chính xác mà không cần nhập liệu bằng tay.
* **Tiền điều kiện (Pre-conditions):** Khách hàng đã tải ứng dụng, đăng ký số điện thoại và xác thực mã OTP thành công.
* **Kịch bản chính (Main Flow):**
  1. Ứng dụng hiển thị màn hình yêu cầu khách hàng chuẩn bị thẻ CCCD gốc và chọn nút "Bắt đầu chụp giấy tờ".
  2. Ứng dụng kích hoạt camera trước/sau và hiển thị khung viền hướng dẫn định dạng thẻ CCCD.
  3. Khách hàng đưa mặt trước CCCD vào khung viền. Camera tự động chụp khi ảnh đạt chuẩn chất lượng (đủ sáng, không rung, rõ chữ).
  4. Ứng dụng yêu cầu khách hàng lật mặt sau CCCD và đưa vào khung viền. Camera tự động chụp.
  5. Ứng dụng gửi dữ liệu ảnh chụp 2 mặt CCCD lên Hệ thống eKYC thông qua mã hóa bảo mật.
  6. Hệ thống eKYC sử dụng công nghệ OCR để nhận diện và bóc tách dữ liệu ký tự trên ảnh CCCD.
  7. Hệ thống eKYC gửi thông tin trích xuất về Ứng dụng di động.
  8. Ứng dụng hiển thị màn hình form điền sẵn thông tin (Họ tên, Ngày sinh, Số CCCD, Địa chỉ thường trú, Ngày cấp, Nơi cấp...) để khách hàng xác nhận lại.
  9. Khách hàng bấm nút "Xác nhận và tiếp tục" để chuyển sang bước tiếp theo.
* **Kịch bản thay thế (Alternative Flow):**
  * **Alt 4a (Ảnh chụp mặt trước không đạt chất lượng):** Hệ thống phát hiện ảnh bị nhòe, mất góc hoặc lóa sáng.
    * 4a.1. Hệ thống hiển thị cảnh báo lỗi chi tiết (ví dụ: "Ảnh bị mất góc dưới bên trái, vui lòng đặt thẻ nằm gọn trong khung hình").
    * 4a.2. Khách hàng thực hiện chụp lại mặt trước CCCD.
  * **Alt 6a (Thẻ CCCD giả mạo hoặc không hợp lệ):** Hệ thống eKYC phát hiện thẻ bị tẩy xóa, cắt góc hoặc là ảnh photocopy màu/ảnh chụp lại màn hình.
    * 6a.1. Hệ thống eKYC trả mã lỗi "Giấy tờ không hợp lệ".
    * 6a.2. Ứng dụng hiển thị thông báo lỗi và từ chối xử lý trực tuyến, hướng dẫn khách hàng mang CCCD gốc ra quầy giao dịch ABC Bank gần nhất.
* **Hậu điều kiện (Post-conditions):** Thông tin định danh của khách hàng được trích xuất thành công và lưu trữ tạm thời trong phiên giao dịch để chuyển sang bước kiểm tra sinh trắc học khuôn mặt.

---

##### UC-03: Xác thực sinh trắc học khuôn mặt (Liveness Check & Matching)
* **Tác nhân chính (Actor):** Khách hàng cá nhân (Customer)
* **Tác nhân hỗ trợ (Supporting Actor):** Hệ thống eKYC (Face Liveness & Matching Service)
* **Mục tiêu:** Xác minh người đang thực hiện đăng ký là chủ nhân thực sự của thẻ CCCD và chống các hành vi gian lận giả mạo khuôn mặt.
* **Tiền điều kiện (Pre-conditions):** Đã hoàn tất bước trích xuất thông tin CCCD qua OCR (UC-02).
* **Kịch bản chính (Main Flow):**
  1. Ứng dụng hiển thị màn hình hướng dẫn quét khuôn mặt (yêu cầu không đeo kính râm, không đội mũ, không đeo khẩu trang và đứng ở nơi đủ sáng).
  2. Khách hàng bấm nút "Bắt đầu quét khuôn mặt".
  3. Ứng dụng mở camera trước, hiển thị khung hình bầu dục định vị khuôn mặt.
  4. Hệ thống eKYC phát các yêu cầu chuyển động ngẫu nhiên trên màn hình (ví dụ: Nhìn thẳng -> Quay đầu sang trái -> Nháy mắt -> Mỉm cười).
  5. Khách hàng thực hiện các cử động theo hướng dẫn thời gian thực.
  6. Hệ thống eKYC ghi nhận video/ảnh và thực hiện kiểm tra Liveness (xác định thực thể sống).
  7. Hệ thống eKYC đối chiếu hình ảnh khuôn mặt đã Liveness thành công với ảnh chân dung trên thẻ CCCD (từ UC-02) để tính Điểm tương đồng (Matching Score).
  8. Hệ thống eKYC phản hồi điểm tương đồng về Backend hệ thống ABC Bank.
* **Kịch bản thay thế (Alternative Flow):**
  * **Alt 6a (Thất bại Liveness Check - Phát hiện giả mạo):** Hệ thống eKYC phát hiện khuôn mặt là ảnh in hoặc video phát lại hoặc Deepfake.
    * 6a.1. Hệ thống báo lỗi "Xác thực khuôn mặt thất bại. Không phát hiện thực thể sống".
    * 6a.2. Khách hàng bị dừng phiên đăng ký và tài khoản bị đánh dấu nghi vấn gian lận.
  * **Alt 7a (Điểm tương đồng thấp - Dưới 70%):**
    * 7a.1. Hệ thống lưu lại dữ liệu và phản hồi kết quả "Face Match thất bại (Dưới ngưỡng cho phép)".
    * 7a.2. Ứng dụng thông báo kết quả xác thực không thành công và hướng dẫn khách hàng ra chi nhánh gần nhất để mở tài khoản trực tiếp.
* **Hậu điều kiện (Post-conditions):** Xác minh sinh trắc học thành công, điểm số tương đồng được ghi nhận làm căn cứ để phân luồng phê duyệt (STP hoặc Manual).

---

##### UC-04: Tự động mở tài khoản (STP Flow)
* **Tác nhân chính (Actor):** Hệ thống Core Banking, Hệ thống AML/Blacklist, Hệ thống eKYC (System-to-System)
* **Mục tiêu:** Thực hiện kiểm tra điều kiện an toàn và mở tài khoản tự động trên Core Banking mà không cần sự can thiệp của con người.
* **Tiền điều kiện (Pre-conditions):**
  * OCR và Xác thực sinh trắc học hoàn tất thành công.
  * Điểm đối chiếu sinh trắc học đạt mức tự động phê duyệt ($\ge$ 85%).
* **Kịch bản chính (Main Flow):**
  1. Hệ thống ABC Bank gửi thông tin định danh của khách hàng (Họ tên, Số CCCD, Ngày sinh) sang Hệ thống AML/Blacklist để rà soát danh sách đen.
  2. Hệ thống AML phản hồi kết quả "Clear" (Khách hàng không nằm trong danh sách đen phòng chống rửa tiền hoặc cấm vận).
  3. Hệ thống ABC Bank gọi API kiểm tra trùng lặp sang Core Banking để kiểm tra xem số CCCD của khách hàng đã được đăng ký mã CIF nào tại ABC Bank chưa.
  4. Core Banking phản hồi "Không trùng lặp" (Khách hàng mới hoàn toàn).
  5. Hệ thống ABC Bank tự động kích hoạt tiến trình tạo CIF mới trên Core Banking bằng cách truyền các thông tin cá nhân đã xác thực từ eKYC.
  6. Core Banking tạo CIF thành công và trả về mã CIF cho hệ thống.
  7. Hệ thống gọi API tiếp theo để mở tài khoản thanh toán trực tuyến gắn với CIF vừa tạo.
  8. Core Banking khởi tạo số tài khoản thanh toán và phản hồi kết quả thành công kèm số tài khoản cho hệ thống.
  9. Hệ thống gửi thông báo số tài khoản hiển thị ngay trên Mobile App cho khách hàng.
  10. Hệ thống kích hoạt dịch vụ Digital Banking cho khách hàng và gửi SMS/Email thông báo thông tin đăng nhập tự động.
* **Kịch bản thay thế (Alternative Flow):**
  * **Alt 2a (Khách hàng trùng danh sách AML nhẹ - Warning):**
    * 2a.1. Hệ thống AML trả kết quả cảnh báo trùng khớp một phần tên (Warning).
    * 2a.2. Hệ thống tự động chuyển hồ sơ sang hàng đợi phê duyệt của Giao dịch viên (Hub Ops) để kiểm tra thủ công (Không tự động mở tài khoản).
  * **Alt 4a (Khách hàng đã có CIF từ trước trên Core Banking):**
    * 4a.1. Core Banking phát hiện Số CCCD này đã được tạo CIF và có tài khoản thanh toán tại ABC Bank.
    * 4a.2. Hệ thống không tạo CIF mới, thay vào đó tự động liên kết tài khoản cũ của khách hàng với ứng dụng di động mới cài đặt hoặc thông báo khách hàng đăng nhập bằng tài khoản hiện hữu.
* **Hậu điều kiện (Post-conditions):** Khách hàng sở hữu tài khoản thanh toán hợp lệ của ABC Bank, có thể đăng nhập ứng dụng và thực hiện giao dịch trong hạn mức quy định.

---
*Tài liệu được lập bởi Senior Business Analyst - Phòng Phân tích Nghiệp vụ & Số hóa Quy trình - Ngân hàng Số ABC Bank.*
