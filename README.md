# nail_plus — Solène · Pearl Rituals (Nail & Botanical Spa)

Landing page chuẩn quốc tế cho thương hiệu **Solène — Nail & Botanical Spa** hướng tới thị trường **Mỹ (New York), Úc (Sydney) và Canada (Toronto)**, tối ưu đồng thời cho Desktop và Mobile (iOS Safari / Android Chrome).

## Kiến trúc & Trải nghiệm nổi bật
- **Hành lang trưng bày 3D uốn cong (`three.js` WebGL):** Hành lang vòng cung màu kem ấm với 60 khung trưng bày dọc hai bên tường cong, nhãn bảo tàng serif vẽ bằng canvas sau `document.fonts.ready`, cuộn hoặc kéo mượt với độ trôi vật lý (`0.36s` exponential glide).
- **Chuyển cảnh mượt vào trang liệu trình:** Nhấp vào bất kỳ tác phẩm nào để camera lướt tới (`0.95s` đa đường cong easing), nhấp lần nữa để ảnh bay mượt (`WAAPI 300ms`) vào cột sticky bên trái, phần chi tiết hiện ra theo đúng nhịp điện ảnh.
- **Đa khu vực & Đa tiền tệ (US / AU / CA):** Chuyển đổi tức thời giữa **USD ($)**, **AUD (A$)** và **CAD (C$)** kèm chọn cơ sở flagship (**New York · SoHo**, **Sydney · Paddington**, **Toronto · Yorkville**), tuỳ biến độ dài/cường độ, hạng nghệ nhân, lớp phủ/phụ trợ spa và số khách.
- **Ngăn trượt đặt lịch (`YOUR BOOKING`):** Trượt từ cạnh phải (`0.45s`), cộng dồn thời lượng và tổng tiền theo tiền tệ đang chọn, kèm form gửi yêu cầu đặt lịch nhận mã xác nhận ngay trên trang.
- **Tối ưu sâu cho điện thoại (iOS / Android):** Hỗ trợ `viewport-fit=cover`, `100dvh`, `safe-area-inset-*`, menu bottom-sheet & nút `← Back`, cảm ứng vuốt quán tính, tự ẩn tiêu đề khi zoom tác phẩm trên màn hình bé (`320px` & xoay ngang), thanh `ADD TO BOOKING` ghim đáy, vuốt phải đóng drawer, input `16px` chống auto-zoom iOS và tự tạm dừng WebGL khi ẩn để tiết kiệm pin.

## Chạy cục bộ
Mở terminal trong thư mục dự án và chạy static server bất kỳ (cần HTTP cho ES Modules & WebGL textures):

```bash
python -m http.server 8767
```

Sau đó truy cập `http://localhost:8767`.
