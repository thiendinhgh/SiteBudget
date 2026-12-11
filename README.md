# SiteBudget PWA 1.0

Ứng dụng quản lý thu/chi nhiều dự án công trường. Bản này chạy trên trình duyệt, có thể cài lên màn hình chính iPhone như một web app.

## Chức năng hiện có
- Tạo và chỉnh sửa nhiều dự án.
- Ghi nhận nhiều lần nhận tiền cho mỗi dự án.
- Ghi nhận khoản chi theo danh mục, ngày, nội dung, mã tham chiếu và ghi chú.
- Chụp/chọn ảnh hóa đơn; ảnh được giảm dung lượng và lưu cùng giao dịch.
- Tự tính tổng tiền nhận, tổng chi và Balance theo từng dự án/toàn bộ dự án.
- Báo cáo chi tiêu 7 ngày gần nhất và biểu đồ tỷ trọng danh mục.
- Sửa/xóa giao dịch.
- Xuất CSV và sao lưu/khôi phục JSON (bao gồm ảnh hóa đơn).
- Service worker cache giao diện để hỗ trợ mở lại offline sau lần tải đầu tiên.

## Chạy thử trên Windows

1. Giải nén thư mục `SiteBudget-PWA`.
2. Mở Terminal/PowerShell trong thư mục đó.
3. Nếu đã cài Python, chạy:

   ```powershell
   py -m http.server 8000
   ```

4. Mở `http://localhost:8000` trên Chrome hoặc Edge.

Lưu ý: chạy localhost chỉ để thử trên máy tính. Muốn cài PWA trên iPhone, trang web phải được đưa lên một hosting có HTTPS.

## Đưa lên iPhone miễn phí bằng GitHub Pages

1. Tạo tài khoản GitHub nếu chưa có và tạo repository mới, ví dụ `sitebudget`.
2. Upload toàn bộ nội dung bên trong thư mục này lên repository (để `index.html` nằm ngay ở thư mục gốc repository).
3. Vào **Settings → Pages**.
4. Chọn **Deploy from a branch**, branch `main`, folder `/ (root)`, rồi Save.
5. Chờ GitHub Pages cấp địa chỉ HTTPS dạng `https://TEN-TAI-KHOAN.github.io/sitebudget/`.
6. Mở địa chỉ đó bằng Safari trên iPhone, nhấn nút **Share** → **Add to Home Screen** → bật **Open as Web App** nếu tùy chọn xuất hiện → **Add**.
7. Mở SiteBudget từ biểu tượng vừa thêm. Mở app khi đang có mạng ít nhất một lần để tải cache; sau đó có thể dùng offline cho các chức năng lưu dữ liệu.

Có thể dùng Netlify hoặc Cloudflare Pages thay GitHub Pages; điều kiện là phải phục vụ qua HTTPS.

## Lưu ý quan trọng về dữ liệu
- Dữ liệu lưu trong IndexedDB của trình duyệt trên thiết bị. Không có máy chủ, không đồng bộ tự động giữa iPhone và Windows.
- Trên iPhone, hãy thao tác trong SiteBudget đã thêm vào Home Screen và dùng nhất quán cùng cách mở đó.
- Đừng xóa dữ liệu website/Safari hoặc gỡ web app khi chưa sao lưu. Dữ liệu trình duyệt có thể bị hệ điều hành dọn khi thiếu dung lượng.
- Nên vào **Cài đặt → Xuất bản sao lưu** định kỳ và lưu file JSON ở nơi an toàn. File backup chứa cả thông tin tài chính và ảnh hóa đơn; không chia sẻ công khai.
- Khôi phục JSON sẽ ghi đè các bản ghi trùng ID; bản ghi hiện có không trùng ID vẫn được giữ lại.
- Ảnh hóa đơn được nén về JPEG, giới hạn ảnh đầu vào 8 MB.
- Không có Face ID, tài khoản, backend hoặc mã hóa riêng cho file backup trong bản 1.0.

## Cấu trúc
- `index.html`: cấu trúc màn hình.
- `styles.css`: giao diện responsive, ưu tiên iPhone.
- `app.js`: nghiệp vụ, IndexedDB, biểu đồ, backup/CSV.
- `manifest.webmanifest`: cấu hình cài PWA.
- `sw.js`: cache offline.
- `icons/`: biểu tượng ứng dụng.

## Ghi chú phiên bản
Đây là MVP cần được chạy thử trên iPhone thật trước khi dùng làm sổ theo dõi tài chính chính thức. Hãy kiểm tra quy trình thêm dự án, nhập thu/chi, ảnh hóa đơn và khôi phục backup với dữ liệu thử trước.
