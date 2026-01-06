Danh sách tính năng tối thiểu & ma trận Impact–Effort

## Danh sách tính năng tối thiểu (MVP)

1. **Đăng nhập** — Xác thực tài khoản .

   * Acceptance criteria — Đăng nhập, duy trì phiên.

2. **Tra cứu nhanh + lọc nâng cao + trạng thái sẵn có** — Tìm theo tiêu đề/tác giả/mã sách, hiển thị “còn/đang mượn” và vị trí kệ.

   * Acceptance criteria — Kết quả trả về < 500ms trên dữ liệu cache; hiển thị trạng thái & call number.

3. **Chi tiết tài liệu** — Trang chi tiết với mô tả, số bản, vị trí, hàng chờ, nút “giữ chỗ/đặt mượn”.

   * Acceptance criteria — Hiển thị ISBN, call number, tình trạng; mở từ kết quả tìm kiếm.

4. **Tủ sách của tôi (Dashboard mượn)** — Danh sách sách đang mượn với ngày đến hạn, số ngày còn lại và nút **gia hạn 1 chạm**.

   * Acceptance criteria — Hiển thị hạn trả chính xác; nút gia hạn chỉ bật khi thỏa quy định thư viện.

5. **Nhắc hạn trả tự động (Push + Email)** — Nhắc ở mốc -3/-1/0 ngày; tùy chọn bật/tắt theo người dùng.

   * Acceptance criteria — Gửi push đúng lịch cho ≥95% thiết bị active; có log lịch sử thông báo.

6. **Giữ chỗ/Đặt mượn trước (Hold Queue)** — Tạo hàng chờ khi sách đang được mượn; thông báo khi sẵn sàng nhận.

   * Acceptance criteria — Tạo hold thành công; đổi trạng thái khi sách trả; gửi push trong 1 phút.

7. **Lịch sử mượn theo học kỳ** — Tự nhóm lịch sử mượn theo học kỳ; hỗ trợ xuất CSV.

   * Acceptance criteria — Nhóm đúng theo mốc học kỳ; xuất tệp CSV thành công.

8. **Đặt phòng họp** — Thiết lập chức năng đặt phòng họp có các thống tin cơ bản về phòng họp đó.

   * Acceptance criteria — Trang chi tiết phòng họp phải hiển thị đầy đủ các thông tin cơ bản bao gồm: Tên phòng, Vị trí, Sức chứa, Tiện nghi, Trạng thái hiện tại (Đang trống / Đang họp / Bảo trì).

9. **Hồ sơ & cài đặt quyền riêng tư** — Quản lý thông tin cơ bản, cài đặt thông báo, điều khoản & đồng ý sử dụng dữ liệu.

    * Acceptance criteria — Lưu cài đặt và consent; xóa token thiết bị khi đăng xuất.

10. **Hỗ trợ/FAQ & phản hồi** — Kênh gửi lỗi/ý kiến trong app; FAQ những câu hỏi phổ biến.

    * Acceptance criteria — Gửi feedback thành công; mục FAQ khả dụng offline.

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Ma trận Impact–Effort</h2>

Tên tính năng | Impact (High/Medium/Low) | Effort (S/M/L/XL) | Lý do / Giải thích ngắn
-- | -- | -- | --
Chi tiết tài liệu | High | S | Trang đích bắt buộc từ kết quả tìm kiếm; triển khai nhanh, giá trị dùng cao.
Nhắc hạn trả tự động (Push + Email) | High | M | Trực tiếp giảm phí phạt, giải quyết “quên hạn” của đa số SV.
Tra cứu nhanh + lọc nâng cao + trạng thái sẵn có | High | M | Tác động lớn đến thời gian tìm sách; cần tối ưu truy vấn + cache.
Tủ sách của tôi (Dashboard mượn) + gia hạn 1 chạm | High | M | Trung tâm trải nghiệm quản lý mượn–trả; cải thiện tuân thủ hạn.
Đăng nhập  | High | M | Điều kiện nền để cá nhân hóa dữ liệu mượn & thông báo.
Giữ chỗ/Đặt mượn trước (Hold Queue) | High | M | Tăng khả năng tiếp cận tài liệu hot; yêu cầu logic hàng chờ.
QR/Barcode lookup | Medium | S | Tiện ích mở nhanh chi tiết tài liệu tại kệ; effort thấp.
Lịch sử mượn theo học kỳ (+ xuất CSV) | Medium | S | Giá trị quản trị học tập, dễ làm từ dữ liệu đồng bộ.
Hồ sơ & cài đặt quyền riêng tư | Medium | S | Tuân thủ consent & tùy chọn thông báo; effort thấp.
Hỗ trợ/FAQ & phản hồi | Medium | S | Giảm tải hỗ trợ, thu hồi ý kiến; triển khai nhanh.



