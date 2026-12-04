# Hướng dẫn sử dụng

Cửa sổ chính là workspace so sánh. **Cài đặt → Cài đặt…** gồm ngôn ngữ GUI, ngôn ngữ report
và chủ đề (theo Windows, Sáng hoặc Tối).

## So sánh hai baseline

1. Chọn chế độ **File** hoặc **Folder**, rồi chọn hai baseline OLD và NEW cùng loại.
2. Để trống đường dẫn report để lưu cạnh NEW với tên `compared_<old>_vs_<new>.xlsx`, hoặc chọn đường dẫn `.xlsx` riêng.
3. Trong chế độ Folder, dùng **Ghép cặp DBC thủ công…** khi cần chọn cặp cụ thể hoặc đánh dấu file OLD đã xóa.
4. Dùng **Ghép cặp ECU…** để ghép các node đã đổi tên; report giữ tên node gốc.
5. Bật **ECU focus** để quét node trong hai baseline, rồi chọn node cần xem. Dùng **Chọn ECU…** để sửa danh sách. Đổi input hoặc cặp ECU sẽ xóa lựa chọn focus.
6. Tùy chọn, chỉ cho chế độ Folder: bật **Bỏ qua message routing** để ẩn bản routing của gateway (xem bên dưới). Dùng **Cặp node routing…** để ghép các tên node của cùng một ECU.
7. Report gồm tất cả loại thay đổi trong phạm vi ECU hiện tại. Bật **Gồm mục không đổi** để xuất thêm message và signal không đổi.
8. Chọn **Chạy so sánh** rồi **Mở report**.

## Ghép cặp

`classic-v067` ghép trước các DBC cùng đường dẫn, sau đó tìm file đã đổi tên. Trong cặp file,
message ghép theo frame key, rồi theo tên, rồi theo điểm rename. Trong cặp message, signal ghép
theo tên rồi theo điểm rename. Ngưỡng điểm: 0.55 cho DBC, 0.60 cho message, 0.65 cho signal và
0.55 cho signal dạng event. Mục không ghép được thành Thêm mới/Đã xóa. Mức tin cậy
**Cao/Trung bình/Thấp** là ước lượng; khi có nhiều ứng viên, mức tin cậy giảm. Message chuyển
giữa các DBC hoặc signal chuyển giữa các message hiện thành Thêm mới/Đã xóa.

## Message routing

ECU gateway nhận một message trên một mạng rồi gửi lại trên mạng khác. Mỗi mạng là một DBC trong
folder, nên cùng một thay đổi hiện hai lần. **Bỏ qua message routing** ẩn bản routing và giữ bản gốc.

Message được coi là bản routing khi, trong cùng một baseline:

- một DBC khác trong folder có message **cùng tên**,
- một node của ECU **nhận** message đó ở DBC kia, và
- một node của cùng ECU **gửi** bản này.

ECU có thể mang tên node khác nhau trên mỗi mạng. Trong **Cặp node routing…**, ghép các tên đó, ví
dụ `IVC_P` (PCAN) với `IVC_D` (DiagCAN). Các cặp nối tiếp nhau: `A-B` và `B-C` là một ECU. Node
cùng tên trên hai mạng được ghép sẵn. Các cặp được lưu cho lần chạy sau.

Một dòng chỉ bị ẩn khi message của nó là bản routing ở mọi phía có mặt. Nếu routing chỉ có ở OLD
hoặc chỉ ở NEW, dòng đó vẫn hiện để bạn thấy thay đổi. Sheet **Tổng quan** ghi các cặp node, số
message routing đã ẩn và danh sách bản routing tìm thấy. Tùy chọn này không áp dụng khi so sánh
trực tiếp hai file.

## ECU focus và report

- Tool xét route ở cả OLD và NEW để thấy cả trường hợp ECU có thêm hoặc mất Tx/Rx. Với Tx, focus gồm mọi signal do ECU phát. Với Rx, focus chỉ gồm từng signal ECU nhận, cùng các thay đổi cấp message liên quan.
- Chọn một đầu của cặp ECU đã đổi tên sẽ gồm đầu tương ứng ở baseline còn lại. Node cùng tên được áp dụng trên mọi DBC đã chọn.
- Sheet **Tổng quan** ghi đường dẫn baseline, danh sách node focus, tổng thay đổi, coverage và lỗi đọc DBC. Trong chế độ focus, **Tổng quan DBC** chỉ liệt kê các cặp file có dòng detail được xuất; số message/signal tại đó vẫn tính trên toàn DBC.
- **Chưa đầy đủ** nghĩa là có file không đọc được. Kiểm tra lỗi trong sheet **Tổng quan** hoặc log. So sánh trực tiếp hai file sẽ dừng nếu một file lỗi.
- Lọc sheet chi tiết theo loại thay đổi, CAN ID hoặc ECU Tx/Rx. **Thuộc tính thay đổi** hiển thị giá trị cũ và mới, ví dụ `Start Bit: 56->57`. Đóng file Excel trước khi xuất lại cùng đường dẫn.

Logic matching mới có test hồi quy trên dữ liệu tổng hợp; chưa có bộ dữ liệu thực tế đã gán nhãn cặp đúng.
