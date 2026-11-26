# Thông tin App Store — Sổ chi tiêu

Số trong ngoặc là số ký tự / giới hạn của Apple (đã đếm).

| Trường | Nội dung |
|---|---|
| Tên (App Name) | **Sổ chi tiêu - Trợ thủ chi tiêu** (30/30) |
| Phụ đề (Subtitle) | **Nói là ghi, chia nhóm, nhắc nợ** (30/30) |
| Tên dưới icon | Sổ chi tiêu |
| Bundle ID | `vn.moneya.personal` (giữ nguyên — đổi là thành app khác, mất dữ liệu đã cài) |
| Danh mục | Tài chính (phụ: Năng suất) |
| Giá | Miễn phí |
| Độ tuổi | 4+ (không có nội dung nhạy cảm, không mua bán, không cờ bạc) |
| Thiết bị | Chỉ iPhone |

Phụ đề dự phòng: “Nói là ghi, chia tiền nhóm” (26) · “Ghi bằng giọng nói, chia nhóm” (29).

## Văn bản quảng bá (Promotional Text, ≤170)

Nói một câu là ghi xong cả ngày đi chơi: app tự tách khoản, chia tiền cho cả nhóm và tính ai chuyển cho ai. Dữ liệu chỉ nằm trên máy bạn.

(137/170)

## Từ khóa (Keywords, ≤100, cách nhau bằng dấu phẩy, không lặp chữ đã có trong tên/phụ đề)

`thu chi,ngân sách,tiết kiệm,hạn mức,ví tiền,sổ nợ,quyết toán,chia bill,giọng nói,tài chính,kế hoạch`

(99/100)

## Mô tả (Description, ≤4000)

Sổ chi tiêu giúp bạn ghi tiền trong 3 giây và luôn biết hôm nay còn được tiêu bao nhiêu.

NÓI LÀ GHI
• Bấm micro và kể: “trưa ăn cơm tấm với Tài hết 90 nghìn chia đôi, tối lẩu 4 người 590 nghìn”. App tự tách từng khoản, số tiền, danh mục và ai cùng trả.
• Hiểu cách nói thường ngày: “90k”, “1 triệu rưỡi”, “của Tài là 39”, “chia đều”, “sáng nay”, “hôm qua”.
• Xem lại trước khi lưu, sửa bằng một chạm. Mọi phân tích câu chạy ngay trên máy.

CHIA TIỀN NHÓM
• Đi chơi nhiều người? App hỏi có lập nhóm không và cho xem trước hóa đơn quyết toán.
• Chia đều, chia theo số tiền, theo phần trăm hoặc theo phần; nhiều người cùng trả.
• Tự tính ai chuyển cho ai với gợi ý chuyển tiền gọn nhất, đánh dấu đã trả.
• Xuất file Excel quyết toán để gửi cả nhóm.

NHẮC NỢ
• Ghi tiền vay và cho vay, chọn ngày hẹn trả trên lịch.
• Tự nhắc trước hạn, đúng hạn và khi quá hạn — chọn được giờ nhắc.
• Ghi từng lần trả, tính lãi ước tính nếu có.

BIẾT CÒN TIÊU ĐƯỢC BAO NHIÊU
• Đặt hạn mức tháng, app chia đều cho các ngày còn lại.
• Nhập thu nhập, app gợi ý chia sẵn cho chi tiêu, tiết kiệm và trả nợ.
• Lịch chi tiêu tô màu theo mức tiêu, biểu đồ theo danh mục.
• Cảnh báo khi sắp chạm hạn mức.

ĐƠN GIẢN VÀ RIÊNG TƯ
• Không cần đăng ký, không quảng cáo.
• Dữ liệu chỉ lưu trên điện thoại của bạn.
• Nhiều ví (tiền mặt, ngân hàng, tiết kiệm), ẩn số tiền khi có người bên cạnh.
• 6 màu chủ đề, hỗ trợ chế độ tối, tiếng Việt và tiếng Anh.
• Có dữ liệu mẫu để xem thử trước khi bắt đầu.

(1464/4000)

## Quyền riêng tư (App Privacy trong App Store Connect)

- **Data Not Collected** — app không có tài khoản, không có máy chủ; mọi dữ liệu nằm trong máy (SQLite).
- Nhận dạng giọng nói do Apple xử lý (có thể qua mạng); app chỉ giữ chữ, không lưu ghi âm. Ghi rõ điều này trong chính sách quyền riêng tư.
- Không theo dõi (No tracking), không quảng cáo.
- Mã hóa: đã khai `ITSAppUsesNonExemptEncryption = false` (chỉ dùng mã hóa sẵn của iOS).

## Còn phải chuẩn bị trước khi nộp

1. Tài khoản Apple Developer trả phí (99 USD/năm), tạo app trong App Store Connect và giữ chỗ tên.
2. Trang **Chính sách quyền riêng tư** và **Hỗ trợ**: đã soạn ở `docs/site/` (`privacy.html`, `support.html`, `index.html`, `style.css`, `logo.png`).
   - Đã điền email hỗ trợ và tên nhà phát triển (Nguyễn Đình Thắng).
   - Đưa cả thư mục `docs/site/` lên một chỗ công khai (GitHub Pages, Netlify Drop, Cloudflare Pages…), rồi dán link vào App Store Connect: *Privacy Policy URL* = …/privacy.html, *Support URL* = …/support.html.
   - Quy định 5.1.1 của Apple: link chính sách quyền riêng tư phải có **cả trong app** — thêm dòng “Chính sách quyền riêng tư” ở Cá nhân khi đã có link thật.
   - Xem thử trên máy: `python3 -m http.server 8090 --directory docs/site`.
3. Ảnh chụp màn hình iPhone 6.9" (1320×2868), 3–10 ảnh: Nhập nhanh · Nói là ghi · Đi chơi → lập nhóm · Quyết toán · Nhắc nợ · Còn được tiêu bao nhiêu.
4. Ghi chú cho người duyệt (App Review Notes): “Không cần đăng nhập. Bấm ‘Xem thử với dữ liệu mẫu’ ở màn đầu để xem đủ tính năng.”
