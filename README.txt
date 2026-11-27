MOTOVAULT – WEBSITE SƯU TẦM MÔ TÔ PHÂN KHỐI LỚN
=================================================

CẤU TRÚC
- index.html       : Trang chủ
- collection.html  : Bộ sưu tập 5 phong cách mô tô
- gallery.html     : Góc đam mê / thư viện hình ảnh
- style.css        : CSS dùng chung cho cả 3 trang
- images/          : Logo và 5 hình minh họa SVG tự tạo

CÁCH CHẠY
1. Giải nén file ZIP.
2. Mở thư mục MotoVault bằng Visual Studio Code.
3. Mở index.html bằng Live Server.
4. Chọn Bộ sưu tập và Góc đam mê để kiểm tra các trang.

CÁCH ĐƯA LÊN GITHUB PAGES
1. Tạo repository Public.
2. Upload toàn bộ FILE VÀ THƯ MỤC BÊN TRONG MotoVault lên thư mục gốc repository.
3. Đảm bảo index.html nằm ở thư mục gốc.
4. Settings > Pages > Deploy from a branch > main > /(root) > Save.

ĐỐI CHIẾU TIÊU CHÍ BÀI TẬP
1. Có 3 trang HTML độc đáo.
2. Có Skip to Main Content trên mỗi trang; dùng position và :focus để chỉ hiện khi focus.
3. Thanh điều hướng được tạo kiểu bằng nhiều thuộc tính CSS.
4. Tất cả ảnh có border, padding, border-radius (box model).
5. Có grid 2 cột (40% + 40%) và collection grid nhiều cột.
6. Có flex-wrap, justify-content và align-items.
7. Có :hover cho menu và thẻ bộ sưu tập.
8. Có selector :nth-child không? Có thể thêm khi muốn thực hành nâng cao; tiêu chí trong ảnh yêu cầu nth-child ở bước 9, nên xem phần ghi chú dưới.
9. Kiểm tra HTML bằng https://validator.w3.org/
10. Kiểm tra tương phản và khả năng truy cập bằng https://wave.webaim.org/

GHI CHÚ VỀ nth-child
Bài yêu cầu triển khai nth-child trên flex. Trong style.css có thể thêm:
.flex-row > article:nth-child(2) { border-color: var(--accent); }
Quy tắc này tạo điểm nhấn cho thẻ thứ hai trong hàng flex.
