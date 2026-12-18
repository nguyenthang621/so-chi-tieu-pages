# Sổ chi tiêu · App Store 1.0.0 (7)

Ứng dụng cho iPhone chạy iOS 17 trở lên. Ghi sổ thủ công, nói nhiều khoản trong một câu, quét hóa đơn, chia nhóm, xem bản đồ và dùng widget. Bản App Store không liên kết ngân hàng, không chuyển tiền và không cần đăng nhập.

[Chính sách quyền riêng tư](site/privacy.html) · [Hỗ trợ](site/support.html)

## 2. Tạo app (App Store Connect → Apps → + → New App)

| Trường | Điền |
|---|---|
| Platforms | **iOS** |
| Name | **Sổ chi tiêu - Trợ thủ chi tiêu** (30/30) |
| Primary Language | **Vietnamese** |
| Bundle ID | **vn.moneya.personal** |
| SKU | **so-chi-tieu-ios** (mã nội bộ, không hiện ra ngoài) |
| User Access | **Full Access** |

## 3. App Information (Thông tin ứng dụng)

| Trường | Điền |
|---|---|
| Subtitle | **Nói là ghi, chia nhóm, nhắc nợ** (30/30) |
| Category — Primary | **Finance** (Tài chính) |
| Category — Secondary | **Productivity** (Năng suất) |
| Content Rights | **No, it does not contain, show, or access third-party content** |
| License Agreement | Để mặc định (Apple Standard EULA) |

### Age Rating (Phân loại độ tuổi) → bấm Edit, trả lời

Đối chiếu từng câu hỏi với bản thực tế. Các câu trả lời dự kiến cho bản ghi sổ được liệt kê bên dưới.

| Nhóm câu hỏi | Trả lời |
|---|---|
| Parental Controls / Age Assurance | **No** |
| Unrestricted Web Access | **No** (app chỉ mở 2 trang Hỗ trợ / Quyền riêng tư của chính app) |
| User-Generated Content, Messaging & Chat | **No** |
| Advertising | **No** |
| Gambling, Simulated Gambling, Contests, Loot Boxes | **None / No** |
| Medical or Wellness Topics | **No** |
| Violence, Horror, Sexual Content, Nudity, Profanity, Mature Themes | **None** |
| Alcohol, Tobacco, Drugs | **None** |
| Shared Location (mục mới từ 16/11/2026) | **No** |

Độ tuổi do App Store Connect tính từ các câu trả lời thực tế.

## 4. Pricing and Availability (Giá và khả dụng)

| Trường | Điền |
|---|---|
| Price | **Free (0 đ)** |
| Availability | Khuyên dùng lần đầu: **chỉ Việt Nam** (app chủ yếu tiếng Việt; tránh thủ tục DSA của châu Âu). Sau này muốn mở thêm nước thì vào đây chọn. |
| Pre-order | Không |

> **EU / Digital Services Act:** nếu sau này chọn bán ở các nước EU, Apple sẽ hỏi “trader status”. Chọn **trader** thì địa chỉ, số điện thoại, email sẽ hiện công khai trên App Store EU. Không chọn EU thì chưa cần lo.

## 5. App Privacy

- Privacy Policy URL — https://nguyenthang621.github.io/so-chi-tieu-pages/site/privacy.html
- Đối chiếu báo cáo quyền riêng tư của archive và các SDK với [định nghĩa thu thập của Apple](https://developer.apple.com/app-store/app-privacy-details/). Chỉ chọn “Data Not Collected” khi xác nhận bản nộp và đối tác không thu thập dữ liệu theo định nghĩa đó.
- Ảnh chứng từ được đọc trên máy. Apple có thể xử lý nhận dạng giọng nói và yêu cầu bản đồ. Ứng dụng và widget dùng App Group trên thiết bị. Kiểm tra mã lý do UserDefaults 1C8F.1 trong cả hai manifest.
- Đưa các trang trong `moneya-pages/docs/site/` lên GitHub Pages, kiểm tra nội dung công khai và hai liên kết trong Cài đặt trước khi nộp.

## 6. Trang phiên bản iOS App 1.0 (Prepare for Submission)

### 6.1 Ảnh chụp màn hình

Dùng 10 ảnh PNG dọc 1320 × 2868 trong `moneya/artifacts/so-chi-tieu-studio/upload-iphone/`. Thứ tự là nói, quét hóa đơn, chia nhóm, thống kê, bản đồ, hạn mức, kế hoạch, vay nợ, thẻ tín dụng và tiết kiệm. So lại giao diện với bản TestFlight trước khi tải lên.

### 6.2 Văn bản

**Promotional Text** (137/170) — sửa được bất cứ lúc nào, không cần duyệt lại:

```
Nói một câu là ghi xong cả ngày đi chơi: app tự tách khoản, chia tiền cho cả nhóm và tính ai chuyển cho ai. Dữ liệu chỉ nằm trên máy bạn.
```

**Description**:

```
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

CHỤP LÀ GHI
• Chụp hóa đơn, biên lai hoặc chọn ảnh chuyển khoản: app đọc số tiền, ngày, nội dung ngay trên máy và điền sẵn.
• Ảnh không gửi đi đâu, bản sao tạm bị xóa ngay sau khi đọc.

BIẾT CÒN TIÊU ĐƯỢC BAO NHIÊU
• Đặt hạn mức tháng, app chia đều cho các ngày còn lại.
• Nhập thu nhập, app gợi ý chia sẵn cho chi tiêu, tiết kiệm và trả nợ.
• Lịch chi tiêu tô màu theo mức tiêu, biểu đồ theo danh mục.
• Bản đồ chi tiêu: bật “Ghi nơi chi tiền” để biết tiền đã tiêu ở đâu.
• Cảnh báo khi sắp chạm hạn mức.

ĐƠN GIẢN VÀ RIÊNG TƯ
• Không cần đăng ký, không quảng cáo.
• Dữ liệu chỉ lưu trên điện thoại của bạn.
• Khóa app bằng Face ID, ẩn số tiền khi có người bên cạnh.
• Nhiều ví (tiền mặt, ngân hàng, tiết kiệm), thẻ tín dụng, sổ tiết kiệm.
• Nhiều màu chủ đề, hỗ trợ chế độ tối, tiếng Việt và tiếng Anh.
• Có dữ liệu mẫu để xem thử trước khi bắt đầu.
```

**Keywords** (99/100) — cách nhau bằng dấu phẩy, không cách sau dấu phẩy, không lặp chữ đã có trong tên/phụ đề, không dùng tên app khác (MoMo, Money Lover…):

```
thu chi,ngân sách,tiết kiệm,hạn mức,ví tiền,sổ nợ,quyết toán,chia bill,giọng nói,tài chính,kế hoạch
```

| Trường | Điền |
|---|---|
| Support URL | **https://nguyenthang621.github.io/so-chi-tieu-pages/site/support.html** |
| Marketing URL | Để trống (không bắt buộc) |
| Version | **1.0.0** |
| Copyright | **2026 Nguyễn Đình Thắng** |
| Routing App Coverage File | Không có |

### 6.3 Build

- Chọn bản build đã tải lên (mục 7). Nếu Apple hỏi **Export Compliance**: app đã khai `ITSAppUsesNonExemptEncryption = NO` nên thường không hỏi; nếu hỏi, chọn **None of the algorithms mentioned above** / không dùng mã hóa ngoài của Apple.

### Ghi chú cho người duyệt

```
Thank you for reviewing Sổ chi tiêu.

• No account or sign-in. The ledger is stored locally in SQLite. Speech recognition and maps may use Apple services.
• Fastest way to see every feature: on the first screen tap “Xem thử với dữ liệu mẫu” (Try with sample data). Sample data is kept separate; leave it from the Cài đặt (Settings) tab → Thoát dữ liệu mẫu.
• The interface can be switched to English in Cài đặt (Settings) → Ngôn ngữ (Language).
• Voice entry: tap the microphone button on the first tab (Nhập vào). It uses Apple's Speech framework; the permission prompts explain why. The assistant understands Vietnamese only. To try it without speaking, tap “Gõ thay vì nói” (Type instead) and paste: “trưa ăn cơm tấm với Tài hết 90k, tối ăn lẩu với Tài, Trà và Thảo hết 590k”. The app proposes the entries and offers to create a group; nothing is saved until you confirm.
• Debts (“Nợ & cho vay”) are a personal record of money borrowed from or lent to friends. The app does NOT offer loans, payments or any financial service, and moves no real money.
• Scan: the floating button → “Chụp ảnh” photographs a receipt or picks a transfer screenshot; text is read on the device with Apple Vision and nothing is uploaded.
• “Ghi nơi chi tiền” (optional, location when in use) stores where an expense was made on the device to draw a spending map (Thống kê → Bản đồ). No background location.
• Optional app lock: Cài đặt (Settings) → Khóa bằng Face ID. The app only receives the success/failure result from iOS.
• This version does not link bank accounts or initiate transfers. Receipt scanning is for manual bookkeeping only.
• The Home Screen widget opens receipt scanning, voice entry or manual entry. Amounts are hidden by default.
• Notifications are local reminders for due dates and an optional evening nudge.
• A group settlement can be exported as an .xlsx file through the standard share sheet.
• The privacy policy is also linked inside the app: Cài đặt (Settings) → Chính sách quyền riêng tư.
```

## Kiểm tra trước khi phát hành

- Dùng bản đã qua Validate App và TestFlight, kiểm tra hai liên kết trong Cài đặt và ngày cập nhật chính sách công khai.
- Kiểm tra nhập liệu, widget, giọng nói, quét ảnh, chia nhóm và bản đồ bằng dữ liệu mẫu.
- Đối chiếu quyền riêng tư, bộ ảnh và mô tả với bản thực tế. Chọn phát hành thủ công sau khi được duyệt.

## Tùy chọn: thêm bản tiếng Anh cho trang App Store

App có tiếng Anh nên có thể thêm ngôn ngữ **English (U.S.)** ở góc phải trang App Information:

| Trường | Điền |
|---|---|
| Name | **Sổ chi tiêu: Expense Tracker** (28/30) |
| Subtitle | **Voice entry, bill split, IOUs** (29/30) |
| Promotional Text (135/170) | Tell one sentence about your day out and it's logged: items split, shares worked out, and who pays whom. Your data stays on your phone. |
| Keywords (89/100) | `budget,expense,money,spending,bill split,iou,debt,savings,finance,wallet,vietnamese,voice` |

Description (1100/4000):

```
Sổ chi tiêu (Vietnamese for “expense book”) logs money in three seconds and always tells you how much you can still spend today.

SPEAK TO LOG
• Tap the mic and talk: “lunch with Tài 90k split in half, hotpot for 4 people 590k”. The app splits out each item, amount, category and who shared it.
• Understands everyday Vietnamese (“90k”, “1 triệu rưỡi”, “chia đôi”). Everything is understood on your device.

SPLIT BILLS WITH FRIENDS
• Equal, exact, percentage or shares; several payers per bill.
• See who pays whom, mark transfers as paid, export the settlement to Excel.

IOUs AND REMINDERS
• Track money you borrow or lend, pick a due date, get reminded before, on and after it.

SNAP TO LOG
• Photograph a receipt or pick a transfer screenshot: amount, date and note are read on your phone and filled in.

KNOW WHAT'S LEFT
• Monthly limit spread over the remaining days, income plan, spending calendar, charts and a spending map.

PRIVATE AND SIMPLE
• No sign-up, no ads, no tracking. Data stays on your iPhone, with an optional Face ID lock.
• 7 theme colours, dark mode, Vietnamese and English.
```

---
