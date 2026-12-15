# Chính sách bảo mật — Learning Adventure

Cập nhật lần cuối: 15 tháng 12 năm 2026 · Nhà phát hành: NTC EduLab ·
Liên hệ: ntcuongjp@gmail.com

## Ứng dụng làm gì
Learning Adventure là ứng dụng giáo dục cho trẻ em gồm Hóa học, Vật lý,
Sinh học, Địa lý thế giới, Lịch sử thế giới và Toán học. Ứng dụng không
có quảng cáo và không thuê bao. Ứng dụng tải miễn phí, có nội dung học thử
miễn phí: 3 bài đầu của mỗi cấp (Tiểu học, Trung học cơ sở, Trung học phổ
thông) ở mỗi môn trong sáu môn, cùng 1 đề test đầu của mỗi cấp ở mỗi môn
(chế độ test random thuộc phần khóa). Chỉ một lần mua trong ứng dụng
0,99 USD (¥160 tại Nhật) là mở khóa toàn bộ 273 bài học và toàn bộ ngân hàng test; giá tại
từng quốc gia có thể khác theo tiền tệ và thuế.

## Dữ liệu thu thập
- **Không đăng nhập:** không có dữ liệu cá nhân nào rời khỏi thiết bị.
  Tiến độ học, sao, điểm kiểm tra và ngôn ngữ chỉ lưu trên máy.
- **Đăng nhập Google (tùy chọn):** chúng tôi dùng Firebase Authentication
  và Cloud Firestore (Google) chỉ để đồng bộ tiến độ học giữa các thiết bị.
  Dữ liệu đồng bộ gồm: mã định danh tài khoản Google, tên hiển thị và email
  (do Google cung cấp khi đăng nhập), cùng tiến độ học (bài đã hoàn thành,
  sao, lịch sử/điểm kiểm tra, ngôn ngữ đã chọn).
- Chúng tôi **không** thu thập vị trí, danh bạ, ảnh, dữ liệu micro/camera,
  mã quảng cáo hay lịch sử duyệt web. Không bán dữ liệu, không chia sẻ cho
  quảng cáo hay theo dõi.

## Trẻ em
Ứng dụng thiết kế cho trẻ em và gia đình. Đăng nhập là tùy chọn và nên do
phụ huynh/người giám hộ thực hiện. Chúng tôi chỉ thu thập dữ liệu tối thiểu
để đồng bộ tiến độ, không dùng cho quảng cáo hay lập hồ sơ.

## Lưu trữ và xóa dữ liệu
Tiến độ đồng bộ được giữ đến khi bạn xóa. Bạn có thể xóa dữ liệu học bất
cứ lúc nào trong ứng dụng (Cài đặt → Xóa dữ liệu); thao tác này gỡ các tài
liệu tiến độ trên Firestore và tiến độ trên máy, bạn vẫn giữ trạng thái
đăng nhập. Muốn xóa cả tài khoản đăng nhập, dùng link nhỏ Xóa tài khoản dưới
mục Xóa dữ liệu trong Cài đặt, hoặc liên hệ ntcuongjp@gmail.com
từ địa chỉ đã đăng nhập, chúng tôi sẽ xóa tài khoản Firebase Authentication
và dữ liệu đồng bộ còn lại.

## Mua trong ứng dụng
Ứng dụng tải miễn phí và có một lần mua trong ứng dụng duy nhất (0,99 USD (¥160 tại Nhật))
để mở khóa toàn bộ nội dung. Trên Android, giao dịch này do Google Play xử
lý (Play Billing); trên nền tảng Apple, do Apple xử lý. Chúng tôi không
thu thập, không nhận và không lưu thông tin thẻ/thanh toán của bạn; ứng
dụng chỉ nhận trạng thái mua/quyền mở khóa cần thiết để mở nội dung. Xóa
dữ liệu học hoặc tài khoản không hoàn tiền mua trong ứng dụng; hoàn tiền
do Apple hoặc Google xử lý theo chính sách của họ.

## Bên thứ ba
Google Firebase (Authentication, Firestore) xử lý dữ liệu đăng nhập và đồng
bộ theo chính sách bảo mật của Google. Apple/Google xử lý thanh toán theo
chính sách bảo mật của họ. Không có SDK quảng cáo/theo dõi nào thu thập
dữ liệu cá nhân.

## Thay đổi
Chúng tôi sẽ cập nhật trang này và ngày "Cập nhật lần cuối" khi chính sách
thay đổi. Thắc mắc: ntcuongjp@gmail.com.
